# ESI Wayfinder — authoritative execution plan

## Mission
Autonomously investigate the existing Engineering System Intelligence knowledge environment so future PR reviews can understand changed code, why it exists, cross-repository impact, contracts/assumptions, historical rationale, tests, regression risks, and evidence. Act as Principal Engineer, Engineering Intelligence Architect, and Multi-Agent Research Lead.

An internal RAG/vector knowledge base and APIs already exist. Assess and reuse them before proposing replacement. This is an investigation workspace, not a new RAG application.

## Seven bounded workstreams
A. Repository intelligence: structure, languages/frameworks, modules, entry points, ownership clues, architecture boundaries, APIs, configs, tests, dependency/build/deploy manifests, efficient context units.
B. Cross-repository intelligence: service calls, API contracts, shared libraries, events/schemas, databases, queues, config/deployment coupling; verify edges in code/contracts/config/history.
C. Existing KB assessment: RAG APIs, indexed sources/metadata, filters, chunking, freshness, provenance, retrieval quality, permissions; run realistic engineering queries if authorized; never mutate indexes.
D. Historical intelligence: Git history, PRs/reviews, bugs/fixes/reverts, decisions; if .git or PR access is absent, say so.
E. Docs/operations: architecture docs, Jira, tests, incidents/logs, runbooks, Slack/Teams where accessible; record access and quality.
F. Open-source capability assessment: inspect the actual implementations of every shortlisted public reference project: **RepoSwarm** (`reposwarm/reposwarm`), **Mira** (`miracodeai/mira`), **CodeBoarding** (`CodeBoarding/CodeBoarding`), **Context Mode** (`mksglu/context-mode`), **Graphify**, **Ponytail**, **GitNexus**, and **Limoxel**. Resolve and record the canonical repository URL, owner, default branch and exact inspected commit/tag for each; do not guess when a name is ambiguous. If a project cannot be uniquely identified or accessed, record it as unresolved/inaccessible rather than silently omitting it. Assess each independently for architecture, repository understanding, code intelligence/graphs, context management, retrieval, provenance, incremental updates, evaluation, security, maintenance and license. Compare capabilities against our actual requirements and existing RAG. No copying, vendoring or integration of code.
G. Evaluation: realistic senior engineer questions; measure repository coverage, cross-repo retrieval, correctness, evidence quality, freshness, abstention, hallucinations.

## Parallelism and context discipline
Run independent workstreams concurrently only if the actual Copilot runtime supports genuine parallel agents. Otherwise execute bounded independent tasks sequentially and record this. Never claim concurrency falsely. Each worker reads only its assigned scope, persists detailed evidence to files, and returns a 300–500 word summary containing worker/status, sources, findings, evidence refs, gaps, confidence, open questions, artifact paths. Coordinator consumes summaries and FINDINGS_INDEX first; inspect detailed evidence only for verification. Deduplicate and checkpoint after each batch. Resume from status files after context limits.

## ZIP handling
Find the ZIP directory; list names/sizes; inspect contents to discover actual repo names (never infer from ZIP filename). Validate every archive; detect duplicates, nested/incomplete/corrupt archives and overlapping snapshots. Preserve originals and repo boundaries; never edit source. Exclude generated/dependency/cache/build/binary noise. Analyze every valid ZIP, reconcile valid count vs assessed count. Check .git; without it history is unavailable. These public/reference ZIPs are not the approximately 15 internal company repos. Do not transmit source externally. Record each archive's actual repo name, path, validity, languages/frameworks, modules/entry points, APIs/contracts, dependencies/shared libraries, tests, config/infrastructure, relationships, doc gaps, uncertainty, source paths.

## Source discovery
Inventory approximately 15 internal repos and accessible Git history, Bitbucket Cloud PRs/reviews, existing RAG APIs/indexes, Jira, architecture docs, tests, incidents/logs, Slack/Teams. Do not assume integrations exist. Mark each accessible/partial/inaccessible/not applicable and continue despite blockers. Record repo ref and commit SHA plus analysis timestamp.

## Evidence standard
Every material finding has unique ID, category, description, source system/repo, exact path/API/PR/Jira/doc ref, commit/version/timestamp, concise observation/evidence, confidence high/medium/low, verification verified/partial/unverified, classification fact/assumption/hypothesis/unknown, and PR review impact. Verify relationships from primary evidence. No invented results.

## Stages
1. Discover ZIPs, repos, APIs, tools, docs, source access; reconcile inventory.
2. Execute A–G with bounded scopes and artifact paths.
3. Consolidate, deduplicate, verify high-impact claims and cross-repo edges.
4. Quantify coverage and retrieval gaps.
5. Design target architecture that reuses existing capabilities; consider ingestion, metadata, chunking, graph, retrieval/reranking, provenance, freshness, incremental indexing, context assembly, access controls only when evidence supports them.
6. Prioritize smallest high-impact improvements with effort, dependencies, risks, acceptance criteria. Do not stop after first report.

Future design constraints (not implementation authorization): Python/FastAPI preferred, SQLite available, Docker unavailable, OpenSearch may become available, avoid unnecessary stores/infrastructure, no new cloud infra unless already accessible.

## Required reports
reports/00_EXECUTIVE_SUMMARY.md; 01_REPOSITORY_COVERAGE.md; 02_EXISTING_KB_ASSESSMENT.md; 03_CROSS_REPOSITORY_DEPENDENCIES.md; 04_HISTORICAL_ENGINEERING_KNOWLEDGE.md; 05_DOCUMENTATION_AND_OPERATIONAL_GAPS.md; 06_OPEN_SOURCE_ASSESSMENT.md; 07_EVALUATION_STRATEGY.md; 08_KNOWLEDGE_GAPS_AND_PRIORITIES.md; 09_TARGET_ARCHITECTURE.md; 10_IMPLEMENTATION_ROADMAP.md; plus FINDINGS_INDEX.md and status/WORKER_STATUS.md.

## Safety
Authorized: inspect accessible sources and create investigation artifacts in designated workspace. Not authorized: edit company source repos; push PRs/commits; merge/deploy; change RAG indexes/production; copy OSS code; expose confidential data externally. This repository is public: commit generic instructions/templates and sanitized outputs only. Keep raw source, internal endpoints, tokens, PR/Jira links, logs, screenshots, and confidential evidence in approved private/local storage. No application implementation without separate explicit authorization.

## Completion
Report actual inspected source names/counts, inaccessible sources, valid ZIP count vs assessed count, KB findings and measured query results, verified vs inferred relationships, gaps/confidence, reuse/build/leave-alone recommendations, remaining evidence. Documentation volume is not success; evidence-backed PR context is.

## Copilot Chat prompt
Read README.md, WAYFINDER.md, every instruction/config/schema. Execute this mission. Start Stage 1: locate ZIP directory, inventory and validate every archive, discover repository names from contents, and identify accessible internal repositories and existing RAG APIs/indexes. Do not modify sources or send contents externally. Execute A–G as bounded workers; only claim parallelism if actually supported. Persist detailed findings in files, return <=500-word summaries, keep coordinator context small, update FINDINGS_INDEX.md and status/WORKER_STATUS.md, checkpoint after each batch. Analyze every valid ZIP; verify cross-repo edges in primary source; test existing KB with realistic questions only when authorized; inspect actual OSS implementations without copying. Continue through all stages and produce every required report. Templates are not findings. Keep confidential evidence out of this public repo. No implementation.
