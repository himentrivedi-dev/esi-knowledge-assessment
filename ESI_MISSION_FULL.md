# ESI Mission — Full Autonomous Investigation and Knowledge Assessment

Act as a Principal Engineer, Engineering Intelligence Architect, and Multi-Agent Research Lead.

Your mission is to execute the complete investigation described in `WAYFINDER.md`.

This is an investigation-first mission. Do not build a new RAG platform, PR reviewer, or application. Our existing internal RAG/vector knowledge base and APIs must be assessed and reused wherever appropriate.

## 1. First, understand the entire workspace

Before doing anything:

1. Read `README.md`, `WAYFINDER.md`, all files under `instructions/`, `config/`, and `schemas/`.
2. Inspect the existing directory structure.
3. Locate the directory containing all repository ZIP archives.
4. Inventory every ZIP, recording filename and size.
5. Inspect archive contents to determine actual repository names.
6. Identify duplicates, nested archives, invalid archives and incomplete archives.
7. Preserve all original ZIP files and source repositories.
8. Distinguish internal company repositories from public/reference repositories.

Do not assume ZIP filenames represent repository names.

## 2. Execute all seven investigations

Use the seven workstreams defined in the repository:

A. Repository intelligence  
B. Cross-repository intelligence  
C. Existing knowledge-base assessment  
D. Historical engineering intelligence  
E. Documentation and operational intelligence  
F. Open-source capability assessment  
G. Evaluation and quality assessment

Run genuinely independent agents concurrently wherever the Copilot runtime supports them.

If parallel agents are unavailable, execute bounded independent tasks and persist their results before proceeding. Never pretend sequential work was parallel.

Do not overload the coordinator context.

Each worker must:

- Investigate only its assigned scope.
- Persist detailed findings in separate files.
- Produce a concise 300–500-word summary.
- Include source references, confidence, evidence, gaps and unresolved questions.
- Save its progress before reaching context limits.

The coordinator must consume summaries and `FINDINGS_INDEX.md`, not entire repository contents or raw investigation logs.

## 3. Investigate every repository

Analyze every valid ZIP archive independently.

For every repository, record:

- Actual repository name and ZIP filename.
- Languages and frameworks.
- Major modules and entry points.
- APIs and contracts.
- External service dependencies.
- Shared libraries.
- Tests and available coverage evidence.
- Configuration and infrastructure.
- Cross-repository relationships.
- Documentation gaps.
- Git history availability.
- Source references and uncertainty.

Check whether `.git` exists. Never invent Git history, PR history or engineering decisions.

Reconcile the number of valid archives discovered with the number actually assessed before claiming coverage.

Also investigate all accessible internal company repositories, approximately 15, separately from ZIP reference repositories.

## 4. Existing knowledge base is a priority

We already have an internal RAG/vector knowledge base and APIs.

Do not create a replacement.

Investigate:

- Existing APIs and their capabilities.
- Indexed repositories and source types.
- Metadata and repository filtering.
- Chunking and retrieval strategy.
- Freshness and incremental updates.
- Provenance and source references.
- Retrieval quality and limitations.
- Whether it can answer real senior-engineer questions.

Where access permits, run representative engineering queries and record actual retrieval results.

Do not mutate existing indexes or production configuration.

Identify what should be reused, improved, added or left alone.

## 5. Local SQLite investigation ledger — required

Create a lightweight local SQLite database for investigation state management.

Database location:

`local/esi_assessment.sqlite3`

This database is NOT a replacement for our existing RAG knowledge base.

It is only a local investigation ledger and checkpoint store.

Use Python's built-in SQLite support unless there is a compelling reason otherwise.

Design appropriate tables for:

- repositories
- source archives
- source access status
- worker assignments
- worker checkpoints
- findings
- evidence references
- cross-repository relationships
- evaluation questions
- evaluation results
- analysis runs and timestamps

Use stable IDs and appropriate foreign keys, indexes and uniqueness constraints.

Keep detailed reports and evidence in their designated files. Store structured metadata and references in SQLite rather than duplicating entire source files or raw repository contents.

Make the database resilient to interruption. Use transactions appropriately and support safe restart/resume.

Do not build a web application, FastAPI service, dashboard, or new knowledge retrieval engine.

## 6. Local backup and recovery — mandatory

Create a local backup directory:

`backups/`

The SQLite database and backups must remain local and must NEVER be committed or pushed to GitHub.

Implement a reliable backup procedure using SQLite's backup API or equivalent safe SQLite backup functionality.

Requirements:

1. Create an initial backup before substantial investigation begins.
2. Create timestamped backups after meaningful investigation batches.
3. Retain multiple historical backups.
4. Verify backup integrity using SQLite integrity checks.
5. Test restoration into a separate temporary database.
6. Record backup timestamp, size, integrity result and location in the local status records.
7. Document exact restore instructions.
8. Resume investigation from the latest valid checkpoint after interruption.
9. Never overwrite the only valid backup.

Do not blindly copy a live SQLite database file while it is being written.

Add `local/` and `backups/` to `.gitignore`, along with database journals, WAL files, sensitive exports, credentials and confidential evidence.

Do not upload the database, backups or internal company data to GitHub.

## 7. Incremental investigation

Record for every repository:

- Repository identifier.
- Branch/ref.
- Commit SHA or archive fingerprint.
- Analysis timestamp.
- Completed workstreams.
- Outstanding work.
- Relevant changed files.
- Dependency changes.
- Last successful checkpoint.

Do not reprocess unchanged repositories unnecessarily.

If a repository changes, identify affected modules and dependent repositories and revisit only relevant findings where possible.

Persist checkpoints frequently.

If Copilot context runs out, resume from persisted files and SQLite state. Do not restart the entire investigation.

## 8. Evidence and quality

Every important finding must include:

- Unique finding ID.
- Category and description.
- Exact source repository/system.
- File path, API, PR, Jira or other precise reference.
- Commit SHA/version where available.
- Evidence observation.
- Confidence: high, medium or low.
- Verification status.
- Potential PR review impact.

Clearly distinguish verified facts, assumptions, hypotheses and unknowns.

Never invent findings, source access, test results, dependencies or historical decisions.

Keep sensitive internal evidence in approved local/private storage.

This repository is public. Commit only generic instructions, sanitized findings and non-confidential metadata.

## 9. Required deliverables

Complete all required reports listed in `WAYFINDER.md`:

- `00_EXECUTIVE_SUMMARY.md`
- `01_REPOSITORY_COVERAGE.md`
- `02_EXISTING_KB_ASSESSMENT.md`
- `03_CROSS_REPOSITORY_DEPENDENCIES.md`
- `04_HISTORICAL_ENGINEERING_KNOWLEDGE.md`
- `05_DOCUMENTATION_AND_OPERATIONAL_GAPS.md`
- `06_OPEN_SOURCE_ASSESSMENT.md`
- `07_EVALUATION_STRATEGY.md`
- `08_KNOWLEDGE_GAPS_AND_PRIORITIES.md`
- `09_TARGET_ARCHITECTURE.md`
- `FINDINGS_INDEX.md`
- `WORKER_STATUS.md`

Also complete the implementation roadmap and all detailed worker evidence artifacts.

Create `WORKER_STATUS.md` at the repository root if it does not already exist.

Update the existing status and progress files continuously.

Use structured JSON/JSONL where appropriate.

## 10. Execution autonomy

Do not stop after creating an inventory or the first report.

Continue through all investigation stages until every accessible repository and source category has been assessed, or a specific blocker is documented.

Do not ask for approval between investigation stages.

If a credential or permission is missing, record the blocker and continue with other workstreams.

Do not:

- Modify company source repositories.
- Push commits or create PRs in company repositories.
- Merge or deploy anything.
- Change production systems or existing RAG indexes.
- Copy open-source code.
- Expose confidential source code externally.
- Implement a new platform without explicit authorization.

You may create and update investigation artifacts in this designated workspace.

## 11. Final completion report

At completion, provide:

1. Actual number of internal repositories inspected.
2. Number of ZIP archives discovered, valid and assessed.
3. Sources accessible and inaccessible.
4. Actual existing RAG capabilities and measured retrieval results.
5. Most important verified knowledge gaps.
6. Cross-repository dependencies supported by evidence.
7. Open-source findings.
8. Evaluation results and limitations.
9. What should be reused, improved, built or left alone.
10. Remaining unknowns and blockers.
11. SQLite database location and record counts.
12. Latest backup location, integrity status and restore-test result.
13. Exact files updated and remaining work.

Do not claim completion because files exist. Completion requires actual investigation and evidence.


## 12. Explicit public/open-source reference shortlist

The open-source assessment must cover every shortlisted reference below, not just a subset:

- RepoSwarm — `reposwarm/reposwarm`
- Mira — `miracodeai/mira`
- CodeBoarding — `https://github.com/CodeBoarding/CodeBoarding`
- Context Mode — `https://github.com/mksglu/context-mode`
- Graphify
- Ponytail
- GitNexus
- Limoxel

For Graphify, Ponytail, GitNexus and Limoxel, resolve the canonical public repository from the project name and prior shortlist context. Verify the owner, repository URL and exact commit/tag inspected; do not guess or conflate similarly named projects. If canonical identity cannot be established, record the ambiguity as an explicit blocker and continue with the others. Assess each project independently for architecture, repository/code understanding, graph/dependency intelligence, context management, retrieval, provenance, incremental updates, evaluation, security, maintenance and license. Compare each with the existing internal RAG/KB and the ESI requirements. Do not copy, vendor or integrate source code.

**Begin with discovery. Continue autonomously through the entire mission.**
