# ESI Knowledge Assessment

A public, reusable investigation playbook for assessing and improving an existing Engineering System Intelligence knowledge base to support evidence-backed PR reviews across approximately 15 repositories.

**This repository is the investigation playbook and sanitized artifact workspace, not a new RAG platform.** The existing internal RAG/vector KB and APIs must be assessed and reused where appropriate.

## Start here
1. Download/clone this repository into the same local workspace that contains the repository ZIP archives.
2. Open the workspace in VS Code with GitHub Copilot Chat in Agent mode.
3. Ask Copilot: **Read COPILOT_EXECUTION_PROMPT.md and execute the entire mission autonomously from discovery through final assessment. Follow all safety boundaries and do not stop after planning.**
4. Copilot must discover all ZIP archives, inspect all accessible repositories and sources, execute the seven bounded workstreams, and persist evidence/checkpoints.

## Important local data policy
Copilot must create a local SQLite investigation ledger at local/esi_assessment.sqlite3 and timestamped, integrity-checked backups under backups/. These are local-only, gitignored files. SQLite is for inventory, findings metadata, worker checkpoints and evaluation tracking; it is not a replacement for the existing RAG KB. Never push the DB, backups, ZIPs, internal source, credentials or confidential evidence to this public repository.

## Scope and safety
Investigation only. Do not modify company repositories, create company PRs, merge/deploy, mutate production/RAG indexes, copy OSS code or expose confidential data externally. No new platform/PR reviewer implementation without separate authorization. See WAYFINDER.md and COPILOT_EXECUTION_PROMPT.md.

## Status
The committed files are templates and instructions, not evidence that any investigation has occurred. Completion requires actual source inspection, evidence, measured retrieval/evaluation where authorized, reconciled coverage and explicit blockers.