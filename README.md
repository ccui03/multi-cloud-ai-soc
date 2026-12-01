# Alibaba Cloud WAF AI Threat Analysis

面向 **Alibaba Cloud WAF 3.0** 的 AI 威胁分析平台。平台从 Alibaba Cloud SLS 读取 WAF 日志，覆盖 Core Web Protection、Bot Management 和 API Security 三个保护领域，通过确定性检测、行为聚合、跨模块关联和 LLM 证据研判发现攻击活动。

> 项目范围：仅 Alibaba Cloud WAF 3.0 + SLS  
> 当前阶段：项目规划与设计优先；未经明确计划和验收，不启动新代码开发  
> 规划基线：Alibaba WAF-only Plan v1.0

## 1. 产品目标

持续分析 Alibaba Cloud WAF 3.0 写入 SLS 的日志，识别单次攻击尝试和跨模块、多阶段攻击行为，减少逐条人工查看日志的工作量，并输出可解释、可追溯的安全告警。

本项目不是多云平台，也不是通用 SIEM/SOAR。所有字段语义以 [Alibaba Cloud WAF 3.0 官方日志字段文档](https://help.aliyun.com/en/waf/web-application-firewall-3-0/fields-in-logs) 为基础，并通过实际 SLS 样本验证。

## 2. 范围与约束

| 项目 | 当前规划 |
|---|---|
| WAF 产品 | Alibaba Cloud WAF 3.0 |
| 日志源 | Alibaba Cloud SLS；当前规划为同一 SLS Logstore 汇集相关 WAF 日志，需验证实际配置 |
| 保护领域 | Core Web Protection、Bot Management、API Security |
| 字段语义 | Alibaba 官方日志字段文档 + 实际 SLS 样本 |
| 采集方式 | 只读 SLS API；源端过滤、时间窗口查询、分页和按需回查 |
| 分析频率 | 目标每 5 分钟扫描一次；须根据日志延迟、查询成本和限流验证 |
| 存储 | PostgreSQL + JSONB 起步；原始日志留在 SLS |
| AI | LangGraph 固定调查流程；LLM 只接收 Evidence Pack 和少量按需补充证据 |
| 响应 | 只读；不自动封禁 IP、不自动修改 WAF 策略 |

## 3. 核心分析流程

```text
Alibaba Cloud WAF 3.0
  Core Web Protection / Bot Management / API Security
                    |
                    v
              Alibaba Cloud SLS
                    |
                    v
       Query / Parse / Validate / Deduplicate
                    |
                    v
       Normalize / Detect / Aggregate Behavior
                    |
                    v
       Cross-module Correlation / Incident Candidate
                    |
                    v
                 Evidence Pack
                    |
                    v
            LangGraph Investigation
                    |
                    v
          Verdict / Alert / Recommendation
```

**不把全部原始日志发送给 LLM。** 规则、统计、去重和行为聚合由确定性代码完成。LLM 主要分析候选行为的统计摘要、时间线、代表性样本、反证、未知项和来源引用；只有在需要验证假设时，才按需回查有限原始日志。

## 4. 三个保护领域

- **Core Web Protection**：SQL Injection、XSS、命令注入、路径遍历、文件包含、WebShell 等规则命中和请求行为。
- **Bot Management**：场景动作、规则、客户端标识、JA3/JA4/HTTP2 指纹及可用的 Web SDK/App SDK 特征。
- **API Security**：API 发现、API 访问行为、异常调用和 API 风险相关证据。其具体日志类型与字段不能仅凭通用 WAF 字段文档推断，必须在 M1 通过实际 SLS 数据和 Alibaba 产品文档确认。

跨模块关联必须基于明确的请求标识、目标、时间、行为特征和模块证据；不能仅凭 IP 相同就合并为同一攻击活动。

## 5. 关键设计文档

- [Alibaba WAF-only 项目计划](docs/01-project-planning/alibaba-waf-only-plan.md)
- [M0 规划与设计基线](docs/01-project-planning/m0-baseline.md)
- [项目章程](docs/01-project-planning/project-charter.md)
- [需求规格](docs/02-requirements/requirements.md)
- [总体架构](docs/03-architecture/architecture.md)
- [技术选型](docs/04-technology-selection/technology-stack.md)
- [项目路线图](docs/05-development-plan/roadmap.md)
- [项目执行计划](docs/05-development-plan/project-execution-plan.md)
- [AI Agent 设计](docs/06-ai-agent/agent-design.md)
- [日志接入设计](docs/07-api-design/log-ingestion-design.md)
- [核心分析引擎设计](docs/07-core-analysis-engine/core-analysis-engine-design.md)
- [Alibaba WAF 字段映射](docs/08-data-model/aliyun-waf-field-mapping.md)
- [决策记录](docs/09-records/decision-log.md)

## 6. 规划原则

1. 先验证真实 SLS 日志和字段，再冻结字段映射、检测规则和 Evidence Pack。
2. 官方文档说明字段语义；实际样本证明当前账号、实例和 Logstore 中的字段可用性。
3. 必选字段与可选字段分开管理；可选字段的启用会影响后续日志，不回填历史数据。
4. 保留原始字段、原始值和来源引用；未知字段/枚举保持 unknown。
5. 区分攻击尝试、模块命中、模块动作、最终动作、观察/测试模式、HTTP 状态、源站到达和 compromise。
6. URL、Query、Header、Cookie、Body、UA 等日志内容是不可信输入；脱敏后才能按策略进入模型。
7. 预算、权限、超时、最大返回量和审计由后端强制执行。

本仓库中已有代码不代表相关能力已通过真实数据验收。当前工作以项目计划、字段验证和设计评审为先。
