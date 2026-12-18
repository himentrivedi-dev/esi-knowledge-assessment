# Copilot Mission — M1 Design Reconciliation

## Preconditions

Do not start until M0 is complete, its assessment has been reviewed, and the user explicitly approves M1.

Read:
- `ESI_PR_REVIEW_DESIGN.md`
- `ESI_PR_REVIEW_QUALITY_MODEL.md`
- The privately stored M0 assessment.

## Objective

Produce one implementation-ready design delta grounded in verified repository evidence. Do not create a competing architecture or duplicate existing platform capabilities.

For every logical component and requirement, classify it as:
1. Existing capability to reuse unchanged.
2. Existing capability requiring a narrow adapter or extension.
3. Genuinely missing capability.
4. Unknown or blocked pending a decision/access.

## Required reconciliation

Address PR intake, run lifecycle, idempotency, budgets and permissions; existing knowledge retrieval and evidence provenance; change-impact planning and dependency-aware DAG scheduling; bounded parallel workers, backpressure and workload pools; shared immutable context, caching, invalidation and incremental re-review; deterministic checks and focused finder tasks; independent verification, attribution, severity, deduplication and actionability; engineer dispositions and historical incident evaluation; checkpointing, retries, cancellation, recovery and auditability; dashboard contract; stage latency, model/tool usage, cost and quality telemetry.

For each decision cite actual code paths, symbols, configuration, interfaces, and tests. Distinguish facts from proposals. Identify the smallest vertical slice and its dependencies.

## Required output

Produce a concise design delta containing:
- Current capability and evidence.
- Proposed minimal change.
- Alternatives rejected and why.
- Security and operational implications.
- Test plan and acceptance criteria.
- Performance baseline and instrumentation plan.
- Unresolved decisions requiring user approval.

Do not create implementation code, modify company repositories, add dependencies, create infrastructure, post PR comments, approve/merge PRs, or expose private evidence publicly.

Stop after presenting the design delta and wait for explicit implementation approval.
