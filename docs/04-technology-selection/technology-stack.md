# 技术选型与评估原则（Alibaba WAF AI Threat Analysis）

- 版本：3.0
- 日期：2026-12-01
- 范围：Alibaba Cloud WAF 3.0 + Alibaba Cloud SLS

## 1. 选型原则
技术选择服务于 Alibaba WAF 日志分析场景。优先低资源、可复现、易维护组件。先测量真实 SLS 查询、日志量和模型成本，再决定是否增加基础设施。

## 2. PoC 技术基线

| 能力 | 选择 | 评估重点 |
|---|---|---|
| WAF 日志源 | Alibaba Cloud SLS | 查询、时间过滤、分页、限流、延迟、费用 |
| 接入 | Python + Alibaba SLS SDK/API | 只读权限、查询、分页、错误语义 |
| Schema Profiler | Python | 字段路径、类型、覆盖率、枚举、共现、漂移 |
| Field Inventory | 版本化配置/元数据 | 官方语义、Required/Optional、实测覆盖、敏感级别 |
| Normalizer | Python | Alibaba WAF 字段映射、原始字段、版本、provenance |
| Detection/Aggregation | Python 确定性逻辑 | 规则、窗口统计、行为聚合、跨模块关联 |
| Database | PostgreSQL + JSONB | 任务、事件、信号、分组、证据和审计 |
| Agent Workflow | LangGraph | 固定调查流程、只读工具、结构化输出 |
| Background Tasks | Python Worker/Scheduler | 五分钟目标频率可行性、恢复和预算 |
| Deployment | Docker Compose | 单机低成本、可复现 |
| Frontend | React + TypeScript（后续） | 最小日志到 AI 分析闭环 |

## 3. PoC 暂不引入
Kafka、Redis、OpenSearch、ClickHouse、图数据库、TheHive、Shuffle 和 Kubernetes 均暂不部署。只有实测证明 SLS 查询、PostgreSQL 或轻量 Worker 无法满足性能/容量要求时才重新评估。

## 4. 数据与模型约束
原始日志保留在 SLS；项目库保存必要标准化记录、引用和分析结果。Required 与 Optional fields 分别登记；启用 Optional fields 只影响之后写入的日志，不回填历史数据。载荷类字段默认不进入模型；按需回查、脱敏、限制长度和审计。LLM 只接收 Evidence Pack；只读工具由后端执行授权、预算和字段过滤。模型按安全分析质量、结构化输出稳定性、数据合规、延迟和成本评估。

## 5. 重新评估机制
新增组件前提交 ADR，说明明确问题、量化证据、轻量替代方案、资源/授权/运维成本、数据迁移与退出成本，以及对安全边界的影响。
