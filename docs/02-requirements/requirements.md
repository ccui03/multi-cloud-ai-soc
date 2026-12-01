# 需求规格说明（Alibaba WAF AI Threat Analysis）

- 版本：3.0
- 日期：2026-12-01
- 范围：Alibaba Cloud WAF 3.0 + Alibaba Cloud SLS only
- 状态：规划基线；按 Roadmap 分阶段验收

## 1. 产品目标

从 Alibaba Cloud SLS 读取 Alibaba Cloud WAF 3.0 日志，分析 Core Web Protection、Bot Management、API Security 三个保护领域的安全行为。通过字段治理、确定性检测、统计、行为聚合、跨模块关联和 Evidence Pack 驱动的 LangGraph 调查，生成可追溯威胁判断。

字段语义以 [Alibaba WAF 3.0 官方日志字段文档](https://help.aliyun.com/en/waf/web-application-firewall-3-0/fields-in-logs) 为依据，字段实际可用性以 SLS 样本验证为准。API Security 专属事件/字段必须单独验证。

## 2. 范围边界

**范围内**
- Alibaba WAF 3.0 → Alibaba Cloud SLS，只读查询。
- WAF 日志 Schema Profile、Field Inventory、语义状态和版本化映射。
- Normalized Event、Detection Signal、Alert Group、Incident Candidate。
- Core Web、Bot、API Security 相关检测与跨模块关联（以实测数据为前提）。
- Evidence Pack、LangGraph 调查、结构化结论、反证和建议。
- 手动/定时统一 Analysis Task；最小日志查询、详情、AI 分析和证据定位 UI。

**范围外**
- 多云、多厂商、其他 WAF 和其他安全设备。
- Tencent CLS。
- 完整 SIEM/SOAR、自动封禁、WAF 策略写入。
- 全量复制 SLS 原始日志。
- 无容量证据引入 Kafka、Redis、OpenSearch、ClickHouse、图数据库或 Kubernetes。
- 生产级 HA、多租户 SaaS、完整案件生命周期。

## 3. 功能需求

| ID | 功能 | 描述 | 优先级 |
|---|---|---|---|
| FR-001 | SLS 数据源配置 | 配置 Alibaba Cloud 账号/Region/Project/Logstore 和凭据引用 | P0 |
| FR-002 | 连接/权限检查 | 验证 SLS 只读访问、查询范围和索引 | P0 |
| FR-003 | 查询与增量读取 | 时间过滤、分页、overlap、Checkpoint、重试和幂等 | P0 |
| FR-004 | 原始证据引用 | 保存 SLS 来源、查询范围和原始记录定位信息 | P0 |
| FR-005 | Schema Profiler | 识别字段路径、类型、覆盖率、枚举、共现和变化 | P0 |
| FR-006 | Alibaba WAF Field Inventory | 记录官方语义、Required/Optional、模块、敏感级别和实测覆盖 | P0 |
| FR-007 | Schema Evolution | 发现新增/消失字段、类型变化和未知枚举 | P1 |
| FR-008 | 数据脱敏 | Cookie、Authorization、Token、Body 等默认脱敏/排除 | P0 |
| FR-009 | Normalization | 标准化时间、请求、模块、规则、动作，保留原始字段和版本 | P0 |
| FR-010 | 日志检索 | 按时间、IP、Host、URI、模块、规则和动作检索 | P1 |
| FR-011 | 确定性检测 | SQLi、XSS、命令/路径探测、扫描和异常行为检测 | P0 |
| FR-012 | Bot 分析 | 基于场景、客户端标识、指纹和行为特征分类 | P1 |
| FR-013 | API Security 分析 | 仅在 M1 验证 API 遥测后定义可测检测能力 | P1 |
| FR-014 | 行为聚合 | Detection Signal → Alert Group → Incident Candidate | P0 |
| FR-015 | 跨模块关联 | 关联 Core Web、Bot、API Security 证据并记录关系理由 | P1 |
| FR-016 | Evidence Pack | 统计、时间线、样本、反证、未知、来源和截断状态 | P0 |
| FR-017 | AI 调查 | LangGraph 固定流程、只读补充查询、五级 Verdict | P1 |
| FR-018 | 证据化报告 | 输出事实、推断、未知、证据 ID、置信度和建议 | P1 |
| FR-019 | 人工反馈 | 记录确认/驳回、误报原因和标签 | P1 |
| FR-020 | 审计与预算 | 记录查询、工具、模型版本、成本和任务状态；后端强制预算 | P0 |
| FR-021 | 手动/定时任务 | 同一 Analysis Task 和分析引擎；无候选跳过 LLM | P0 |
| FR-022 | 最小 UI | 日志查询/详情、分析入口、任务状态、结果和证据定位 | P1 |

## 4. Field Inventory 要求

每个字段记录原始名称/路径、类型、官方说明与 URL、Required/Optional、所属保护模块、实测出现次数/覆盖率、枚举、启用设置、敏感级别、LLM 可见性、标准化规则、版本和语义状态（documented / observed / inferred / unknown / not_applicable）。

自动画像只能发现结构和统计关系，不能推断安全语义。字段缺失或未知枚举不得被默认映射为 allow/block。

## 5. Normalized Event 语义

至少保留：
- Identity：event_id、fingerprint、source_id、request_traceid。
- Time：event_time、ingest_time。
- Client/Target：real_client_ip、src_ip、host、matched_host、request_uri/path、method。
- WAF：final_action、final_plugin、final_rule_id/type；模块级 action/rule/test 字段。
- HTTP/Origin：status、upstream_status、upstream_addr、upstream_response_time。
- Provenance：SLS Logstore、source reference、原始字段、parser/mapping version。
- Extensions：未映射的 Alibaba WAF 原始字段和模块扩展。

必须区分检测命中、模块动作、最终动作、观察/测试模式、HTTP 状态和后端影响。不能仅凭 status 或字段缺失推断 allow/block。

## 6. AI 与安全要求

Agent 主要读取 Evidence Pack；只读工具按需补充少量上下文。输出 verdict：confirmed_malicious、likely_malicious、likely_legitimate、confirmed_legitimate、inconclusive，并给出 facts、inferences、unknowns、supporting/counter evidence IDs、severity、confidence、recommendations 和 human_review_required。

日志中的 URL、Header、Cookie、UA、Query、Body 和响应片段均是不可信输入。云凭据不进入 Prompt。后端强制用户授权、时间范围、最大记录数、字段权限、超时、预算和审计。AI 不自动执行 WAF 写操作。

## 7. 非功能与验收

可追溯、可恢复、可审计、可测试、预算可控。M1 先取得脱敏真实样本和查询成本基线；不在缺少数据时虚构准确率、延迟和费用目标。评估预筛选召回率、聚合错误合并/漏合并、Evidence Pack 覆盖率、AI Precision/Recall/F1、Inconclusive、Grounding、成本和端到端时延。
