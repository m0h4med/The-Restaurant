# Scripts

Every script in this folder must follow CLAUDE.md rule 4:

| Requirement | How |
|---|---|
| Dry-run by default | Writes nothing unless `--apply` is passed (and `ODOO_APPLY=1` in `.env`) |
| Logging | Logs every read/write to `logs/<script>-<timestamp>.log` (git-ignored) |
| Idempotent | Safe to run twice; looks up by code/external ID before creating |
| Rollback note | Each script's docstring says how to undo what it did |
| Secrets | Read from `.env` only; never printed or logged |
| Target | Staging only until Phase 23 |

## Index

| Script | Phase | Purpose | Status |
|---|---|---|---|
| _(none yet)_ | | | |
