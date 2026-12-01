# 总体架构（Alibaba WAF 3.0 AI Threat Analysis）

- 版本：4.0
- 日期：2026-12-01
- 范围：Alibaba Cloud WAF 3.0 / Alibaba Cloud SLS only
- 状态：PoC 规划架构；实现能力按 Roadmap 验收

## 1. 架构目标

围绕 Alibaba Cloud WAF 3.0 的 Core Web Protection、Bot Management、API Security 三个保护领域，构建从 SLS 原始日志接入、短期存储到可追溯 AI 威胁判断的最小闭环。

## 2. 逻辑架构

```text
Alibaba Cloud WAF 3.0
  Core Web Protection / Bot Management / API Security
                      |
                      v
              Alibaba Cloud SLS
                      |
          +-----------+------------+
          |                        |
          v                        v
   SLS Consumer Group        SLS Historical Query
   live consumption          previous 7 days
          |                        |
          +-----------+------------+
                      v
          Python Ingestion Worker
        (one Kubernetes replica)
                      |
          preserve raw / stable ID
          bulk write / checkpoints
                      |
                      v
          Self-managed OpenSearch
          raw WAF logs / 7-day TTL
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
| SLS live consumer | 使用官方 Python SLS SDK 的 Consumer Group 持续消费新日志 |
| Historical backfill | 使用 SLS 查询 API 分页回填最近 7 天；独立进度，不修改 live checkpoint |
| Python ingestion worker | 单进程协调 live consumption、backfill、解析、幂等和重试 |
| OpenSearch | 自托管于 Kubernetes，保存完整 raw WAF logs 7 天 |
| Checkpoint manager | live shard checkpoint 与历史回填进度分开管理 |
| Schema Profiler | 发现字段路径、类型、覆盖率、枚举和 Schema Drift |
| Alibaba WAF Field Inventory | 官方语义、Required/Optional、模块、敏感级别、实测覆盖率和版本 |
| Normalizer | 生成标准化 WAF Event；保留原始字段、SLS 引用和映射版本 |
| Detection Engine | 规则命中、频率统计、扫描/异常行为和业务误报候选 |
| Correlation Engine | 聚合 Alert Group、关联 Incident Candidate，支持三个保护领域跨模块关联 |
| Evidence Pack Builder | 统计、时间线、代表性样本、反证、未知、来源、抽样和截断元数据 |
| LangGraph Agent | 固定研判流程；按需调用后端只读工具；生成结构化 Verdict |
| Task/Scheduler | 管理分析任务、预算和恢复；与日志 ingestion worker 职责分离 |

## 4. 数据对象链

Raw SLS Record → OpenSearch Raw Document → Normalized Event → Detection Signal → Alert Group → Incident Candidate → Evidence Pack → Investigation Result。

SLS 是上游来源；OpenSearch 是 PoC 的 7 天 raw-log 查询存储。Incident Candidate 不等于已确认事件，须人工审核。

## 5. 关键架构原则

1. **Alibaba WAF-specific semantics**：字段和动作解释来自官方文档与真实 SLS 样本。
2. **Live first**：先启动 SLS Consumer Group 实时消费，再执行 7 天历史回填；两条路径可重叠。
3. **At-least-once + idempotency**：OpenSearch 写入成功后才推进对应 checkpoint；重放由稳定文档 ID 处理，不宣称 exactly-once。
4. **Raw preservation**：完整保留原始字段，标准化字段独立存放。
5. **Deterministic before AI**：解析、去重、规则、统计、聚合和抽样不交给 LLM。
6. **Evidence first**：LLM 以 Evidence Pack 为主要事实输入，不扫描全量日志。
7. **Cross-module correlation**：只在 Core Web、Bot、API Security 之间关联；关系必须有证据和强度。
8. **Measured simplicity**：PoC 使用一个 Python worker、Kubernetes 单副本和自托管 OpenSearch；不引入 Kafka。

## 6. API Security 数据边界

通用 WAF log fields 文档不自动等于完整 API Security 遥测契约。M1 必须确认 API Security 专属事件类型、字段、投递配置、SLS 查询方式和关联标识。未验证前，该领域的字段和检测能力标记 pending_validation。

## 7. 安全与可靠性边界

所有 SLS 查询受时间范围、分页、速率和权限限制。日志中的 URL、Query、Header、Cookie、Body、UA 和响应内容是不可信数据。敏感内容脱敏后才可进入 Evidence Pack。模型输出必须引用证据 ID，事实/推断/未知分离。OpenSearch 写入和 checkpoint 推进必须遵循先写入、后确认的顺序。
