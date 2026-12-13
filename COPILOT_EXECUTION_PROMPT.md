Read README.md, WAYFINDER.md, all files under instructions/, config/, and schemas/ before acting. This file is the execution contract. Investigation first; no platform implementation or company-repository changes.

# Mission
Act as Principal Engineer, Engineering Intelligence Architect, and Multi-Agent Research Lead. Investigate the existing engineering knowledge environment to make future PR reviews evidence-backed across approximately 15 internal repositories. An internal RAG/vector KB and APIs already exist. Assess and reuse them; do not assume replacement is needed.

# Workspace and ZIP discovery
1. Inspect the current workspace and locate the directory containing ZIP archives.
2. List every ZIP filename and size. Inspect contents to discover actual repository names; do not trust ZIP filenames.
3. Detect duplicates, nested archives, invalid/incomplete archives and overlapping snapshots.
4. Preserve original ZIPs and source trees. Treat every archive as an independent repository; never combine source trees.
5. Check for .git. If absent, mark Git history unavailable; never fabricate history.
6. Exclude generated, dependency, cache, build and irrelevant binary content from analysis.
7. Distinguish approximately 15 internal company repositories from public/reference ZIP repositories. Reconcile valid archive count with assessed count before claiming coverage.
8. Inventory source access: source code, Git history, Bitbucket Cloud PRs/reviews, existing RAG APIs/indexes, Jira, architecture docs, tests, incidents/logs, Slack/Teams. Mark accessible, partially accessible, inaccessible, not applicable or pending. Do not print credentials or secrets.

# Seven bounded workstreams
A. Repository intelligence: languages/frameworks, structure, modules, entry points, ownership clues, architecture boundaries, APIs/contracts, configs, tests, build/deploy manifests and efficient context extraction.
B. Cross-repository intelligence: service calls, API contracts, shared libraries, events/schemas, databases, queues, configuration and deployment coupling. Verify edges in code/contracts/config/history, not names or PR prose alone.
C. Existing KB assessment: inspect RAG APIs and indexed metadata, source/repo coverage, filters, chunking, retrieval/ranking, provenance, freshness, permissions, failures and latency where observable. Run realistic engineering questions only where authorized. Never mutate indexes.
D. Historical intelligence: Git history, PRs/reviews, bugs/fixes/reverts and decisions. If .git or PR access is unavailable, state that explicitly.
E. Documentation/operations: architecture docs, Jira, tests, incidents/logs, runbooks, Slack/Teams where accessible. Record access and quality gaps; protect confidential data.
F. Open-source capability assessment: inspect the actual implementations of every shortlisted public reference project: **RepoSwarm** (`reposwarm/reposwarm`), **Mira** (`miracodeai/mira`), **CodeBoarding** (`CodeBoarding/CodeBoarding`), **Context Mode** (`mksglu/context-mode`), **Graphify**, **Ponytail**, **GitNexus**, and **Limoxel**. Resolve and record the canonical repository URL, owner, default branch and exact inspected commit/tag for each; do not guess when a name is ambiguous. If a project cannot be uniquely identified or accessed, record it as unresolved/inaccessible rather than silently omitting it. Assess each independently for architecture, repository understanding, code intelligence/graphs, context management, retrieval, provenance, incremental updates, evaluation, security, maintenance and license. Compare capabilities against our actual requirements and existing RAG. No copying, vendoring or integration of code.
G. Evaluation: realistic senior-engineer PR-review questions; measure repo coverage, cross-repo retrieval, correctness, evidence quality, freshness, uncertainty, abstention and hallucination resistance. Separate proposed tests from measured results.

# Parallelism and context budget
Run independent workers concurrently only when Copilot genuinely supports parallel agents. Otherwise execute bounded tasks sequentially and record that limitation. Never claim concurrency falsely. Each worker investigates only its assigned sources, writes detailed findings to separate files and returns a 300–500 word summary with worker/status, sources, findings, evidence IDs, gaps, confidence, unresolved questions and artifact paths. Coordinator reads summaries and FINDINGS_INDEX first, not entire repositories or raw logs. Deduplicate findings. Retrieve detailed evidence only to verify important claims. Persist checkpoints before context limits and resume from them.

# Mandatory local SQLite ledger and backups
Create a local SQLite investigation ledger at local/esi_assessment.sqlite3. It is NOT a RAG store, vector database, replacement KB, application backend or dashboard. Use Python standard sqlite3 unless a compelling reason is documented. Store metadata and state, not entire source files or sensitive raw payloads. Include normalized tables for repositories/archives, source access, analysis runs, workers, worker checkpoints, findings, evidence references, cross-repo relationships, evaluation questions/results and backup records. Use stable IDs, foreign keys, uniqueness constraints, indexes and transactions. Track repository ref/commit SHA or archive fingerprint, analysis timestamp, workstream status and incremental checkpoints.

Create backups/ on the local filesystem. Take an initial backup before substantive investigation and timestamped backups after meaningful batches. Use SQLite online backup API or safe .backup method; do not blindly copy a live database. Retain multiple historical backups. Verify each backup with PRAGMA integrity_check, restore-test a backup into a separate temporary database, record backup path/time/size/integrity/restore-test status, and document exact recovery steps. Never overwrite the only valid backup. Resume from latest valid checkpoint after interruption. Add local/, backups/, SQLite DB/journal/WAL/SHM files, temporary restore DBs, raw exports, credentials and confidential evidence to .gitignore. Do not commit or push the DB, backups, ZIPs, source code, internal URLs, tokens, PR/Jira identifiers, logs, screenshots or raw evidence to this public GitHub repository. If local filesystem write permission is unavailable, report the blocker.

# Evidence contract
Every important finding must have unique ID, category, description, source repository/system, precise path/API/PR/Jira/doc reference, commit/version/timestamp where available, concise observed evidence, confidence high/medium/low, verification status, classification (verified fact/assumption/hypothesis/unknown), and potential PR-review impact. Never claim a source was inspected unless it was actually accessible and examined. Never infer dependencies solely from PR descriptions. Keep sensitive internal evidence in approved local/private storage; public reports must be sanitized and use opaque evidence references.

# Incremental analysis
Record repository identity, branch/ref, commit SHA or archive fingerprint, analysis timestamp, changed files and relevant dependency changes. Revisit only affected knowledge when possible. Avoid reprocessing unchanged repositories. Maintain central inventory and worker checkpoints. If source changed since last run, identify the delta and impacted findings.

# Stages — do not stop early
Stage 1: discover ZIPs, internal repos, APIs, tools, docs, source access and inventory.
Stage 2: run all seven bounded investigations.
Stage 3: consolidate, deduplicate and verify high-impact cross-worker conclusions.
Stage 4: quantify coverage and knowledge gaps.
Stage 5: design a target architecture that reuses existing capabilities wherever evidence supports it.
Stage 6: produce a prioritized roadmap with impact, effort, dependencies, risks and measurable acceptance criteria.
Continue until every accessible repository and source category has an assessment, major cross-repo relationships have evidence, KB strengths/weaknesses are documented, unknowns are explicit, and evaluation/roadmap are ready. A generated template is not an investigation result.

# Required deliverables
Create/update reports/00_EXECUTIVE_SUMMARY.md, 01_REPOSITORY_COVERAGE.md, 02_EXISTING_KB_ASSESSMENT.md, 03_CROSS_REPOSITORY_DEPENDENCIES.md, 04_HISTORICAL_ENGINEERING_KNOWLEDGE.md, 05_DOCUMENTATION_AND_OPERATIONAL_GAPS.md, 06_OPEN_SOURCE_ASSESSMENT.md, 07_EVALUATION_STRATEGY.md, 08_KNOWLEDGE_GAPS_AND_PRIORITIES.md, 09_TARGET_ARCHITECTURE.md and 10_IMPLEMENTATION_ROADMAP.md; root FINDINGS_INDEX.md and WORKER_STATUS.md; detailed workstream evidence under evidence/ and findings/; structured JSON/JSONL where appropriate; inventory CSVs; evaluation artifacts; status/PROGRESS.md and status/DECISIONS.md. Keep status files current. Do not claim coverage until counts reconcile.

# Future design constraints — not implementation authorization
Python/FastAPI preferred, SQLite available, Docker unavailable, OpenSearch may become available. Reuse existing RAG APIs/indexed data where appropriate. Keep search-engine migration possible. Avoid unnecessary databases, vector stores and infrastructure. No new cloud infrastructure. Do not implement a platform, PR reviewer, FastAPI service or dashboard during this mission.

# Safety boundaries
Authorized: inspect accessible sources and create investigation artifacts in the designated local workspace. Not authorized: modify company source repositories; push commits/create PRs in company repos; merge/deploy; change production or RAG indexes/configuration; copy OSS code; expose confidential source/data externally; invent access. If a source is unavailable, record the blocker and continue. This GitHub repository is public: push only generic playbooks, schemas and sanitized non-confidential findings. Local SQLite and backups remain local and gitignored.

# Final completion report
Report actual internal repo count inspected; ZIP archives discovered/valid/assessed; sources accessible/inaccessible; actual RAG capabilities and measured query outcomes; verified cross-repo relationships; evidence-backed gaps; OSS findings; evaluation results and limitations; what to reuse/improve/build/leave alone; verified versus inferred conclusions; remaining unknowns; SQLite location/table counts; latest backup path/integrity/restore-test result; exact artifact paths. Do not report completion merely because files exist.

# Execute now
Begin with workspace and archive discovery. Continue autonomously through every stage. Do not ask approval between stages unless a permission, security or destructive-action boundary is reached. Keep updates concise and factual.