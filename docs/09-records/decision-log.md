# Decision Log

记录项目已确认决策。未验证的字段、能力、阈值和运行参数必须标记 Proposed 或 Unknown。

| 日期 | 决策 ID | 主题 | 状态 | 决策 |
|---|---|---|---|---|
| 2026-11-26 | DEC-000 | GitHub 项目管理 | Accepted | GitHub Repository 为项目正式版本来源 |
| 2026-11-26 | DEC-002 | SIEM 方案 | Accepted | 不复用 QRadar；PoC 不部署独立传统 SIEM |
| 2026-11-26 | DEC-003 | 原始日志处理 | Superseded | 原始日志默认留在源端；该决策由 DEC-024 的 7 天 OpenSearch raw-log 缓存策略取代 |
| 2026-11-26 | DEC-004 | PoC 资源规模 | Superseded | 小规模、低成本；部署基线由 DEC-024 更新为 Kubernetes 单 worker + 自托管 OpenSearch |
| 2026-11-26 | DEC-006 | 首期权限 | Accepted | 只读；云端写操作不在默认范围 |
| 2026-11-26 | DEC-007 | 基础设施 | Superseded | 不部署 Kafka/Redis 等额外中间件；OpenSearch 与 Kubernetes 由 DEC-024 纳入 PoC |
| 2026-11-26 | DEC-010 | 规划优先 | Accepted | 当前优先完善产品需求、场景、数据模型、验收指标和路线图 |
| 2026-11-26 | DEC-011 | 安全语义治理 | Accepted | Schema 分析只发现结构；安全语义须由官方文档、样本和测试确认；未知值不猜测 |
| 2026-11-26 | DEC-012 | AI 研判对象 | Accepted | Alert Group 聚合后形成 Incident Candidate；Candidate 是主要调查对象，人工确认后才成为正式 Security Incident |
| 2026-11-26 | DEC-013 | WAF 策略调整权限 | Accepted | AI 只生成策略优化建议，由安全人员人工审核执行 |
| 2026-11-26 | DEC-014 | 研判结论 | Accepted | confirmed_malicious、likely_malicious、likely_legitimate、confirmed_legitimate、inconclusive |
| 2026-11-26 | DEC-015 | 分析任务触发 | Accepted | 手动和定时分析创建统一 Analysis Task 并复用同一引擎 |
| 2026-11-26 | DEC-016 | 核心分析引擎 | Accepted | 采用数据质量/去重、确定性检测、行为聚合、Evidence Pack、固定 LangGraph 和人工标注评估 |
| 2026-11-26 | DEC-019 | 预算门禁 | Accepted | 查询和模型预算必须后端强制；预算未配置前定时分析关闭 |
| 2026-12-01 | DEC-020 | 项目范围 | Accepted | 唯一 WAF 产品为 Alibaba Cloud WAF 3.0，唯一日志服务为 Alibaba Cloud SLS；覆盖 Core Web Protection、Bot Management、API Security；删除多云/多厂商规划 |
| 2026-12-01 | DEC-021 | 字段依据 | Accepted | Alibaba 官方 WAF 3.0 日志字段文档是字段语义依据；当前 SLS 样本验证实际覆盖。Required/Optional 分开管理 |
| 2026-12-01 | DEC-022 | API Security 遥测 | Accepted | API Security 专属事件类型、字段和交付路径需 M1 单独验证；不得从通用 WAF 字段推断 |
| 2026-12-01 | DEC-023 | 扫描频率 | Proposed | 每 5 分钟一次为目标；须测量日志延迟、SLS 查询耗时、限流和费用后确认 |
| 2026-12-01 | DEC-024 | PoC 日志接入与存储 | Accepted | 使用 Alibaba 官方 Python SLS SDK + OpenSearch 官方 Python client；一个 Python worker 部署在 Kubernetes（replicas=1），先启动 SLS Consumer Group 实时消费，再回填最近 7 天；raw logs 在 OpenSearch 保留 7 天；写入成功后推进 checkpoint，采用 at-least-once + 幂等 ID，不引入 Kafka |

## 影响与复核条件

- SLS 保持上游来源；PoC 将原始 WAF 日志复制到自托管 OpenSearch 并保留 7 天。
- 一个 Python ingestion worker + Kubernetes 单副本 + 自托管 OpenSearch 为 PoC 接入基线；不部署 Kafka/Redis。
- 跨模块关联不得只依赖 IP、UA 或时间邻近；必须保留关系理由和强度。
- WAF 命中、最终动作和 HTTP 状态不能单独证明后端 compromise。
- API Security 检测能力在遥测验证前保持 pending_validation。
- 五分钟扫描频率、聚合窗口、样本量、阈值和模型预算均需实测后配置。

## 决策记录模板

### DEC-XXX：标题

- 日期：
- 状态：Proposed / Accepted / Superseded
- 背景：
- 备选方案：
- 决策：
- 原因：
- 影响：
- 复核条件：
