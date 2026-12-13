# ESI Knowledge Assessment

An investigation workspace for assessing and improving an existing Engineering Knowledge Base (RAG) so it can provide comprehensive, accurate, evidence-backed context for future pull-request reviews across approximately 15 repositories.

**This repository is an investigation workspace, not a new RAG platform or PR reviewer.** Do not implement a replacement platform here. Follow [WAYFINDER.md](WAYFINDER.md) as the execution contract.

## Start here

1. Read [WAYFINDER.md](WAYFINDER.md) completely.
2. Read the coordinator and relevant specialist instructions under `instructions/`.
3. Inspect `config/` and `schemas/`.
4. Run Stage 1 discovery in the current Copilot workspace.
5. Persist findings, evidence and checkpoints here as the mission progresses.

## Mission boundaries

- Reuse and assess the existing internal RAG APIs and indexed data; do not assume rebuilding RAG is needed.
- Inspect available repository ZIPs independently. Preserve repository boundaries and original archives.
- Investigate all seven workstreams and all accessible repositories; do not stop at a sample.
- Use bounded parallel workers where supported. Never claim parallel execution if work ran sequentially.
- Record verified facts, assumptions, hypotheses, unknowns and blockers separately.
- Do not modify company repositories, original ZIPs, extracted source, production indexes or configurations.
- Do not deploy, create PRs in company repositories, or copy third-party code.
- Do not place confidential source, internal API details, RAG responses, private PR evidence, credentials or customer data in this Git repository unless its access and data-handling policy explicitly permits it. Keep sensitive evidence in an approved local/private location and reference it using safe identifiers.

## Repository layout

- `config/`: investigation scope, source access and evaluation criteria.
- `instructions/`: coordinator and specialist worker contracts.
- `schemas/`: machine-readable repository, finding, evidence and evaluation contracts.
- `inventory/`: archive/repository and source inventories.
- `findings/`: structured and narrative workstream findings.
- `evaluations/`: senior-engineer questions, results and reports.
- `evidence/`: evidence index and safe evidence references; sensitive evidence stays in approved private storage.
- `reports/`: required mission reports and final roadmap.
- `status/`: progress, worker checkpoints and decisions.

## Completion standard

Generated files alone do not constitute completion. Completion requires evidence that all accessible repositories and source categories were inspected, major relationships were verified, KB strengths and weaknesses were assessed, unknowns were documented, and an evidence-backed prioritized roadmap was produced.

See [WORKER_STATUS.md](status/WORKER_STATUS.md) and [FINDINGS_INDEX.md](FINDINGS_INDEX.md) for the live record.
