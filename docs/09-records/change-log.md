# Change Log

## 2026-11-26 — Project planning baseline
- 建立项目章程、需求、架构、技术选型和路线图初稿。
- 明确规划优先于无计划依据的代码开发。

## 2026-11-26 — Initial Alibaba SLS ingestion foundation
- 建立 Alibaba SLS 只读查询、分页、配置和基础采集模块。
- 增加 Schema Profiler、字段映射基础和测试。
- 真实 SLS 查询曾返回 HTTP 403，需在 M1 继续验证权限和请求配置。

## 2026-12-01 — Alibaba WAF-only planning baseline
- 项目范围收敛为 Alibaba Cloud WAF 3.0 + Alibaba Cloud SLS。
- 删除多云、多厂商和其他 WAF 规划。
- 将 Core Web Protection、Bot Management、API Security 定义为范围内三个保护领域。
- 以 Alibaba 官方 WAF 3.0 日志字段文档作为字段语义依据，并要求真实 SLS 样本验证覆盖。
- 明确 API Security 专属日志/字段仍需单独验证。
- 将每 5 分钟定义为目标扫描频率，须按日志延迟、SLS 查询成本和限流验证。
- 本次仅修改规划文档，不代表相关代码、API Security 遥测或检测能力已实现。
