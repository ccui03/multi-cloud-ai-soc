# Alibaba WAF-only Project Plan

- Version: 1.0
- Date: 2026-12-01
- Status: Working planning baseline; implementation subject to milestone acceptance
- Scope: Alibaba Cloud WAF 3.0 and Alibaba Cloud SLS only

## Product definition
Build an AI-assisted threat analysis platform dedicated to Alibaba Cloud WAF 3.0. It reads WAF logs from Alibaba Cloud SLS, detects suspicious request and behavior patterns, correlates evidence across WAF protection areas, and uses an LLM to investigate selected candidates and produce traceable alerts. This is not a multi-cloud or multi-vendor SOC.

## In-scope protection areas
1. **Core Web Protection** — rule hits and request evidence for SQL injection, XSS, command injection, path traversal and sensitive-file probing.
2. **Bot Management** — bot scenarios, scene actions/rules, client identifiers, traffic fingerprints and SDK-derived signals when enabled and present.
3. **API Security** — API discovery, inventory/risk and abnormal API access evidence where corresponding telemetry is exposed.

The [official WAF 3.0 log field reference](https://help.aliyun.com/en/waf/web-application-firewall-3-0/fields-in-logs) is authoritative for fields it documents. It does not establish the complete API Security telemetry contract. M1 must identify API Security log types, fields, delivery path and query behavior from Alibaba product documentation and actual SLS data. Do not invent API Security fields or assume every finding appears in the common request log.

## Data source and collection
- Source: Alibaba Cloud WAF 3.0 logs delivered to Alibaba Cloud SLS.
- Current design assumption: relevant WAF logs are queried from the existing SLS environment and intended to reside in one Logstore. Confirm Project, Logstore, region, index and delivery configuration in M1.
- Access: read-only SLS API. Prefer source-side time/field filters; use bounded windows, pagination, overlap and idempotent deduplication.
- Schedule target: one scan every five minutes. This is a target to validate, not a production guarantee. Determine overlap and safe delay from ingestion latency, query completion, rate limits and cost.
- Raw logs remain authoritative in SLS. PostgreSQL stores task state, normalized records/signals, groups, evidence references and investigation results only as needed.

## Processing and AI boundary
```text
SLS Raw Records -> Parse / Data Quality -> Alibaba WAF Field Mapping
 -> Normalized Events -> Deterministic Detection Signals -> Alert Groups
 -> Incident Candidates -> Versioned Evidence Packs -> LangGraph Investigation
 -> Verdict / Alert / Recommendation / Human Review
```
Deterministic processing performs parsing, deduplication, rule checks, sliding-window statistics, behavior grouping, candidate ranking and sample selection. The LLM does not scan the full raw log stream. Evidence Pack is the primary factual input and contains scope/completeness metadata, population statistics, module/rule/action distributions, behavior timeline, representative sanitized events, supporting/counter evidence, unknowns, sample methodology and resolvable SLS references. Bounded read-only retrieval is allowed only to test a specific hypothesis.

## Cross-module correlation
Correlate Core Web Protection, Bot Management and API Security evidence only when supported by validated request/session identifiers, protected host/API identity, normalized path/operation, event sequence, module/rule/action semantics, client fingerprints and behavior features. IP, User-Agent or time proximity alone is weak evidence and must not automatically merge events. Record relation strength, rationale, evidence IDs, version and uncertainty.

## Action and outcome semantics
Keep attack attempt, module/rule match, module action, final WAF action/plugin, test/monitor mode, client HTTP response, upstream status, backend reachability and compromise evidence separate. Missing final_action is not proof of allow. Challenge can return HTTP 200. Final action records the highest-priority action, not every module match. Unknown stays unknown.

## Field governance
For every field record exact name/type, official description/source, required/optional status, module, observed SLS coverage, valid values, sensitivity/redaction, LLM visibility, normalization/version and semantic state. Optional fields must be enabled where appropriate; enabling affects future logs and does not backfill history. Avoid enabling large/high-sensitivity payload fields by default.

## Initial threat scenarios
SQL injection; XSS; command injection; path traversal; sensitive-file probing; scanner/abnormal access; Bot automation classification; API inventory/risk anomalies and abnormal API access (subject to validated telemetry); business false positives and authorized testing. Prioritize only where fields and labeled samples exist.

## Milestones
| Milestone | Outcome |
|---|---|
| M0 | Confirm WAF-only scope, objects, security boundary and acceptance plan |
| M1 | Validate Alibaba WAF/SLS access, log types, fields, API Security telemetry, latency, pagination and cost |
| M2 | Freeze Alibaba field inventory, parsing/normalization, provenance, deduplication and checkpoints |
| M3 | Deterministic detections, behavior aggregation and cross-module correlation |
| M4 | Versioned Evidence Pack, sampling, redaction and on-demand retrieval |
| M5 | Fixed LangGraph investigation, read-only enrichment and structured verdict |
| M6 | Scheduled/manual Analysis Tasks and minimum log-to-analysis UI |
| M7 | Evaluate recall, precision, false positives, grounding, evidence quality, cost and latency |

## Explicitly out of scope
Multiple cloud vendors/WAF products; Tencent Cloud CLS; provider-neutral multi-vendor frameworks; full SIEM/SOAR replacement; automated blocking or WAF policy writes; full raw-log replication; premature Kafka/Redis/OpenSearch/ClickHouse/graph DB/Kubernetes; production multi-tenant SaaS/HA.

## Planning rules
No implementation work until plan, input data and acceptance criteria are reviewed. Real SLS samples take precedence over assumptions. Preserve unknowns. Enforce query and LLM budgets server-side; scheduled analysis remains disabled until budgets are configured. LLM conclusions cite Evidence Pack IDs and distinguish facts, inferences and unknowns. AI remains read-only.
