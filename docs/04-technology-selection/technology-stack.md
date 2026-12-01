# 技术选型与评估原则（Alibaba WAF AI Threat Analysis）

- 版本：4.0
- 日期：2026-12-01
- 范围：Alibaba Cloud WAF 3.0 + Alibaba Cloud SLS

## 1. 选型原则

技术选择服务于 Alibaba WAF 日志分析 PoC。优先官方 SDK、官方维护的客户端、低复杂度和可恢复性。容量、日志延迟和费用以实测为准。

## 2. PoC 技术基线

| 能力 | 选择 | 评估重点 |
|---|---|---|
| WAF 日志源 | Alibaba Cloud SLS | 日志类型、查询、时间过滤、分页、延迟、限流、费用 |
| SLS SDK | Alibaba 官方 Python SLS SDK | Consumer Group、历史查询、checkpoint、错误语义 |
| Ingestion service | Python | 单 worker、live-first 启动、backfill、幂等、重试 |
| OpenSearch client | OpenSearch 官方 Python client（opensearch-py） | Bulk API、连接安全、重试和兼容版本 |
| Raw log storage | 自托管 OpenSearch | Kubernetes 部署、受控 mapping、7 天保留 |
| Deployment | Kubernetes Deployment，replicas=1 | Recreate 更新策略、Secret、健康检查、资源限制 |
| Schema Profiler | Python | 字段路径、类型、覆盖率、枚举、共现、漂移 |
| Field Inventory | 版本化配置/元数据 | 官方语义、Required/Optional、实测覆盖、敏感级别 |
| Normalizer | Python | Alibaba WAF 字段映射、原始字段、版本、provenance |
| Detection/Aggregation | Python 确定性逻辑 | 规则、窗口统计、行为聚合、跨模块关联 |
| Analysis metadata | PostgreSQL（如分析任务/审计需要） | 任务、信号、分组、证据和审计元数据 |
| Agent Workflow | LangGraph | 固定调查流程、只读工具、结构化输出 |
| Frontend | React + TypeScript（后续） | 最小日志到 AI 分析闭环 |

## 3. Ingestion 运行约束

- 一个 Python worker，Kubernetes Deployment 单副本。
- 同一进程协调 live Consumer Group 与历史 backfill；不部署第二个 ingestion worker。
- 启动时先建立并运行 live consumption，再启动最近 7 天历史回填。
- OpenSearch bulk 写入成功后才推进对应 checkpoint。
- live shard checkpoint 与 backfill job progress 分开保存。
- 采用 at-least-once + 稳定 ID 幂等写入；不声称 exactly-once。
- 不引入 Kafka、Redis 或其他消息队列。

## 4. OpenSearch 存储约束

- 使用自托管 OpenSearch，运行于 Kubernetes；不是 Alibaba Cloud 托管 OpenSearch 服务。
- 保存原始 WAF 日志，索引族暂定为 `waf-raw-*`。
- 保留期为 7 天，使用 ISM 或等效策略删除过期索引。
- 使用显式/受控 mapping，限制动态字段扩张。
- 磁盘容量按实际索引开销、压缩和副本测量，不以 SLS 原始字节数直接估算。

## 5. 不在 PoC 范围内

Kafka、Redis、ClickHouse、图数据库、TheHive、Shuffle、第二个 ingestion worker 和多云日志接入均不在当前 PoC 范围内。OpenSearch 与 Kubernetes 已属于当前确认的 PoC 技术基线。

## 6. 数据与模型约束

SLS 是上游来源，OpenSearch 保存 7 天原始日志供检索和分析。Required 与 Optional fields 分别登记；启用 Optional fields 只影响之后写入的日志，不回填历史数据。载荷类字段默认不进入模型；按需检索、脱敏、限制长度和审计。LLM 只接收 Evidence Pack；只读工具由后端执行授权、预算和字段过滤。

## 7. 重新评估机制

新增基础设施或改变 worker 数量前，记录明确问题、量化证据、轻量替代方案、资源/授权/运维成本、数据迁移与退出成本，以及对可靠性和安全边界的影响。
