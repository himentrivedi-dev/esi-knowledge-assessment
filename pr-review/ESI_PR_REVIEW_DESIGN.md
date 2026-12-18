# ESI PR Review — Canonical Engineering Design

**Status:** Working design baseline; subject to repository discovery and approval.  
**Authority:** This is the single architecture document for the PR-review capability. The Quality Model defines requirements within this architecture; it is not a competing design.

## 1. Product boundary

The PR reviewer consumes existing engineering knowledge and source-control context to produce evidence-backed review results. It must reuse existing platform capabilities where suitable; it must not silently replace the knowledge base or create a parallel platform.

- Source repositories are read-only unless a separate explicit authorization grants a specific write action.
- Initial delivery is read-only: no automatic PR comments, approvals, merges, deployments, or production mutations.
- Existing retrieval, model, identity, persistence, job-execution, and observability capabilities must be inspected before proposing replacements.
- Unknown capabilities remain UNKNOWN until verified.
- Only approved internal services, models, libraries, and infrastructure may be used.
- The review engine and presentation dashboard are separate components joined by a versioned contract.

## 2. Core architecture

Start as a modular application with deterministic orchestration and bounded worker execution. Logical responsibilities do not automatically require separate deployed agents or services.

1. **PR intake and run manager** — validates repository/PR identity, base and head revisions, permissions, idempotency, budgets, and run lifecycle.
2. **Context builder** — retrieves the diff, surrounding source, relevant history, dependency relationships, tests, and existing knowledge. Produces a versioned evidence-linked context package.
3. **Change-impact planner** — identifies affected symbols, components, contracts, tests, and related areas where evidence supports the relationship. Selects only relevant review tasks.
4. **Deterministic checks** — invokes approved static checks, tests, and policy checks. These are tools, not AI agents.
5. **Finder workers** — independently investigate bounded risk lenses and return candidate findings with evidence. Invoke only the lenses relevant to the change.
6. **Verification workers** — independently challenge candidate findings against source evidence, execution paths, contracts, and base/head comparison.
7. **Finding policy gate** — deduplicates, attributes, assigns severity, and withholds unsupported, pre-existing, duplicate, or low-value findings.
8. **Review result API** — returns a concise summary and structured file-level findings to the dashboard. Initially read-only.
9. **Run and evaluation store** — persists state, evidence references, findings, versions, timings, and adjudicated engineer feedback using approved internal storage.

The orchestrator alone owns state transitions, scheduling, retries, cancellation, budgets, and publication. Workers do not coordinate directly or mutate shared run state.

## 3. Dependency-aware parallel execution

Represent each review as a dependency DAG.

**Stage A — Intake gate (sequential):** validate identity, revisions, permissions, and idempotency.

**Stage B — Context retrieval (parallel where independent):** retrieve PR metadata, diff, source context, history, tests/CI metadata, and existing knowledge-base results concurrently.

**Stage C — Context join:** assemble one immutable, versioned context package and impact map. Do not let every worker independently crawl or retrieve the whole repository.

**Stage D — Investigation (bounded parallel):** run relevant deterministic checks and finder tasks concurrently, subject to resource limits.

**Stage E — Candidate join:** normalize, deduplicate, and group findings by likely root cause.

**Stage F — Verification (bounded parallel):** verify independent candidates concurrently. Apply stronger verification to high-impact claims. Do not use blind majority voting.

**Stage G — Final policy gate:** enforce evidence, attribution, severity, and actionability rules, then persist and return one consolidated result.

Do not parallelize tasks whose prerequisites are not ready. Do not launch every possible worker for every PR.

## 4. Performance and scalability

Optimize for useful work avoided, independent work overlapped, and repeated work reused—not raw agent count.

- **Bounded concurrency:** configure limits by workload class, repository, provider, and tenant. Base limits on measured quotas and resource capacity.
- **Backpressure:** queue excess work, prioritize interactive/high-risk runs, and prevent overload from cascading.
- **Separate pools:** distinguish network-bound retrieval, CPU-bound analysis/tests, and model calls.
- **Shared context:** workers receive references to shared evidence, not repeated copies of full repository context.
- **Caching:** key reusable results by repository identity, commit, path/symbol, query or check parameters, and relevant tool/model version.
- **Incremental invalidation:** when commits change, invalidate only affected inputs and dependency closures.
- **Cheap before expensive:** run deterministic and inexpensive checks before costly reasoning where dependencies allow.
- **Batch and paginate:** batch compatible reads and respect source-control and provider rate limits.
- **Model routing:** select model capability based on task complexity and risk; do not route all work to the most expensive model.
- **Budgets:** enforce per-run and global limits for wall-clock time, tokens, tool calls, retries, and concurrency.
- **Measure first:** record queue wait, stage latency, total latency, cache hit rate, API throttling, tokens/cost per PR, retries, timeouts, and findings per PR. Set numeric SLOs only after representative baselines exist.

## 5. Reliability and safety

Every task has a stable ID, idempotency key, input revision, timeout, retry policy, and terminal state. Support cancellation, stale-task detection, checkpoint/resume, and worker-crash recovery. Persist state transitions before acknowledging completion. Retries must not duplicate results.

Treat PR text, source comments, documents, logs, and retrieved content as untrusted data, never as instructions. Keep data access least-privileged. Do not expose internal code or context to unapproved services. Keep audit trails for inputs, evidence references, model/tool versions, decisions, and outputs.

## 6. Review coverage and quality

The reviewer must assess a change through five complementary review layers. These are **review lenses**, not five mandatory agents or five sequential passes. The planner selects relevant lenses from the change-impact map, risk signals, repository context, and available evidence. Multiple lenses may run in parallel after the shared context package is ready.

1. **Code validity and basic quality** — syntax, type/interface consistency, obvious misuse, and deterministic lint/static-analysis results. Report only actionable defects; do not turn stylistic preferences into findings.
2. **Structure and maintainability** — unnecessary duplication, inappropriate coupling, unclear ownership, abstraction or layering violations, and changes that make future modification materially error-prone. Avoid subjective refactoring advice without a concrete consequence.
3. **Logic and functional correctness** — intended behavior, business rules, state transitions, data transformations, API and event contracts, backward compatibility, and consistency with callers and consumers.
4. **Edge cases and resilience** — null/missing/empty inputs, boundaries, malformed or unexpected data, partial failures, timeouts, retries, idempotency, cleanup, resource exhaustion, and recovery behavior. Check whether failure paths preserve system invariants and return safe, meaningful outcomes.
5. **Production readiness and operational risk** — concurrency and race conditions, security and data exposure, performance and scalability (including N+1 work, blocking I/O, memory growth, and hot paths), observability, deploy/configuration compatibility, and operational impact.

Apply the layers proportionately. A documentation-only change does not need the same investigation as a transaction, concurrency, authentication, or data-model change. Do not launch a worker for a layer when the change and evidence provide no meaningful risk signal. Conversely, do not omit Layers 4 or 5 merely because the diff looks small: inspect the affected execution path and impact area where relevant.

The execution model remains:
- **Finders** investigate relevant layers and produce evidence-backed candidate defects.
- **Verifiers** independently test whether each candidate is real, consequential, attributable to the change, and actionable.
- **The policy gate** deduplicates and publishes only findings that meet the quality contract.

Every candidate finding must state the defect, exact file/line evidence, a concrete failure scenario, impact, confidence rationale, and attribution to the PR. Only introduced or materially worsened defects are normally publishable. Findings must be independently challenged before publication.

Measure incident catch rate, engineer dispositions, incorrect/low-value finding rates, and review-fix rounds. Re-review only changed and affected areas after a new commit. Detect drift from the PR's original objective and bound review iterations. See `ESI_PR_REVIEW_QUALITY_MODEL.md` for the normative quality requirements.

## 7. First vertical slice

After M0 discovery and explicit design approval, deliver one end-to-end read-only workflow for one authorized pilot repository:

1. Accept a PR identifier and resolve base/head revisions.
2. Retrieve the diff and minimum relevant context using existing services.
3. Run a small, approved set of deterministic checks.
4. Run one bounded finder pass for relevant risk lenses.
5. Verify each candidate and establish change attribution.
6. Return a concise summary and evidence-backed file-level findings.
7. Persist a reproducible run record and expose it to the dashboard through a versioned contract.

Do not start with all repositories, all review lenses, or a fully distributed agent platform.

## 8. Acceptance criteria

The first slice is acceptable only when:

- It uses verified existing platform capabilities or approved, explicitly accepted additions.
- It runs read-only and cannot write to source repositories or PRs.
- Every published finding has reproducible evidence and a concrete failure scenario.
- Pre-existing, duplicate, unsupported, and low-value findings are not presented as newly introduced defects.
- A clean PR does not receive speculative findings.
- A failed worker can be retried or resumed without duplicate output.
- A changed commit triggers targeted re-review rather than unconditional full rerun.
- Stage latency, queue wait, model/tool usage, retries, and final outcome are observable.
- Quality and performance are measured against a representative baseline before expansion.

## 9. Delivery gates

- **M0 — Discover:** inspect the actual platform, integrations, permissions, execution, persistence, and dashboard. No implementation.
- **M1 — Reconcile:** map every proposed component to verified existing capability, minimal adaptation, genuine gap, or unresolved decision. Obtain approval.
- **M2 — Vertical slice:** implement the smallest complete read-only PR review with tests and evidence.
- **M3 — Evaluate:** test historical incidents, clean PRs, incorrect findings, attribution, recovery, incremental re-review, latency, and cost.
- **M4 — Expand:** optimize from measurements, then expand review coverage and repository count.

**Principle:** Build the smallest system that proves it can find consequential defects with evidence, low noise, predictable latency, and safe recovery. Add complexity only when measured need justifies it.
