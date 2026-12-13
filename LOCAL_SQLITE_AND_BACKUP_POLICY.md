# Local SQLite ledger and backup policy

This is a local-only investigation ledger, not a replacement for the existing RAG/vector KB and not a product database.

## Required paths
- Database: local/esi_assessment.sqlite3
- Timestamped backups: backups/esi_assessment_YYYYMMDD_HHMMSS.sqlite3
- Optional restore-test area: local/restore_test/

All paths above must be gitignored. Never put internal company data, credentials, raw source, PR/Jira URLs, logs or screenshots in this public repository.

## Suggested logical tables
- repositories: stable repo ID, discovered name, source kind, archive/source ref, branch/ref, commit SHA or archive fingerprint, language/framework summary, assessment status, analyzed timestamp.
- source_access: source ID/type, access status, scope, last checked, sanitized blocker.
- analysis_runs: run ID, start/end, workspace identity, tool/runtime version, status.
- workers: worker ID, workstream, assigned scope, execution mode, status, artifact path.
- worker_checkpoints: worker/run IDs, checkpoint timestamp, last completed unit, next action, source fingerprint.
- findings: finding ID, category, description, classification, confidence, verification status, PR impact, artifact path.
- evidence_refs: evidence ID, finding ID, source type, opaque/sanitized reference, commit/version, observed timestamp, verification status, confidentiality class.
- relationships: source repo/module, target repo/module, relationship type, evidence IDs, confidence, verification status.
- evaluation_cases and evaluation_results: case, question, scope, rubric, run, score, observed result reference.
- backups: backup path, created timestamp, byte size, integrity result, restore-test result.

Use stable primary keys, foreign keys, unique constraints and indexes. Keep detailed reports in files; the DB stores metadata and links rather than duplicate raw evidence.

## Backup and restore requirements
1. Create the database and initial backup before substantive investigation.
2. Use Python sqlite3.Connection.backup() or SQLite .backup; do not copy a live DB file while writes are active.
3. After each meaningful investigation batch, create a timestamped backup.
4. Run PRAGMA integrity_check against the backup.
5. Restore-test a backup into a separate temporary DB and verify it opens and passes integrity check.
6. Retain multiple backups and never overwrite the only valid copy.
7. Record path, timestamp, size, integrity and restore-test result.
8. Document exact restore procedure in local instructions.
9. Keep DB, backups, WAL/SHM/journal files and temporary restore files out of Git.

The local filesystem is authoritative for the ledger and backups. If filesystem access is unavailable, report the blocker rather than substituting a remote database.