# ESI PR Review — Start Here

This folder is the single starting point for the PR-review capability. It contains a consolidated design, review-quality requirements, and gated Copilot missions.

## Document authority

1. **ESI_PR_REVIEW_DESIGN.md** — the architecture and execution model. This is the canonical design baseline.
2. **ESI_PR_REVIEW_QUALITY_MODEL.md** — quality requirements that the architecture must satisfy. It is not a second architecture or product.
3. **COPILOT_M0_START_HERE.md** — investigation-only discovery mission. Run this first.
4. **COPILOT_M1_DESIGN_RECONCILIATION.md** — reconcile the design with verified findings after M0. Do not run before M0 is reviewed.

## How to start

1. Open the authorized private engineering workspace containing the existing ESI implementation.
2. Make these planning documents available to Copilot.
3. Run the M0 mission in Agent mode. M0 is read-only investigation; it must not implement anything.
4. Store M0 findings in a private, gitignored location outside this public repository.
5. Review the evidence and GO/HOLD recommendation.
6. Only after explicit approval, run M1 to finalize the implementation design.
7. Implement one read-only PR-review vertical slice before expanding scope.

## Public repository safety

This repository is public. It must contain only generic, sanitized planning material. Never commit internal source, company architecture evidence, internal service names or URLs, credentials, PR content, incident records, logs, or M0/M1 reports. Use approved internal systems and dependencies in the private engineering environment.

The design is a proposal, not proof that any capability exists. Actual implementation decisions must be based on M0 evidence.
