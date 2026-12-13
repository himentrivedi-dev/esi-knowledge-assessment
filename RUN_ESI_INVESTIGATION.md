# Run the ESI Investigation

Paste the instruction below into GitHub Copilot Chat in Agent mode from the VS Code workspace that contains this repository and the directory holding the repository ZIP archives.

---

Read `COPILOT_EXECUTION_PROMPT.md` completely and execute the entire ESI investigation autonomously.

Follow every instruction, workstream, safety boundary and completion criterion. Start with workspace and ZIP discovery, then continue through all investigation stages without stopping after planning.

Create the local SQLite investigation database and timestamped, integrity-verified local backups before substantive investigation. Resume from checkpoints after interruptions.

Do not modify company repositories or production systems. Do not push confidential data to this public repository.

Continue until the evidence-backed final assessment and implementation roadmap are complete. Report actual progress and blockers.

---

## Important

- Run this from the workspace containing this repository and the repository ZIP archive directory.
- Keep the SQLite database, backups, extracted company source code, and confidential evidence on the local filesystem.
- Do not commit or push company source code, ZIP archives, database files, backups, credentials, internal URLs, or confidential investigation evidence to this public repository.
- This file is only the launch instruction. The full scope, workstreams, evidence rules, safety boundaries, and completion criteria are defined in `COPILOT_EXECUTION_PROMPT.md`.
