---
title: "Curvine Transfer：缓存和底层存储之间的数据怎么搬"
description: "Curvine 把预热、自动缓存、写回统一交给 Transfer 服务：默认嵌入 Master，也可独立部署多实例；幂等提交、租约调度、按目标存储选择提交方式，支持 S3、OSS、GCS、Azure Blob、COS、HDFS 等底层存储。"
authors: [david]
tags: [architecture]
image: ./cover.png
---

![封面](./cover.png)

> 先说结论：Curvine 里所有在缓存和底层存储之间搬数据的事，包括预热、读路径自动缓存和写回，现在都走同一个 Transfer 服务。它默认嵌入 Master 运行，不增加部署；规模上来后可以独立部署，多个实例靠数据库租约协调。数据不经过 Transfer 服务，加 Worker 就能提高吞吐。

<!-- truncate -->

Curvine 是一个分布式缓存系统。数据最终放在对象存储、HDFS 这类底层存储上（下文统称 UFS），Curvine 把常用的数据放到离计算更近的位置。缓存系统每天都在缓存和 UFS 之间搬数据，常见的有这几种：

- 训练开始前，把数据集提前加载进缓存（预热）；
- 业务读 UFS 上的文件时，后台顺便把它缓存下来（自动缓存）；
- 写进 Curvine 的数据，需要再写回 UFS（写回）。

这几件事以前分散在不同的地方实现。预热由 Master 里的 load-job 引擎负责，写回走另一条路径。场景多了以后，重试、取消、进度查询各写一套，行为也不完全一致。所以 Curvine 把它们收进了同一个服务，叫 Transfer。现在 `cv load`、`cv export`、读路径的自动缓存，以及 Master 回放元数据日志时触发的写回，全部走 Transfer。

下面介绍 Transfer 的结构，以及设计上的几个取舍。

## 一、整体结构

![Curvine Transfer 架构](./01-architecture.png)

Transfer 分三层。

**提交入口。** 命令行、Java SDK、客户端的自动缓存、Master 的日志回放，都是 Transfer 的客户端。它们把“从哪里搬到哪里”写成一条 `TransferCommand` 提交上来，之后只管查进度。

**Transfer 服务。** 负责把一条命令拆成一组可以执行的任务，然后盯着这些任务跑完。内部有五个部件：

- **TransferService**：处理提交、查询、取消、重试请求；
- **Planner**：把源路径展开成文件列表，每个文件生成一个 Task；
- **Scheduler**：领取 Job，把 Task 分发给 Worker，处理超时和重试；
- **Store**：保存 Job 和 Task 的状态；
- **集群元数据缓存**：定期从 Master 拉取挂载表和存活 Worker 列表。提交和调度时查本地缓存，不用每次都去问 Master。

**Worker。** 实际读写数据的地方。Worker 收到 Task 后从源端读、往目标端写，并定期上报进度。

Transfer 服务只处理元数据和调度，数据本身不经过它。数据从 UFS 经 Worker 写进 Curvine 的块存储，或者反方向写回。搬 1 GB 和搬 1 TB，Transfer 服务的负担只和文件数、任务数有关，和数据量无关。

## 二、一个任务怎么跑完

以 `cv load s3://bucket/dataset /dataset` 为例，一个 Job 会依次经过下面几个状态。

**提交（Pending）。** 每个请求带一个 `client_request_id`。调用方没指定时，客户端用“类型 + 源路径 + 目标路径 + 选项”算一个 MD5 作为默认值。Store 按（提交者，request id）去重，同一个请求重复提交，拿到的还是同一个 Job。这一点对自动缓存很关键：一百个进程同时读同一个文件，只会产生一个缓存任务。

提交时，Transfer 还会把当时的挂载信息存成快照，写进 Job 记录。任务跑到一半时有人改了挂载配置，正在跑的任务仍然按提交时的配置执行。

**规划（Planning）。** Scheduler 领到 Job 后交给 Planner。Planner 从源路径开始逐层列目录，每个文件生成一个 Task。

对 UFS 到 Curvine 的加载，Planner 会同时列出目标目录，逐个文件比较：目标已经完整、长度一致、UFS 上的修改时间也没变，就跳过这个文件。同一个目录 load 第二次，只会搬有变化的部分。

列 UFS 目录时，同一个 UFS 地址（比如同一个 S3 bucket）同时最多发 32 个元数据请求，避免把对象存储的列举接口打满。单个 Job 默认最多 10 万个文件。

**分发（Dispatching）。** Scheduler 每批从 Store 领取 1000 个待执行的 Task，按轮询选 Worker，最多 256 个并发发出去。

**运行（Running）。** Worker 执行并上报进度。Scheduler 持续检查有没有 Task 超时、失败，或者已经全部完成。

**结束。** 结束有四种状态：

- **Completed**：全部成功；
- **PartialSuccess**：有失败，但部分文件已经完成，这些文件留在缓存里照常可用；
- **Failed**：一个文件都没有成功；
- **Canceled**：用户取消。

Task 也有自己的状态：Pending、Running、Completed、Failed、Canceled，另外还有一个 Stale，表示这个 Task 太久没有上报。

## 三、可扩展性

### 两种部署方式，同一套代码

Transfer 默认嵌入在 Master 进程里运行。部署时不用多起一个服务，Transfer 的 RPC 复用 Master 的端口，日志也写进 `master.log`。嵌入模式使用内存 Store，已经结束的 Job 保留 10 分钟。

嵌入运行时，Transfer 不和 Master 抢线程。它有一套独立的运行时，调度循环和元数据刷新都在这套运行时里执行，不占用 Master 处理请求的线程。调度器只在当前 Master 是 Leader、并且已经追平本任期的日志之后才启动。这样一个刚当选、还在回放日志的 Leader，不会基于一份不完整的命名空间去规划任务。切主时，旧的调度器先完全停下，新的才启动，同一时刻只有一个调度器在工作。

任务量变大，或者需要长期保存 Job 记录时，可以改成独立部署：

```toml
[transfer]
mode = "standalone"
endpoints = ["transfer-01:9010", "transfer-02:9010"]
# 用户名和密码按 PostgreSQL 连接串的标准格式填写
store_url = "postgresql://<pg-host>:5432/curvine_transfer?sslmode=require"
```

独立部署支持 SQLite、MySQL、PostgreSQL 三种 Store，已结束的 Job 默认保留 7 天。两种模式下，Planner、Scheduler、TransferService 是同一份代码，区别只在 Store 的实现和监听端口。所有 Store 都实现同一个 `TransferStore` 接口，以后要接入新的存储后端，实现这个接口就行。

### 多个实例靠租约协调

独立部署时，可以起多个 Transfer 实例共用一个数据库。实例之间不直接通信，靠数据库里的租约协调：

1. 领取 Job 时，在一个事务里把 owner 写成自己，把 `lease_epoch` 加一，并设置过期时间；
2. 之后每次修改 Job 或 Task 的状态，都带上自己持有的 `lease_epoch`。数据库里的值对不上，说明这个 Job 已经被别的实例接管，当前实例马上停止处理；
3. 某个实例挂掉后，它持有的租约（默认 120 秒）过期，其他实例会接过这个 Job 继续跑。

### Worker 横向扩展，自带背压

执行能力在 Worker 上，加 Worker 就能提高吞吐。Scheduler 从元数据缓存里获取存活 Worker 列表，新节点注册后会自动被纳入分发。

每个 Worker 有两道限制：同时执行的任务数（`worker_max_concurrent_tasks`），以及排队加执行的任务总数（`worker_max_queued_tasks`）。队列满了，Worker 返回“可重试”的拒绝，Scheduler 过一会儿再发，Worker 的内存不会被积压的任务撑满。

自动缓存在客户端一侧也有类似的保护。客户端排队的缓存请求超过 `client_pending_queue_size`（默认 1024）时，新的缓存请求会被直接跳过，前台读继续从 UFS 读。缓存跟不上的时候，业务读不会被拖慢。

### 大文件分段并行

从 UFS 加载大文件到 Curvine 时，Worker 会按块对齐把文件切成几段。每段用一条独立的读写流并行拷贝，先写到临时文件，全部完成后再 rename 成目标文件。段数由挂载属性 `load_task.parallel_streams` 和 `load_task.min_bytes_per_stream` 控制。一个块就装得下的小文件不会被拆分。

### 任务类型插件化

最近合入的代码在 Worker 侧定义了任务插件接口 `JobPlugin` 和注册表 `JobRegistry`。每种任务类型声明自己的类型、名称和资源类别（网络、远程、磁盘 IO、CPU），并自己负责解析任务内容。目前 Transfer 支持 Load 和 Export 两类任务。以后新增任务类型，可以以插件的方式接入 Worker，调度框架不用改。接口已经定下来，和调度、上报的对接还在进行中。

## 四、兼容多种场景

### 存储后端

Transfer 通过 Curvine 的统一文件系统层访问 UFS，目前支持：

- S3 及兼容 S3 协议的存储
- 阿里云 OSS、OSS-HDFS
- Google Cloud Storage
- Azure Blob
- 腾讯云 COS、COSN
- HDFS、WebHDFS
- 本地文件

源和目标都用 URI 表示。`cv load s3://...` 和 `cv load hdfs://...` 走的是同一条流程。

### 根据目标存储选择提交方式

往目标端写数据时，最需要处理的问题是“写到一半失败了怎么办”。Transfer 会根据目标类型选择提交方式。

**目标是 Curvine，或者是支持原子 rename 的 UFS（比如 HDFS）。** 先写临时文件，写完再 rename 到最终路径。中途失败时，最终路径上的文件不受影响。

**目标是对象存储（S3、OSS、GCS、Azure Blob、COS）。** 这些存储的 rename 实际上是在服务端把整个对象复制一份再删掉原对象，相当于多做一次完整拷贝。S3 单次 CopyObject 还有 5 GiB 的上限，超过这个大小的文件根本无法通过 rename 提交。所以对这类目标，Transfer 直接写最终的 key，分片上传完成时对象才一次性可见。

直接写少了 rename 这一步，就需要另外保证重试不出问题。Transfer 在上传前，会在 Curvine 的源文件上写入扩展属性，记录 job、run、task 和源、目标路径。日志回放重试同一个写回时，如果发现目标对象已经是这次任务写出的，就直接报告完成，不会重复上传，也不会因为 `overwrite=false` 让日志回放卡住。

### 多种提交方

- **命令行**：`cv load`、`cv export`，加 `-w` 等待任务完成；
- **应用程序**：Java SDK 提供 `submitLoadTransfer`、`submitExportTransfer`、`getTransferStatus`、`cancelTransfer`、`retryTransfer`；
- **读路径**：挂载点开启自动缓存后，客户端读 UFS 文件时提交 Load 任务，在后台完成缓存；
- **写路径**：`fs_mode` 挂载点上的数据写进 Curvine 后，Master 回放元数据日志，通过 Transfer 提交 Export 任务写回 UFS。这条路径的提交者身份是固定的，Master 重启后提交的 request id 不变，不会产生重复任务。

每个 Job 都记录了提交者（submitter）和租户（tenant）。`cv transfer list` 可以按租户筛选，`cv transfer tenants` 按租户统计排队中、执行中、成功和失败的任务数。

## 五、出问题时怎么处理

**Worker 挂了或卡住。** Task 超过 60 秒没有上报，会被标记为 Stale。Scheduler 先去对应的 Worker 查询这个 Task 的实际状态。Worker 暂时连不上时，Scheduler 保留当前这次尝试，不急着重发。确认需要重试后，Task 回到 Pending 重新分发，默认最多重试 3 次。

**过期消息。** 每次分发都带上 Worker 的会话 ID 和本次尝试的编号（attempt_id）。Worker 重启后会话 ID 会变，发给旧会话的任务会被拒绝。旧尝试迟到的上报，也不会覆盖新尝试的进度。

**Master 切主。** 嵌入模式下，新的 Leader 追平日志后会启动自己的调度器，继续处理待写回的数据。写回任务由日志驱动，新 Leader 会用相同的 request id 重新提交，所以不会重复写。项目里的 `ufs_replay_failover_test` 测试会起 3 个 Master、杀掉 Leader，验证的就是这个过程。嵌入模式的 Store 在内存里，切主后旧 Leader 上的 Job 记录不会保留。需要 Job 记录在切主后仍然可查的场景，建议使用独立部署加持久化 Store。

**缓存被清掉。** 自动缓存使用固定的 request id，同一个文件再次提交时，会拿到之前那个已经完成的 Job。如果 Transfer 发现这个 Job 写出的缓存已经失效（比如所在的 Worker 下线了），会自动重跑一次。重跑有冷却时间，同一个文件不会被反复触发。

## 六、常用命令

```bash
# 在已挂载的目录上，把 UFS 数据加载进 Curvine，并等待完成
cv load s3://bucket/dataset /dataset -w

# 把 Curvine 里的数据写回挂载的 UFS
cv export /dataset/output -w

# 查看、追踪、取消、重跑
cv transfer list
cv transfer status <job_id>
cv transfer tasks <job_id>
cv transfer cancel <job_id>
cv transfer retry <job_id>

# 按租户统计
cv transfer tenants
```

## 七、写在最后

Transfer 把 Curvine 里所有的数据搬运收进了一套流程：一套状态机、一套重试规则、一套查询接口。小集群直接用嵌入模式，不增加任何运维成本；规模上来以后，改几行配置就能切到独立部署，多实例共享一个数据库。接下来，任务插件接口会和调度、上报完成对接，更多类型的任务会通过插件接入同一套框架。

Curvine 是开源项目，欢迎试用和参与：https://github.com/CurvineIO/curvine
