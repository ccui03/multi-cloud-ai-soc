# 项目执行计划（Project Execution Plan）

- 版本：2.0
- 日期：2026-12-01
- 范围：Alibaba Cloud WAF 3.0 + Alibaba Cloud SLS
- 状态：规划优先；本文件不代表开发任务已经启动

## 1. 执行原则

按 M0–M7 顺序推进。每阶段先确认输入、依赖、范围和验收标准；未通过 Exit Criteria 不进入下一阶段。当前优先完成 M0 规划和 M1 真实 SLS 数据验证。代码存在不代表真实云端能力已经验收。

## 2. Milestones

| Milestone | 目标 | Exit Criteria |
|---|---|---|
| M0 | WAF-only 范围、对象、安全边界、场景和验收基线 | 规划评审完成，未知项和依赖明确 |
| M1 | Alibaba WAF/SLS 数据验证 | 只读查询通过；字段、日志类型、API Security 遥测、延迟、分页、成本有记录 |
| M2 | 字段契约与标准化 | 官方/实测字段语义清单、Normalizer、来源引用、去重和 Checkpoint 可验证 |
| M3 | 检测与行为聚合 | P0 场景可生成可解释 Signal/Group/Candidate，聚合误差可评估 |
| M4 | Evidence Pack | 统计、时间线、样本、反证、未知、来源和截断可追溯 |
| M5 | LangGraph 研判 | 只读工具、结构化 Verdict、证据 Grounding 和成本评估通过 |
| M6 | Analysis Task 与最小 UI | 手动/定时共用流程；用户可查询日志、分析并定位证据 |
| M7 | PoC 验收 | 准确率、安全、成本、时延、可靠性形成可复现报告 |

## 3. M1 必须完成的工作

1. 核实 Alibaba WAF 实例、SLS Project/Logstore/Region、索引和投递配置。
2. 排查 SLS GetLogs 403，验证 RAM 只读权限和请求参数。
3. 采集并脱敏代表性 WAF 请求/安全日志。
4. 依据官方 WAF 3.0 log fields 文档区分 Required 与 Optional fields。
5. 记录 Optional Field Settings / Delivery Settings，注意新启用字段不回填历史日志。
6. 分别验证 Core Web Protection、Bot Management、API Security 的日志类型和字段覆盖。
7. 测量 event time 与 ingest delay、迟到/重复、分页、查询耗时、限流和费用。
8. 验证每 5 分钟扫描的可行性，确定 overlap 与安全延迟。
9. 形成 Field Inventory、脱敏样本集、查询测试记录和未决问题。

## 4. M2–M7 执行重点

- M2：字段语义需标记 documented / observed / inferred / unknown；未知值不得映射为 allow/block。
- M3：先确定性规则和统计，再聚合 Alert Group / Incident Candidate；IP 不能作为唯一关联键。
- M4：LLM 主要输入 Evidence Pack，不发送全量原始日志；样本与总体分离。
- M5：固定 LangGraph 主流程；条件补充查询必须只读、限时、限量和审计。
- M6：Scheduler 只创建任务；Worker 执行查询和分析；预算未配置前定时分析关闭。
- M7：用人工标注的行为组评估规则基线、Evidence Pack 和完整 Agent 的增益。

## 5. 当前执行顺序

1. 完成并评审 Alibaba WAF-only 项目计划、M0 Baseline 和字段清单。
2. 完成 M1 SLS 访问、字段和日志类型验证。
3. 基于真实样本修订字段映射、检测场景和 Evidence Pack。
4. M1 通过后再冻结 M2 数据契约。
5. 后续阶段严格按依赖推进，不因已有代码跳过数据验证。

## 6. 安全与成本门禁

SLS 仅只读；凭据不进入模型；查询范围、结果数、超时、字段权限和预算由后端强制执行。原始日志文本是不可信输入。AI 不自动封禁或修改 WAF。所有任务记录查询范围、完整性、截断、版本、成本和审计信息。
