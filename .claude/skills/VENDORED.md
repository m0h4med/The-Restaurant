# Vendored third-party skills

Approved by the Finance Manager on 2026-12-07 (decision D-003). Copied unchanged from the pinned commits below. To update: re-vet (licence, red-flag scan) and record a new decision.

| Skill folder | Source | Commit | Licence | Notes |
|---|---|---|---|---|
| `odoo-integration/` | github.com/txampa/claude-skill-odoo-integration | `ae278555a791306282601a4461b8d2b1a0134920` | MIT (LICENSE.txt) | Odoo XML-RPC and JSON-2 (Odoo 19). Examples are Node.js; our scripts are Python. Project rules in CLAUDE.md (dry-run, staging only, secrets in .env) override its deployment advice. |
| `ifrs/` | github.com/ramyatrouny/ifrs-skill (folder `ifrs/`) | `fda78bbc4080790ae9cf5d1fe47b931c1610e44e` | MIT (LICENSE) | General IFRS/IAS knowledge. Always cross-check against IFRS Foundation text and SOCPA endorsement (CLAUDE.md rule 1). |
