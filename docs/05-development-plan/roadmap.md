# Alibaba WAF AI Threat Analysis — Roadmap

- Version: 3.0
- Date: 2026-12-01
- Scope: Alibaba Cloud WAF 3.0 and Alibaba Cloud SLS only
- Status: Planning baseline; each stage requires evidence-based exit review

## Overall sequence

| Stage | Name | Main outcome |
|---|---|---|
| M0 | Scope and design baseline | Confirm Alibaba WAF-only scope, use cases, domain objects, AI boundary and acceptance approach |
| M1 | Alibaba WAF/SLS validation | Verify access, actual log types, field coverage, API Security telemetry, latency, pagination and cost |
| M2 | Ingestion and data contract | Validate official SLS SDK Consumer Group + historical query; implement live-first 7-day backfill, OpenSearch bulk writes, checkpoints, idempotency, raw mappings and retention |
| M3 | Detection and behavior correlation | Deterministic detection, Alert Groups, Incident Candidates and cross-module correlation |
| M4 | Evidence Pack | Versioned, sampled, redacted and traceable LLM evidence input |
| M5 | AI investigation | Fixed LangGraph investigation, read-only enrichment and structured verdict |
| M6 | Analysis workflow and minimum UI | Manual/scheduled Analysis Tasks and log-to-analysis workflow |
| M7 | PoC evaluation | Accuracy, evidence grounding, security, cost, latency and reliability report |

## M0 — Scope and design

- Confirm WAF product is Alibaba Cloud WAF 3.0 only and log source is Alibaba Cloud SLS only.
- Confirm Core Web Protection, Bot Management and API Security as in-scope protection areas.
- Define field inventory, normalized event, Detection Signal, Alert Group, Incident Candidate, Evidence Pack and Analysis Task.
- Define read-only security boundary, data handling, budgets and evaluation method.
- Exit: project scope and acceptance criteria reviewed; unknowns and validation dependencies recorded.

## M1 — Alibaba WAF/SLS validation

- Validate SLS Project, Logstore, Region, index, query permissions, API behavior and current 403 issue.
- Obtain sanitized representative WAF request/security log samples.
- Compare actual fields with official Required and Optional field lists.
- Record WAF log settings and optional field enablement; remember changes do not backfill old records.
- Validate Core Web Protection and Bot Management fields; separately verify API Security event types/fields/delivery.
- Measure ingestion delay, event-time quality, duplicates, pagination, query latency, rate limits and cost.
- Test whether a five-minute scan cadence is viable.
- Exit: documented field inventory and sample set; confirmed read-only SLS query path; unresolved gaps explicitly listed.

## M2 — Data contract and normalization

- Build versioned Alibaba WAF field inventory and semantic registry.
- Define normalized event while preserving raw fields and SLS source references.
- Distinguish module detection, module action, final action, test mode, HTTP status and upstream evidence.
- Define fingerprint, idempotency, late-log overlap and checkpoint rules.
- Validate live-first startup: start Consumer Group and record T0 before running the independent 7-day historical backfill.
- Keep live shard checkpoints separate from backfill pagination/progress; only advance either after successful OpenSearch writes.
- Use the official Alibaba Python SLS SDK and official OpenSearch Python client; run one Python worker in Kubernetes.
- Store raw WAF logs in self-managed OpenSearch for 7 days with controlled mappings and automated expiry.
- Exit: ingestion recovers after worker/OpenSearch restart, overlap is idempotent, no checkpoint advances on failed writes, and the raw-log retention policy is verified.

## M3 — Detection and behavior correlation

- Data quality, deduplication and audited whitelist.
- Deterministic P0 detections: SQLi, XSS, command/path probing, sensitive-file probes, scanner/abnormal access and business false-positive candidates.
- Add Bot and API-specific detections only where M1 confirms required telemetry.
- Sliding-window counts/rates, unique targets, URI templates, module/rule/action distribution and baseline deviations.
- Alert Group and Incident Candidate grouping with explicit relation reasons and strength.
- Exit: candidate generation is explainable; false merges/missed merges and prefilter recall are measurable.

## M4 — Evidence Pack

- Define versioned Evidence Pack schema.
- Include population statistics, timeline, representative samples, counter-evidence, unknowns, provenance, query completeness and truncation.
- Stratify samples by risk, module/rule, timeline, action/counter-evidence and random selection.
- Apply redaction and LLM field visibility policy.
- Exit: every key evidence item resolves to source; sample and population are distinct.

## M5 — AI investigation

- Fixed LangGraph workflow: validation, hypothesis, evidence analysis, counter-evidence, conditional context retrieval, classification, report and audit.
- Backend-enforced read-only tools and query/token budgets.
- Five-level verdict, severity, confidence, facts, inferences, unknowns and evidence IDs.
- Exit: grounding, classification quality, inconclusive handling, prompt-injection resistance and cost are evaluated.

## M6 — Analysis workflow and minimum UI

- Manual and scheduled triggers create the same Analysis Task type and use the same worker pipeline.
- Scheduler only creates tasks; it does not query SLS or call the LLM directly.
- Per-shard SLS Consumer Group checkpoint and separate backfill progress, overlap, idempotency, retry and recovery.
- Minimum UI: SLS log query/detail, launch analysis, task status, verdict and evidence navigation.
- Exit: end-to-end workflow works within enforced budgets; scheduled mode remains disabled until budgets are configured.

## M7 — PoC evaluation

- Labeled behavior-group dataset across benign, malicious, authorized testing, WAF actions, Bot and API telemetry.
- Compare deterministic baseline, rules+aggregation+Evidence Pack, and full LangGraph.
- Report Precision/Recall/F1, false positives, inconclusive rate, grounding, aggregation errors, evidence coverage, latency and cost.
- Exit: reproducible report and documented limitations; no unsupported performance claims.

## Planning guardrails

Do not add vendors or unrelated security products. Do not add infrastructure without measured need. Do not claim API Security coverage before telemetry validation. Do not treat five-minute scheduling as proven until M1 measurement. Do not start implementation ahead of reviewed plans and acceptance criteria.
