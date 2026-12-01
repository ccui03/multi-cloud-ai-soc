# Alibaba Cloud WAF AI Threat Analysis

专注于 **Alibaba Cloud WAF 3.0** 的 AI 威胁分析平台。平台从 Alibaba Cloud SLS 读取 WAF 日志，覆盖 Core Web Protection、Bot Management 和 API Security，通过确定性检测、行为聚合、跨模块关联和 LLM 证据研判发现攻击活动。

> 项目范围：仅 Alibaba Cloud WAF 3.0 + SLS  
> 当前阶段：项目规划与设计优先；未经明确计划和验收，不启动新代码开发  
> 规划基线：Alibaba WAF-only Plan v1.0

## 产品目标

持续分析 WAF 日志，识别单次攻击尝试和跨模块、多阶段攻击行为，减少逐条人工查看日志的工作量，并输出可解释、可追溯的安全告警。

## 范围与约束

| 项目 | 当前规划 |
|---|---|
| WAF 产品 | Alibaba Cloud WAF 3.0 |
| 日志源 | Alibaba Cloud SLS；目标使用现有 SLS Logstore，实际配置在 M1 验证 |
| 保护领域 | Core Web Protection、Bot Management、API Security |
| 字段语义 | [Alibaba 官方日志字段文档](https://help.aliyun.com/en/waf/web-application-firewall-3-0/fields-in-logs) + 实际 SLS 样本 |
| 采集方式 | 只读 SLS API；源端过滤、时间窗口查询、分页和按需回查 |
| 分析频率 | 目标每 5 分钟扫描一次；须按日志延迟、查询成本和限流验证 |
| 存储 | PostgreSQL + JSONB；原始日志留在 SLS |
| AI | LangGraph 固定调查流程；LLM 主要接收 Evidence Pack |
| 响应 | 只读；不自动封禁 IP、不自动修改 WAF 策略 |

## 核心分析流程

```text
Alibaba Cloud WAF 3.0
  Core Web / Bot Management / API Security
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

**不把全部原始日志发送给 LLM。** 解析、去重、规则、统计、聚合和样本选择由确定性逻辑完成。LLM 分析候选行为的统计摘要、时间线、代表性脱敏样本、反证、未知项和来源引用；只有验证假设时才按需回查少量原始记录。

## 三个保护领域

- **Core Web Protection**：SQL Injection、XSS、命令注入、路径遍历、敏感文件探测等。
- **Bot Management**：Bot 场景动作/规则、客户端标识、JA3/JA4/HTTP2 指纹及可用 SDK 特征。
- **API Security**：API 发现、API 风险和异常 API 访问。具体日志类型与字段必须在 M1 用 Alibaba 产品文档和真实 SLS 数据确认；不得从通用 WAF 字段文档臆造 API Security 字段。

跨模块关联必须基于经验证的请求标识、目标、时间、行为和模块证据；IP、UA 或时间邻近单独不能证明同一攻击活动。

## 关键文档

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
- [Alibaba WAF 字段清单](docs/08-data-model/aliyun-waf-field-mapping.md)
- [决策记录](docs/09-records/decision-log.md)

## 规划原则

1. 官方文档定义字段语义；真实 SLS 样本证明当前实例的字段可用性。
2. 必选与可选字段分开管理；启用可选字段只影响之后写入的日志，不回填历史数据。
3. 保留原始字段、原始值和来源引用；未知字段/枚举保持 unknown。
4. 区分攻击尝试、模块命中、模块动作、最终动作、测试模式、HTTP 状态、源站到达和 compromise。
5. URL、Query、Header、Cookie、Body、UA 等均是不可信数据；脱敏后按策略进入模型。
6. 查询预算、权限、超时、最大返回量和审计由后端强制执行。

仓库中已有代码不代表相关能力已通过真实数据验收。当前以项目计划、字段验证和设计评审为先。
