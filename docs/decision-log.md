# Decision log

Every decision, who made it, and the source. Approved decisions are never redone or overwritten; a change is a new entry that supersedes the old one.

| ID | Date | Decision | Decided by | Phase | Source / reason | Supersedes |
|---|---|---|---|---|---|---|
| D-001 | 2026-12-07 | Project home is the GitHub repo `m0h4med/The-Restaurant`; work goes on branches and is merged by PR. | Finance Manager (shared the repo) | 0 | Project chat | — |
| D-002 | 2026-12-07 | GitHub scouting done; nothing third-party installed yet. Shortlist in `docs/research/github-scouting-2026-12.md` awaits approval. | Claude (pending Finance Manager) | 0 | Rule 3 | — |
| D-003 | 2026-12-07 | Install the two MIT skills (Odoo JSON-2 integration, IFRS) into `.claude/skills/`, pinned; Open Accountants not adopted (licence). | Finance Manager | 0 | Decision card; see `.claude/skills/VENDORED.md` | — |
| D-004 | 2026-12-07 | Hosting for now: **Odoo Online** (existing subscription). All designs must work without custom or third-party modules; OCA ideas are rebuilt as automation rules / server actions. Plan confirmed: **Custom, 4 users** (Studio and JSON-2 API available). ZATCA in-Kingdom records question still open for G2. | Finance Manager | 0 | Thread message 2026-12-07 | — |
| D-005 | 2026-12-07 | Restaurant gets **one Odoo user** (back office); floor staff use POS employee PINs. Segregation of duties must therefore come from PIN roles, exception reports and Finance review, not from separate back-office logins. | Finance Manager ("may", to confirm in Phase 18) | 0 | Thread message 2026-12-07 | — |
| D-006 | 2026-12-10 | Link the shared IFRS & SOCPA library `m0h4med/Ifrs-Socpa` as a git submodule at `references/ifrs-socpa`; it is the first source for IFRS/SOCPA citations. | Finance Manager | 0 | Thread message 2026-12-10 | — |
