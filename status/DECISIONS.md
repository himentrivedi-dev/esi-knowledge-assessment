# Decisions and constraints

- Improve evidence-backed context for future PR reviews across approximately 15 repositories.
- Existing internal RAG/vector KB and APIs exist; assess and reuse before replacement.
- Foundation and evaluation first; PR reviewer integration only after baseline and evidence.
- Investigation only: no company source changes, production/index changes, PRs, merges, deployments.
- Bounded parallel workstreams where actual runtime supports them; record execution mode.
- Keep coordinator context small; workers persist evidence and return concise summaries.
- No invented facts, access, history, or test results.
- Python/FastAPI preferred for future application; SQLite available; Docker unavailable; OpenSearch may become available; avoid unnecessary infrastructure.
- Public repository contains generic playbooks/templates only. Internal evidence remains private/local.
