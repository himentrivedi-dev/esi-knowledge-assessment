# ESI PR Review — Quality Model

**Status:** Normative quality requirements for the PR-review architecture. This is not a second system.

## 1. Optimize for engineering outcomes

The objective is to catch consequential defects engineers would act on while minimizing incorrect, duplicate, pre-existing, and low-value findings. Do not optimize for maximum finding volume.

## 2. Finder and verifier responsibilities

**Finders** investigate bounded risk areas and propose candidate findings. A candidate is not publishable merely because a finder produced it.

**Verifiers** independently challenge each candidate:
- Is the alleged behavior real in the current code?
- Is there a concrete execution path or reproducible failure scenario?
- Does the evidence support the impact and severity?
- Was the defect introduced or materially worsened by this change?
- Is it a duplicate, style preference, or low-value observation?
- Is relevant counter-evidence missing?

Verification outcomes: CONFIRMED, REJECTED, PRE_EXISTING, LOW_VALUE, DUPLICATE, INSUFFICIENT_EVIDENCE. Apply risk-aware verification; high-impact findings need stronger evidence. Do not use uncalibrated majority voting. Withhold unresolved claims or escalate them.

## 3. Change attribution

Every finding carries one attribution:
- INTRODUCED — created by the proposed change.
- WORSENED — existing behavior materially made worse.
- PRE_EXISTING — present in the base and not materially worsened.
- UNDETERMINED — evidence cannot establish attribution.

Only INTRODUCED and WORSENED findings are normally publishable in the default PR review. Do not misrepresent pre-existing issues as regressions caused by the PR.

## 4. Finding contract

Each candidate includes a stable ID and deduplication key; specific title and severity; repository-relative path and exact changed-line location where possible; diff and source evidence; concrete failure scenario; expected versus actual behavior; impact; attribution and rationale; confidence rationale; verifier outcome; first-seen and last-validated commit.

Do not publish vague advice, unsupported speculation, generic best-practice reminders, or style preferences as defects.

## 5. Severity and actionability

- CRITICAL: credible path to severe security, data-integrity, or service-wide failure.
- HIGH: substantial production breakage, security exposure, or major contract failure.
- MEDIUM: meaningful functional or reliability defect with bounded impact.
- LOW: limited defect with a concrete consequence; publish only when actionable.
- INFORMATIONAL: non-defect guidance; exclude from default defect findings unless requested.

Severity reflects consequence, not how confidently or eloquently a finding is written. Consider evidence strength, attribution, duplication, and likely engineering action.

## 6. Engineer dispositions

Capture FIXED, REJECTED_INCORRECT, WONT_FIX_VALID, DEFERRED, OPTIONAL_ACCEPTED, or NO_RESPONSE. A fix is not automatic proof of correctness; a deferral is not automatically a false positive. Preserve rationale and use adjudicated outcomes for evaluation. Do not treat unreviewed feedback as ground truth.

## 7. Evaluation

Build an evaluation set from approved historical PRs and known defects, especially defects associated with incidents or regressions. Keep all source data and evaluation records in approved private systems.

Measure:
1. Incident/known-defect catch rate with correct evidence and attribution.
2. Actionability: findings engineers fix or judge worth acting on.
3. Incorrect/unsupported finding rate.
4. Low-value and duplicate rate.
5. Review-fix rounds.
6. End-to-end/stage latency, queue wait, model/tool use, and cost per PR.

Do not optimize one metric in isolation. Flagging everything may improve apparent recall while making the reviewer unusable. Establish a baseline before setting targets; use a stable evaluation set and change one major policy at a time.

## 8. Incremental review after fixes

For a new commit: identify the new commit range; recompute affected dependency closure; rerun only impacted checks/investigations; preserve still-valid findings; update or close findings whose evidence changed; search for additional instances of the same defect pattern when justified; preserve review-round lineage and original PR objective.

Do not repeatedly report unchanged findings or restart the whole review without a reason.

## 9. Intent drift and bounded loops

Track the PR's stated objective and material constraints. Detect when fixes materially change that objective or add unrelated scope; surface drift for human review. Enforce maximum rounds, time, token/tool budgets, and retries. Stop when evidence is sufficient, budgets are exhausted, or human input is needed. Record the reason.

## 10. Release gate

Accept a quality-model change only when evaluation shows improved or preserved consequential-defect detection without materially worsening incorrect findings, low-value noise, review rounds, latency, or cost. Report trade-offs explicitly. Never publish findings without adequate evidence.
