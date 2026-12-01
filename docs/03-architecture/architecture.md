# 总体架构（Alibaba WAF 3.0 AI Threat Analysis）

- 版本：3.0
- 日期：2026-12-01
- 范围：Alibaba Cloud WAF 3.0 / Alibaba Cloud SLS only
- 状态：规划架构；实现能力按 Roadmap 验收

## 1. 架构目标

围绕 Alibaba Cloud WAF 3.0 的 Core Web Protection、Bot Management、API Security 三个保护领域，构建从 SLS 日志到可追溯 AI 威胁判断的最小闭环。系统不建设多云/多厂商抽象层。

## 2. 逻辑架构

```text
Alibaba Cloud WAF 3.0
  Core Web Protection / Bot Management / API Security
                      |
                      v
              Alibaba Cloud SLS
                      |
                      v
        SLS Query Service (read-only)
                      |
                      v
        Parse / Validate / Deduplicate
                      |
                      v
       Alibaba WAF Field Inventory / Normalizer
                      |
                      v
        Deterministic Detection & Statistics
                      |
                      v
        Alert Group / Incident Candidate
                      |
                      v
                 Evidence Pack
                      |
                      v
             LangGraph Investigation
                      |
                      v
           Verdict / Alert / Recommendation
                      |
                      v
                 Human Review
```

## 3. 主要组件

| 组件 | 职责 |
|---|---|
| SLS Query Service | 只读认证、查询计划、时间过滤、分页、限速、重试、错误和预算控制 |
| Schema Profiler | 发现字段路径、类型、覆盖率、枚举和 Schema Drift |
| Alibaba WAF Field Inventory | 官方语义、Required/Optional、模块、敏感级别、实测覆盖率和版本 |
| Normalizer | 生成标准化 WAF Event；保留原始字段、SLS 引用和映射版本 |
| Detection Engine | 规则命中、频率统计、扫描/异常行为和业务误报候选 |
| Correlation Engine | 聚合 Alert Group、关联 Incident Candidate，支持三个保护领域跨模块关联 |
| Evidence Pack Builder | 统计、时间线、代表性样本、反证、未知、来源、抽样和截断元数据 |
| LangGraph Agent | 固定研判流程；按需调用后端只读工具；生成结构化 Verdict |
| Task/Scheduler/Worker | 手动/定时统一 Analysis Task、Checkpoint、预算和恢复 |
| PostgreSQL | 任务、标准化事件/信号、聚合引用、Evidence Pack 元数据、结果和审计 |

## 4. 数据对象链

Raw Record → Normalized Event → Detection Signal → Alert Group → Incident Candidate → Evidence Pack → Investigation Result。

Raw Record 留在 SLS；项目数据库仅保存必要字段、引用和分析结果。Incident Candidate 不等于已确认事件，须人工审核。

## 5. 关键架构原则

1. **Alibaba WAF-specific semantics**：字段和动作解释来自官方文档与真实 SLS 样本。
2. **Deterministic before AI**：解析、去重、规则、统计、聚合和抽样不交给 LLM。
3. **Evidence first**：LLM 以 Evidence Pack 为主要事实输入，不扫描全量日志。
4. **Cross-module correlation**：只在 Core Web、Bot、API Security 之间关联；关系必须有证据和强度。
5. **Unknown preservation**：未知字段/枚举、缺失动作、查询失败和截断均显式保留。
6. **Read-only by default**：Agent 不持有云凭据，不调用 WAF 写 API。
7. **Measured simplicity**：PoC 使用 Python、PostgreSQL、轻量 Worker 和 Docker Compose；额外基础设施须有容量证据。

## 6. API Security 数据边界

通用 WAF log fields 文档不自动等于完整 API Security 遥测契约。M1 必须确认 API Security 专属事件类型、字段、投递配置、SLS 查询方式和关联标识。未验证前，该领域的字段和检测能力标记 pending_validation。

## 7. 安全边界

所有查询由后端校验身份、数据源范围、时间范围、字段权限、最大记录数、超时和预算。日志中的 URL、Query、Header、Cookie、Body、UA 和响应内容是不可信数据。敏感内容脱敏后才可进入 Evidence Pack。模型输出必须引用证据 ID，事实/推断/未知分离。
