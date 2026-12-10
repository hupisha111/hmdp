# hm-dianping · 仿大众点评后端

Spring Boot 单体服务，覆盖「商户点评 + 笔记社交 + 优惠券秒杀」三块业务。重点不在功能复刻，而在秒杀链路的工程演进：把「同步扣减 + 事务落库」的单体写法，改成可持久化、可重试、可补偿的消息驱动架构，并解决下单与支付解耦后必然出现的**超时关单与最终一致性**问题。

项目有 6 次可追溯的架构迭代。v0 到 v4 的代码放在本地 `bench` 目录的 git worktree 里，压测方案与报告暂未入库。

## 功能模块

- **用户域**：手机验证码登录（开发环境把验证码打到日志）、Redis token + 双拦截器（`RefreshTokenInterceptor` 刷新续期 / `LoginInterceptor` 校验）+ ThreadLocal 持有用户、Bitmap 签到、用户信息与详情。
- **商铺域**：按 id 查商铺（旁路缓存 + 空值缓存 + 逻辑过期互斥重建）、商铺类型缓存、GEO 附近商户、按名称分页。
- **内容域**：笔记发布、热门笔记、详情、点赞（ZSET 取 Top5）、关注与取关、共同关注（Set 交集）、关注流 Feed（写扩散 + ZSET 滚动分页）。
- **交易域**：优惠券发放、秒杀下单、异步落库、支付回调、超时关单、库存对账。

## 秒杀链路

入口 `POST /voucher-order/seckill/{voucherId}`，Header `authorization: <token>`。

1. `RedisIdWorker` 生成订单号：31 位相对时间戳（2022-01-01 UTC 起算）+ 32 位按天 Redis INCR，全局唯一且趋势递增。
2. `Seckill.Lua` 单脚本原子完成四件事，返回码即语义：

   - `3`：库存键不存在（活动未预热/已结束/参数非法），不能当成「卖完了」，更不能让 `tonumber(false)` 抛错变成 500
   - `2`：一人一单校验失败（`SISMEMBER` 必须排在库存判断之前，否则卖完后老用户只会看到「库存不足」）
   - `1`：库存不足
   - `0`：扣减库存 + `SADD` 已购标记，可以下单

3. 返回 `0` 才投递 MQ（`order.save`），接口立即返回「购买成功 + 订单号」，不阻塞在数据库上。
4. 消费者 `saveOrder2DB` 在本地事务里插订单 + 条件扣减 DB 库存（`stock >= 1`）。DB 扣减失败直接抛异常回滚，让消息走重试 → 死信 → 补偿，而不是留下「Redis 扣了、DB 没扣、订单还在」的半成品。
5. 事务 `afterCommit` 后投递首条延迟支付检查，避免「事务回滚但消息已发出」。
6. `MultiDelayMessage<T>` 自携带剩余档位（10s / 20s / 30s），消费端取走当前档位后续投，服务端不需要记录轮次；档位耗尽进入末轮结算。
7. 末轮 `handleLastRound` 严格按顺序：查渠道 → 已付则 CAS `1→2` 补单 / `USERPAYING` 不动 / `NOTPAY` 先关渠道单再 CAS `1→4` 关单。
8. 关单时 DB 两步（CAS 改状态 + 归还库存）收在 `OrderCancelService` 的独立事务里；Redis 侧用 `RollbackSeckill.Lua` 的 `SREM` 返回值做 CAS，**无论 CAS 输赢都补做**，避免闸门挡住补偿导致「状态改了但库存没还，且再没人重试」。

订单状态机只允许两条边：`1 未支付 → 2 已支付`、`1 未支付 → 4 已取消`。所有终态写入都是 `UPDATE ... WHERE status=1` 的 CAS，让支付回调与超时关单赛跑时只有一方获胜。

## MQ 拓扑

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| `hmdp.exchange` | direct | 业务总入口 |
| `hmdp.order.save.queue.v2` | quorum queue | 异步落库，绑定 `order.save` |
| `hmdp.pay.check.queue.v2` | quorum queue | 支付状态检查，绑定 `pay.check`；`x-opt-delivery-time` 只在 quorum queue 生效 |
| `hmdp.dlx.exchange` → `hmdp.dead.queue` | direct → queue | 本地重试耗尽后 `reject(requeue=false)` 的终点 |

延迟用的是 RabbitMQ 4.4 原生延迟投递（发布时给消息头设未来的 Unix 毫秒时间戳），不需要 TTL+DLX，也没有队头阻塞和插件依赖。队列参数声明后不可变更，所以加死信参数时两个主队列都升级成了 `.v2` 名字。

## 可靠性：三层兜底

1. **本地重试**：`acknowledge-mode: auto`，异常走同线程重试 3 次，指数退避（2s → 4s → 8s，单次上限 10s）。
2. **死信一次性结算**：消息进 DLQ 说明本地重试和队列 delivery-limit 都已判过死刑，补偿不再重投（重投只会循环、掩盖根因），而是按 `orderId` 直接跑一次幂等的末轮结算；落库消息的死信补偿会先查订单是否已存在，不存在才归还 Redis 占用。
3. **定时扫表**：`@Scheduled(fixedDelay=60s)` 按业务状态捞 `status=1` 且创建超过 120 秒的订单（阈值必须大于正常链路 10+20+30=60s），复用同一个末轮结算。它与消息是否存在无关，能覆盖死信也够不到的故障域；每轮写心跳键 `hmdp:scan:last-success`，外部监控这个键的年龄就能判断「扫表是不是停了」。

另有 `StockReconcileTask` 做无条件库存对账：只读、只告警、自己吞异常，允许最多 100 单的正常在途缺口，超过就报不平。补偿是事件驱动的，对账补的正是「事件根本没发生」这个盲区。

## Redis 键

| 键 | 用途 |
| --- | --- |
| `login:code:{phone}` | 登录验证码，TTL 2 分钟 |
| `login:token:{token}` | 登录态（Hash），TTL 300 分钟，拦截器每次续期 |
| `cache:shop:{id}` / `lock:shop:{id}` | 商铺缓存与重建互斥锁 |
| `shop:geo:{typeId}` | 商户地理坐标，启动时自举重建 |
| `seckill:stock:{voucherId}` / `seckill:order:{voucherId}` | 秒杀库存与一人一单标记（Set） |
| `blog:liked:{blogId}` | 点赞 ZSET（score 为时间戳） |
| `follows:{userId}` / `feed:{userId}` | 关注集合与收件箱 ZSET |
| `sign:{userId}:{yyyyMM}` | 签到 Bitmap |

`seckill:stock:*` 由 `SeckillStockInitializer` 在启动时用 `SETNX` 幂等初始化：新环境自己长出血肉，老环境重启时不会被 DB 旧值覆盖正在进行的扣减。

## 压测结果

5 个版本（JVM 锁 + 同步落库 / Redis 分布式锁 / Lua + JVM 队列 / Lua + Redis Stream / Lua + RabbitMQ），1000 个真实用户，100 与 1000 两档并发、两档库存，每档跑 2 次取中位数。

- 入口吞吐 **233.6 → 959.8 QPS（+311%）**，P99 **414ms → 87.5ms（−79%）**。
- 1000 并发瞬时峰值：平均响应 **2168ms → 39ms**，P99 **3780ms → 172ms**。
- 强杀应用验证：JVM 阻塞队列版丢单 **804/1000（80.4%）**，Redis Stream 与 RabbitMQ 版 **0 丢单**，MQ 版重启后 10 秒内补齐全部订单。
- 五种配置下超卖 0 件、一人多单 0 例。
- V0 与 V1 的差异（QPS 2.8%）落在轮间波动内，**不作为结论**——同步落库时数据库才是唯一瓶颈，换锁方式无效。

口径必须说清楚：单机 16 核，JMeter 与被测服务同机，总请求固定 1000，所以 V2–V4 的 QPS 撞到了 1000/s 的天花板，只能当下界看。完整报告、逐版本 worktree 与原始 jtl 都在本地 `bench` 目录，因含简历口径说明暂未提交入库。

## 技术栈

Spring Boot 2.7.18、Java 8、MyBatis-Plus 3.4.3、MySQL 8（驱动 8.0.33）、Redis（Lettuce 连接池）、RabbitMQ 4.4（quorum queue + 原生延迟 + DLX）、Lua、Hutool、JUnit 5 + Mockito + MockMvc、JMeter 5.6.3。

## 目录结构

```text
src/main/java/com/hmdp/
├─ controller/    # 9 个 Controller，31 个 HTTP 接口
├─ service/       # 接口 + impl，含 OrderCancelService、PayGateway
├─ mapper/        # 10 个 MyBatis-Plus Mapper
├─ entity/ dto/   # 实体与传输对象
├─ config/        # Mvc、MyBatis、RabbitMQ、异常处理、启动自举（索引/库存）
├─ task/          # StockReconcileTask 库存对账
└─ utils/         # CacheClient、RedisLock、RedisIdWorker、拦截器、常量等

src/main/resources/
├─ Seckill.Lua / RollbackSeckill.Lua / UnLock.Lua
├─ db/hmdp.sql            # 11 张表 + 初始数据
└─ application.yaml       # 口令放 application-local.yaml（已 gitignore）
```

## 本地运行

1. 准备 JDK 8（实测 Temurin 8）、Maven、MySQL 8、Redis、RabbitMQ 4.x。

2. 建库并导入数据：`CREATE DATABASE hmdp;` 后导入 `src/main/resources/db/hmdp.sql`（11 张表）。

3. 复制 `src/main/resources/application-local.yaml.example` 为 `application-local.yaml`，填 MySQL / Redis / RabbitMQ 三个口令。

4. 启动：`mvn spring-boot:run`，服务在 `8081`。启动时会自动重建商户 GEO 索引、用 `SETNX` 初始化秒杀库存键，都不需要手动点初始化。

5. 秒杀前确认活动存在且库存键已就绪；若直接往库里插券，重启一次让初始化器补键，否则 Lua 会返回「活动不存在或已结束」。

### JDK 兼容性坑

- MyBatis-Plus 3.4.3 在 JDK 16+ 上反射 `SerializedLambda` 会被强封装拦截，所有 `lambdaQuery/lambdaUpdate` 抛 `InaccessibleObjectException`。启动需要加 `--add-opens java.base/java.lang.invoke=ALL-UNNAMED`（项目里启动自举已刻意改用字符串列名规避）。根治方案是升到 3.5.x 或换 JDK 17。
- JDK 23+ 的 javac 不再隐式扫描 classpath 上的注解处理器，`pom.xml` 里已显式配置 Lombok `annotationProcessorPaths`。

## 测试

`src/test` 下 4 个测试类、30 个用例，覆盖笔记点赞与 Feed 分页、关注与共同关注、用户登录与信息查询、应用上下文加载，使用 Mockito + standalone MockMvc，不依赖真实中间件。运行：`mvn test`。

## 已知限制

- `PayGateway` 的查单、关单、退款都是本地模拟，返回固定值；回调验签、金额校验、真实履约未实现，接入真实渠道时只需替换方法体。
- `/user/logout` 仍是占位，返回「功能未完成」。
- 没有缓存雪崩治理（随机 TTL、熔断降级），`RedisLock` 不可重入、无续期，当前主链路未使用它。
- 压测是单机同机部署，绝对 QPS 偏低；只采信数倍级差异，不采信 10% 以内的精细比较。