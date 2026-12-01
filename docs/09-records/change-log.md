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


## 2026-12-01 — SLS live-first ingestion and OpenSearch PoC design
- 确认使用 Alibaba 官方 Python SLS SDK 与 OpenSearch 官方 Python client。
- 确认一个 Python ingestion worker，部署在 Kubernetes，replicas=1。
- 确认先启动 SLS Consumer Group 实时消费，再并行执行最近 7 天历史回填。
- 明确 live shard checkpoint 与 backfill 进度分离；OpenSearch 写入成功后才推进对应进度。
- 明确采用 at-least-once + 稳定文档 ID 幂等写入，不宣称 exactly-once。
- 确认自托管 OpenSearch 保存 raw WAF logs 7 天；PoC 不引入 Kafka。
- 本次仅更新设计文档，不代表 SDK/API 行为、Consumer Group 初始游标和实际容量已完成云端验证。
