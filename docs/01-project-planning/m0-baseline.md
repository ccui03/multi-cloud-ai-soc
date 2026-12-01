# M0 规划与设计基线（Alibaba WAF-only）

- 版本：2.0
- 日期：2026-12-01
- 状态：工作规划基线；实现须按里程碑验收
- 唯一数据源：Alibaba Cloud WAF 3.0 → Alibaba Cloud SLS

## 1. 产品定位与范围

建设专注 Alibaba Cloud WAF 3.0 的 AI 威胁分析平台。覆盖 Core Web Protection、Bot Management、API Security 三个保护领域，分析 SLS 中的 WAF 日志，识别攻击尝试、自动化行为、API 异常和可能的业务误报。

字段语义依据 [Alibaba Cloud WAF 3.0 官方日志字段文档](https://help.aliyun.com/en/waf/web-application-firewall-3-0/fields-in-logs)，实际字段可用性以当前 WAF 配置和 SLS 样本验证为准。API Security 专属日志/字段需单独验证，不能由通用 WAF 字段文档推断。

明确不做：多云/多厂商接入、Tencent CLS、其他 WAF、完整 SIEM/SOAR、无限期/全量日志湖、自动封禁或 WAF 策略写入、Kafka/Redis/ClickHouse/图数据库、生产级多租户 SaaS/HA。PoC 明确允许最近 7 天 raw WAF logs 写入自托管 OpenSearch。

## 2. 数据源与采集原则

- 原始数据源为 Alibaba Cloud SLS。当前假设相关日志位于现有 SLS Logstore；M1 核实 Project、Logstore、Region、索引和日志投递设置。
- 使用 Alibaba 官方 Python SLS SDK。实时日志通过 Consumer Group 消费；历史日志通过查询 API 分页回填。
- 启动顺序为 live-first：先建立并运行 Consumer Group，记录 T0，再执行最近 7 天历史回填；两条路径可重叠。
- 目标扫描频率为每 5 分钟一次；这不是未经验证的生产承诺。M1 测量日志写入延迟、查询完成时间、限流、数据量和费用后，确定调度周期、overlap 和安全延迟。
- SLS 保持上游来源；自托管 OpenSearch 保存 raw WAF logs，保留 7 天。分析元数据和任务状态可由 PostgreSQL 保存。

## 3. 核心处理链

```text
SLS Raw Record
 -> Data Quality / Parse / Deduplicate
 -> Alibaba WAF Field Mapping
 -> Normalized Event
 -> Detection Signal
 -> Alert Group
 -> Incident Candidate
 -> Evidence Pack
 -> LangGraph Investigation
 -> Verdict / Recommendation / Human Review
```

Deterministic-first：解析、去重、规则检测、滑动窗口统计、行为聚合、候选排序和样本选择由确定性逻辑完成。LLM 不扫描全部原始日志。Evidence Pack 是主要事实输入；仅在验证具体假设时，Agent 才可通过受控只读工具按需查询少量原始记录。

## 4. 领域对象

| 对象 | 定义 | AI 使用方式 |
|---|---|---|
| Raw Record | SLS 中原始记录；PoC 同步写入 OpenSearch 保存 7 天 | 检索/分析 |
| Normalized Event | 保留原始来源的标准化请求/安全事件 | 证据 |
| Detection Signal | 规则、统计或 WAF 模块产生的检测信号 | 进入聚合 |
| Alert Group | 相似信号/行为的时间窗口聚合 | 初步分诊 |
| Incident Candidate | 一个或多个 Alert Group 组成的疑似活动 | 主要调查对象 |
| Evidence Pack | 版本化证据快照 | 主要事实输入 |
| Analysis Task | 手动/定时分析的任务容器 | 管理状态、预算、版本和审计 |

Incident Candidate 不等于已确认 Security Incident。经人工确认后才可提升为正式安全事件。

## 5. 三模块分析与关联

- Core Web Protection：SQLi、XSS、命令注入、路径遍历、敏感文件探测等。
- Bot Management：场景动作/规则、client_id、JA3/JA4/HTTP2 指纹及可用 SDK 信号。
- API Security：API 发现、API 风险和异常 API 访问；以 M1 确认的专属日志/字段为准。

跨模块关联可使用已验证的 request trace ID/session ID、host/API identity、path/operation、时间序列、模块/规则/动作和行为特征。IP、UA 或时间邻近单独只能作为弱证据。必须记录关联理由、强度、证据 ID 和不确定性。

## 6. WAF 语义约束

必须分别表达攻击尝试、模块命中、模块动作、final_action/final_plugin、*_test 观察模式、HTTP status、upstream_status、后端是否到达和 compromise 证据。final_action 缺失不等于 allow；challenge 可能返回 HTTP 200；final_action 只表示最终优先级动作，不代表所有模块命中。未知字段/枚举保持 unknown。

## 7. LLM Evidence Pack 原则

Evidence Pack 至少包括查询范围、时间/时区、查询完整性、总记录数、过滤/去重数、候选数、模块/规则/动作分布、速率和基线统计、时间线、代表性脱敏样本、支持证据、反证、未知项、抽样方法、总体/样本数量、截断状态和可定位的 SLS 引用。样本不得冒充总体。URL、Query、Header、Cookie、Body、UA 等作为不可信数据并按策略脱敏。

## 8. AI 结论与安全边界

Verdict：confirmed_malicious、likely_malicious、likely_legitimate、confirmed_legitimate、inconclusive。输出事实、推断、未知、支持/反证 ID、严重性、置信度、建议、人工复核、范围和数据质量。置信度不是校准后的恶意概率。

Agent 工具只读；云凭据不进入 Prompt。查询时间范围、最大记录数、超时、字段权限、预算和审计由后端强制执行。AI 不自动封禁 IP、不修改 WAF 策略。

## 9. 里程碑

M0 范围/设计；M1 Alibaba WAF/SLS 日志和字段验证；M2 live-first ingestion、7 天历史回填、OpenSearch 存储、字段清单与幂等；M3 检测和行为聚合；M4 Evidence Pack；M5 LangGraph 调查；M6 手动/定时任务与最小 UI；M7 准确率、安全、成本和时延评估。

## 10. 待验证事项

当前 SLS 查询权限/403、Logstore 与索引、日志类型、必选/可选字段覆盖、可选字段开关、API Security 遥测、时间延迟、重复率、分页、限流、计费、五分钟扫描可行性、Evidence Pack 样本量和 Token 预算。未经验证不得把 Proposed 写成已实现事实。
