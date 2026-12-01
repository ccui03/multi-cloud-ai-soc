# Alibaba WAF Threat Analysis — Use Cases

- Version: 2.0
- Scope: Alibaba Cloud WAF 3.0 / Alibaba Cloud SLS only

## UC-01 — 查询与查看 WAF 日志

**目标**：安全分析人员在一个界面查询 Alibaba WAF 日志并查看来源证据。

**流程**：选择 SLS Logstore 和时间范围 → 设置 Host、来源 IP、URI、模块、规则或动作过滤 → 后端检查权限/预算 → 查询 SLS 并分页 → 展示字段和详情 → 可发起 AI 分析。

**验收**：支持服务端过滤和分页；显示查询耗时、错误和截断；敏感字段脱敏；结果可定位回 SLS 来源记录。

## UC-02 — Core Web Protection 攻击识别

**目标**：识别 SQL Injection、XSS、命令注入、路径遍历和敏感文件探测。

**输入**：WAF 模块规则命中、waf_action/rule/type/test、final_action/plugin/rule、请求路径/方法/Host 和时间线（字段实际可用性需验证）。

**验收**：区分攻击尝试、规则命中、模块动作、最终动作和测试模式；不能只凭规则名定性；输出支持证据和反证。

## UC-03 — Bot Management 行为分析

**目标**：识别自动化客户端、异常 Bot 场景和可能的恶意自动化行为。

**输入**：scene_action、scene_id、scene_rule_id/type/test、client_id、JA3/JA4/HTTP2 指纹和可用 SDK 信号，以及频率、路径多样性和目标分布。

**验收**：Bot/automation 标签不直接等同恶意；结合行为、目标、业务上下文和动作证据；说明字段缺失和指纹局限。

## UC-04 — API Security 异常调查

**目标**：在 API Security 遥测经 M1 确认后，识别 API 发现、API 风险和异常 API 访问。

**前置条件**：确认 API Security 日志/事件类型、字段、投递路径、关联 ID 和 SLS 查询方式。

**验收**：未确认的数据结构不得臆造；字段和检测能力标记 pending_validation；只有存在对应证据时才生成 API Security 分析结论。

## UC-05 — 跨模块攻击活动关联

**目标**：判断 Core Web、Bot 和 API Security 中的信号是否属于同一活动。

**关联依据**：经验证的 request/session ID、目标 Host/API、路径/operation、时间序列、模块/规则/动作和行为特征。IP、UA 或时间邻近单独是弱证据。

**验收**：每条关系保存 rationale、strength、evidence IDs 和版本；支持人工拆分/合并纠正；不因共享出口/NAT/CDN 而过度合并。

## UC-06 — Scanner / Abnormal Access

**目标**：识别扫描器、路径枚举、高频探测和异常目标分布。

**验收**：结合滑动窗口请求率、URI 模板数量、状态/动作分布、目标多样性和历史基线；不能仅凭单 IP 判恶意。

## UC-07 — Business False Positive

**目标**：发现可能被 WAF 误拦截的正常业务行为。

**验收**：必须寻找正向业务证据和反证；不能因为缺少攻击证据就判正常；证据不足输出 inconclusive。

## UC-08 — Evidence Pack 驱动的 AI 调查

**目标**：让 LLM 对候选行为进行有边界、可复现的调查。

**输入**：群组统计、时间线、代表性脱敏事件、模块/规则/动作分布、支持证据、反证、未知项、查询完整性、样本/总体口径和 SLS 来源引用。

**验收**：不把全部原始日志发送给 LLM；每个关键判断引用 evidence ID；按需只读回查有限记录；输出 facts/inferences/unknowns 和五级 Verdict。

## UC-09 — 定时扫描与任务恢复

**目标**：按目标每 5 分钟扫描新增日志，异常时可恢复且不重复推进 Checkpoint。

**验收**：5 分钟频率须经 M1 延迟、查询耗时、限流和费用验证；手动/定时共用 Analysis Task；查询不完整不推进成功水位；无候选跳过 LLM；预算未配置前关闭定时 AI 分析。
