# Alibaba WAF 日志接入与存储设计（SLS → OpenSearch）

- 文档版本：2.0
- 日期：2026-12-01
- 范围：Alibaba Cloud WAF 3.0 → Alibaba Cloud SLS → self-managed OpenSearch
- 状态：PoC 设计已确认；具体 SDK/API 行为、字段和容量仍需 M1 验证

## 1. 目标与范围

将 SLS 中的 WAF 原始日志导入部署在 Kubernetes 的自托管 OpenSearch，供后续检索、检测、关联和 AI 研判使用。

- 初始回填：最近 7 天的历史日志。
- 实时采集：通过 SLS Consumer Group 持续消费新日志。
- 存储保留：OpenSearch 中原始日志保留 7 天；SLS 仍是上游来源。
- 运行规模：一个 Python ingestion worker，Kubernetes Deployment 单副本。
- SDK：Alibaba 官方 Python SLS SDK；OpenSearch 官方 Python client（opensearch-py）。
- PoC 不引入 Kafka、Redis 或额外消息队列。

## 2. 总体数据流

```text
Alibaba Cloud WAF 3.0
        |
        v
Alibaba Cloud SLS
        |
        +------------------------------+
        |                              |
        v                              v
SLS Consumer Group               SLS Historical Query
(live stream)                    (last 7 days)
        |                              |
        +---------------+--------------+
                        v
              Python Ingestion Worker
       parse / preserve raw / add metadata
       stable ID / retry / bulk indexing
                        |
                        v
              Self-managed OpenSearch
                Kubernetes deployment
                 waf-raw-* indices
                    7-day retention
```

## 3. Python worker 模块

| 模块 | 职责 |
|---|---|
| SLS client | 使用官方 SDK 初始化只读 SLS 客户端 |
| Live consumer | 使用 Consumer Group 消费各 shard 的新日志 |
| Historical backfill | 使用 SLS 查询 API 按时间窗口和分页回填最近 7 天 |
| Record processor | 保留原始字段，校验记录并添加 ingestion metadata |
| OpenSearch writer | Bulk 写入、检查逐条结果、有限重试 |
| Checkpoint manager | 管理每个 shard 的 live checkpoint 和独立 backfill 进度 |
| Health/metrics | 暴露 worker 状态、消费延迟、回填进度、写入失败和重试指标 |

单个 worker 进程可运行 live consumer 与 backfill orchestration 两个并发任务；这不是两个独立 Deployment，也不要求增加第二个 worker。

## 4. 启动顺序：先启动实时消费，再执行历史回填

目标是在回填历史数据期间也持续接收新日志，避免先回填、后启动实时消费所形成的时间缺口。

1. 初始化 SLS Consumer Group，检查各 shard 的 checkpoint，并建立实时消费起点 T0。新 Consumer Group 的初始读取位置/游标语义必须通过官方文档和目标 Logstore 实测确认；不能假设默认一定从最新位置开始。
2. 启动 live consumer，开始读取新日志并写入 OpenSearch。记录每个 shard 的消费进度。
3. 在 live consumer 持续运行时，启动独立的历史回填任务，查询最近 7 天日志。按有限时间窗口切片并分页，避免单次超大查询。
4. 历史回填和实时消费可能覆盖相同记录。两条路径使用相同的稳定文档 ID，重复写入应覆盖同一文档而不是产生重复记录。
5. 回填完成后，live consumer 不停止，持续处理新日志。

`T0` 是启动实时消费时记录的边界，不是未经验证的默认 Consumer Group 行为。回填时间范围应覆盖 `[now - 7 days, T0]`，并按实测日志延迟和时间精度设置边界 overlap；如有必要，执行一次短窗口 reconciliation 查询补齐迟到写入。历史任务不得修改 live consumer 的 shard checkpoint。

## 5. Checkpoint、重试与交付语义

### Live consumer

- 按 SLS Consumer Group 的 shard checkpoint 恢复消费。
- 只有对应批次成功写入 OpenSearch 后，才提交/推进 SLS checkpoint。
- OpenSearch 写入失败时不推进 checkpoint，让记录可重新消费。
- 若 OpenSearch 已写入但 checkpoint 提交失败，重放会发生；稳定文档 ID 使重放幂等。
- 这是 at-least-once + idempotent writes，不宣称端到端 exactly-once。

### Historical backfill

- 使用独立的 backfill job state，保存时间切片、分页位置、完成状态和失败信息。
- 只有当前页成功写入 OpenSearch 后才推进该页进度。
- 失败后从最近一个安全进度重试；重复页由稳定文档 ID 去重。
- 历史回填不推进或覆盖 Consumer Group checkpoint。

## 6. 稳定文档 ID 与原始数据保留

- 优先使用 SLS 可提供的稳定记录身份/游标信息（例如 shard 与记录位置等，具体字段以 SDK 返回值验证为准）。
- 若没有可用的源端唯一 ID，才使用 source identity、event time 和规范化原始记录计算 fingerprint；必须用真实样本验证碰撞风险，避免把两条内容相同但实际独立的请求错误合并。
- 保留完整原始 WAF 字段和值，不用标准化结果覆盖原始字段。
- 可增加独立 metadata：source project/logstore、WAF log category（若可确认）、event time、SLS ingestion/source reference、ingested_at、pipeline_version。
- 事件时间与采集时间分开保存；不得把迟到日志的 event time 改写为 ingestion time。

## 7. OpenSearch 索引与保留

- 索引族：`waf-raw-*`；PoC 可按天建索引。
- 使用显式/受控 mapping，避免动态字段导致 mapping explosion。
- 常用检索字段包括时间、源/客户端 IP、host、URI、HTTP method、WAF action/rule 等；最终字段以真实 SLS 样本和字段清单为准。
- 使用 OpenSearch Bulk API，并检查每个 item 的结果；不能只依据 HTTP 请求整体成功就认为全部文档写入成功。
- 使用 Index State Management（ISM）或等效策略，在 7 天后删除过期 raw indices。
- 评估磁盘容量时计入副本、索引开销和实际压缩率；不能简单把 SLS 原始字节数当作 OpenSearch 磁盘占用。

## 8. 单 Worker Kubernetes 部署

- 一个 Deployment，replicas=1。
- 使用 Recreate 更新策略，避免滚动更新时新旧两个 worker 同时运行并争抢同一 Consumer Group。
- SLS 凭据通过 Kubernetes Secret 或工作负载身份注入；不写入镜像、ConfigMap 或 Git。
- 配置 readiness/liveness 与 graceful shutdown；退出前停止拉取新批次，完成/安全放弃当前批次，未成功写入的批次不提交 checkpoint。
- 监控 Consumer Group lag、最后成功 checkpoint、OpenSearch bulk failure、backfill progress、worker restart 和磁盘水位。

## 9. 故障处理与数据质量

- SLS 暂时不可用：退避重试，不丢弃 checkpoint。
- OpenSearch 不可用或 bulk 部分失败：重试失败文档；对应 live checkpoint 不推进。
- 单条坏记录：记录错误和来源引用，隔离到可审计的失败记录路径；不得静默丢弃。
- 消费积压：监控 lag，并确认 SLS 日志保留时间足以覆盖最长恢复时间。
- 写入成功、checkpoint 失败：允许重放，由稳定 ID 幂等处理。
- 定期核对 SLS 与 OpenSearch 在同一时间窗口内的数量、失败数和时间范围，识别缺口。

## 10. M1 必须验证的事项

1. 官方 Python SLS SDK 的当前包名/版本、Consumer Group API、checkpoint API 和异常语义。
2. 新 Consumer Group 的初始读取位置，以及如何明确建立 T0/各 shard 起点。
3. Consumer Group 的 shard 分配、checkpoint 持久化、rebalance 和 shutdown 行为。
4. 历史查询 API 的分页、时间精度、最大窗口、限流和查询成本。
5. SLS 返回记录是否暴露稳定的 shard/offset/log identity。
6. WAF 三类日志及 API Security 专属遥测的实际投递情况。
7. OpenSearch 集群容量、mapping、Bulk API 限制、ISM 配置和 7 天实际磁盘占用。
8. 在 OpenSearch 停机、worker 重启、checkpoint 提交失败和历史回填重跑时验证无静默丢失。

## 11. PoC 验收标准

- 启动时先建立并运行 live consumer，再开始 7 天历史回填。
- 回填期间新日志仍持续进入 OpenSearch。
- live 与 backfill 重叠不会产生重复文档。
- OpenSearch 写入失败时不推进对应 live/backfill checkpoint。
- worker 重启后可从 checkpoint 恢复。
- 原始字段得到保留，失败记录可审计。
- OpenSearch raw logs 按 7 天策略过期。
- 单个 Kubernetes worker 可在预期日志量下持续运行；容量以实测为准。
