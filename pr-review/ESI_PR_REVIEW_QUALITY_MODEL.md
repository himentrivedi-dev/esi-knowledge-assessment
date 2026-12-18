# ESI PR Review — Quality Model

**Status:** Normative quality requirements for the PR-review architecture. This is not a second system.

## 1. Optimize for engineering outcomes

The objective is to catch consequential defects engineers would act on while minimizing incorrect, duplicate, pre-existing, and low-value findings. Do not optimize for maximum finding volume.

## 2. Five required review layers

The reviewer uses five complementary lenses. These define **what must be considered**; Finder and Verifier define **how candidate defects are discovered and challenged**. They do not imply five separately deployed agents or a fixed sequential pipeline.

1. **Code validity and basic quality:** syntax, types/interfaces, obvious misuse, and deterministic static checks. Keep style-only preferences out of defect findings.
2. **Structure and maintainability:** meaningful duplication, coupling, layering/ownership violations, and maintainability risks with a concrete engineering consequence.
3. **Logic and functional correctness:** intended behavior, business rules, state transitions, data transformations, API/event contracts, compatibility, and caller/consumer expectations.
4. **Edge cases and resilience:** null/missing/empty and boundary inputs, malformed data, partial failures, timeouts, retries, idempotency, cleanup, resource exhaustion, and recovery/invariant preservation.
5. **Production readiness and operational risk:** concurrency/races, security and data exposure, performance/scalability (N+1 work, blocking I/O, memory growth, hot paths), observability, deploy/configuration compatibility, and operational impact.

### Coverage selection

The planner must consider all five layers for every change, then select investigation depth based on changed behavior, impact map, risk signals, and evidence. It must not blindly launch all workers for every PR. A small diff can still require deep Layer 4 or 5 investigation when it changes a shared execution path, security boundary, stateful operation, concurrency behavior, or production hot path. A low-risk documentation-only change may need only lightweight validation.

Record which layers were considered, which were investigated, and why any layer received no deeper investigation. Missing context is not proof of safety; when a material risk cannot be assessed, report the limitation rather than inventing assurance.

## 3. Finder and verifier responsibilities

**Finders** investigate bounded risk areas and propose candidate findings. A candidate is not publishable merely because a finder produced it.

**Verifiers** independently challenge each candidate:
- Is the alleged behavior real in the current code?
- Is there a concrete execution path or reproducible failure scenario?
- Does the evidence support the impact and severity?
- Was the defect introduced or materially worsened by this change?
- Is it a duplicate, style preference, or low-value observation?
- Is relevant counter-evidence missing?

Verification outcomes: CONFIRMED, REJECTED, PRE_EXISTING, LOW_VALUE, DUPLICATE, INSUFFICIENT_EVIDENCE. Apply risk-aware verification; high-impact findings need stronger evidence. Do not use uncalibrated majority voting. Withhold unresolved claims or escalate them.

## 4. Change attribution

Every finding carries one attribution:
- INTRODUCED — created by the proposed change.
- WORSENED — existing behavior materially made worse.
- PRE_EXISTING — present in the base and not materially worsened.
- UNDETERMINED — evidence cannot establish attribution.

Only INTRODUCED and WORSENED findings are normally publishable in the default PR review. Do not misrepresent pre-existing issues as regressions caused by the PR.

## 5. Finding contract

Each candidate includes a stable ID and deduplication key; specific title and severity; repository-relative path and exact changed-line location where possible; diff and source evidence; concrete failure scenario; expected versus actual behavior; impact; attribution and rationale; confidence rationale; verifier outcome; first-seen and last-validated commit.

Do not publish vague advice, unsupported speculation, generic best-practice reminders, or style preferences as defects.

## 6. Code review comment policy

### When a comment is allowed

Publish a comment only when the change introduces or materially worsens a concrete, actionable defect, such as:
- Incorrect functional behavior or a broken existing feature/contract.
- An unhandled edge case or unsafe failure path.
- Data loss, inconsistency, or service failure.
- A security vulnerability or unintended data exposure.
- A material performance, scalability, concurrency, or resource-management risk.
- A maintainability issue that creates a specific, meaningful engineering risk.

Do not comment solely because of personal style preference, naming preference, hypothetical failure without a credible execution path, optional refactoring, or generic best-practice advice. Style and formatting issues belong in deterministic lint/format checks unless they cause a concrete defect.

### Required comment content

Every published comment must communicate:
1. **Problem:** the specific behavior or defect.
2. **Evidence:** the relevant changed code and supporting execution path, contract, or test evidence.
3. **Scenario:** the conditions under which the problem occurs.
4. **Impact:** what breaks, becomes exposed, or degrades.
5. **Recommendation:** the smallest reasonable corrective direction, when it can be stated confidently.

Keep comments concise and technically precise. Lead with the problem, explain the consequence, and then give the recommendation. Avoid generic openings, vague warnings, unnecessary repetition, and claims that tests or execution were performed unless they actually were.

### Placement and deduplication

- Anchor the comment to the smallest relevant changed-line range.
- Do not attach a finding to unrelated unchanged code; explain cross-file relationships when necessary.
- Emit one comment per distinct root cause. Group related symptoms when they share the same underlying defect.
- Do not repeat an existing finding on subsequent review rounds unless its status or evidence materially changes.
- Keep the finding title specific and the body focused on the defect, not a broad code walkthrough.

### Publication gate

Before publication, the verifier and policy gate must establish:
- The defect exists in the proposed code and has a credible execution or impact path.
- It is introduced or materially worsened by this PR.
- Evidence supports the stated scenario, impact, and severity.
- It is not a duplicate, subjective preference, or low-value suggestion.
- A developer can understand what to fix and why.

If evidence is insufficient, do not publish the claim as a confirmed defect. Record the uncertainty or context limitation internally where useful. Prefer a small number of verified, high-value comments over a large volume of speculative comments. A clean PR should receive no manufactured findings.

### Examples

**Actionable:** "If the first payment request succeeds but its response times out, this retry can submit the payment again. Reuse an idempotency key across attempts to prevent duplicate transactions."

**Not actionable:** "Consider improving the retry implementation and following best practices." This does not identify a defect, scenario, or impact.

**Actionable:** "This query runs once per hotel inside the loop. With 500 hotels, the request can issue 500 additional database queries and materially increase latency. Fetch the required records in a batch."

**Not actionable:** "This could be optimized." It does not establish a measurable or credible problem.

## 7. Severity and actionability

- CRITICAL: credible path to severe security, data-integrity, or service-wide failure.
- HIGH: substantial production breakage, security exposure, or major contract failure.
- MEDIUM: meaningful functional or reliability defect with bounded impact.
- LOW: limited defect with a concrete consequence; publish only when actionable.
- INFORMATIONAL: non-defect guidance; exclude from default defect findings unless requested.

Severity reflects consequence, not how confidently or eloquently a finding is written. Consider evidence strength, attribution, duplication, and likely engineering action.

## 8. Engineer dispositions

Capture FIXED, REJECTED_INCORRECT, WONT_FIX_VALID, DEFERRED, OPTIONAL_ACCEPTED, or NO_RESPONSE. A fix is not automatic proof of correctness; a deferral is not automatically a false positive. Preserve rationale and use adjudicated outcomes for evaluation. Do not treat unreviewed feedback as ground truth.

## 9. Evaluation

Build an evaluation set from approved historical PRs and known defects, especially defects associated with incidents or regressions. Keep all source data and evaluation records in approved private systems.

Measure:
1. Incident/known-defect catch rate with correct evidence and attribution.
2. Actionability: findings engineers fix or judge worth acting on.
3. Incorrect/unsupported finding rate.
4. Low-value and duplicate rate.
5. Review-fix rounds.
6. End-to-end/stage latency, queue wait, model/tool use, and cost per PR.

Do not optimize one metric in isolation. Flagging everything may improve apparent recall while making the reviewer unusable. Establish a baseline before setting targets; use a stable evaluation set and change one major policy at a time.

## 10. Incremental review after fixes

For a new commit: identify the new commit range; recompute affected dependency closure; rerun only impacted checks/investigations; preserve still-valid findings; update or close findings whose evidence changed; search for additional instances of the same defect pattern when justified; preserve review-round lineage and original PR objective.

Do not repeatedly report unchanged findings or restart the whole review without a reason.

## 11. Intent drift and bounded loops

Track the PR's stated objective and material constraints. Detect when fixes materially change that objective or add unrelated scope; surface drift for human review. Enforce maximum rounds, time, token/tool budgets, and retries. Stop when evidence is sufficient, budgets are exhausted, or human input is needed. Record the reason.

## 12. Release gate

Accept a quality-model change only when evaluation shows improved or preserved consequential-defect detection without materially worsening incorrect findings, low-value noise, review rounds, latency, or cost. Report trade-offs explicitly. Never publish findings without adequate evidence.
