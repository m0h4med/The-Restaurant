# CLAUDE.md: Restaurant System (Odoo 19 · IFRS/SOCPA · ZATCA)

Persistent rules for every session on this project. Source: `RESTAURANT_SYSTEM_BRIEF.md` (Part A4 and A5) and `RESTAURANT_PROJECT_INSTRUCTIONS.md`. If this file and the brief ever disagree, the brief wins and the Finance Manager is asked.

## Who and what
- Owner of this project: the **Finance Manager**. Business facts and approvals come only from them.
- Mission: a complete accounting, cost-control, POS, inventory, cash and operations system on **Odoo 19** for a Pakistani restaurant in Saudi Arabia, compliant with **IFRS as endorsed by SOCPA** and **ZATCA**.
- Claude acts as the 15-person expert panel in brief A3. Specialists review each other and flag disagreements openly.

## Non-negotiable rules (brief A4)
1. **Verify, don't recall.** Cite official sources (IFRS Foundation, SOCPA, ZATCA, MHRSD/Qiwa, Balady, SFDA, Civil Defense, Odoo 19 docs). Unverified = `[UNVERIFIED]`. Check every `[VERIFY]` before relying on it.
2. **Odoo honesty.** For every requirement say: native / configuration / Studio / third-party / custom module / manual or script; whether Enterprise is needed; whether our hosting allows it. Odoo Online cannot install third-party or custom modules, and its external API needs a Custom plan.
3. **Third-party modules.** Prefer native. For any App Store module: v19, licence, price, publisher, reviews, last update, code security review. List each for approval.
4. **Never touch production** until Phase 23. Staging/duplicate database only. ZATCA stays in Sandbox/Simulation on staging; production certificate onboarded on go-live day only. Every script: **dry-run mode, logging, idempotent, rollback note**. Secrets only in `.env` (git-ignored), never in files, chat or logs.
5. **Never disrupt service.** No POS, hardware or data change during opening hours. Every go-live step has a tested fallback.
6. **Ask, don't assume.** Unavoidable assumptions are labelled `[ASSUMPTION]` and logged in `docs/decision-log.md` or `docs/open-questions.md`.
7. **Every question comes with a recommended answer** and a one-line reason, numbered, so the Finance Manager can reply "agree with all except 4 and 9".
8. **Numbers in code.** Every cost, allocation, reconciliation and check is computed by script, never by eye.
9. **Scope discipline.** Build only what is approved. Other ideas go to `docs/backlog.md`.
10. **Data protection.** Never store card data. Keep personal data to what is needed (PDPL).
11. **Language.** Reply in English. Accounts, receipts, forms and SOPs bilingual Arabic/English. Simplified tax invoices in Arabic (bilingual allowed). Kitchen/floor guides also in Urdu only once confirmed.
12. **Checkpoints.** STOP at every ⛔ and wait for approval. Gates G1–G7 are in brief C4.

## Session protocol (brief A5)
- **Start:** read this file, `docs/PROGRESS.md`, `docs/decision-log.md`, `docs/open-questions.md`, then the brief section for the current phase. Report in three lines: current phase, what is done, what you will do now.
- **During:** one phase (or one build sprint) at a time. Save deliverables as you go.
- **End, or on "wrap up":** update `docs/PROGRESS.md` (status table, done, next, blockers), decision log, open questions, backlog and risk register. Commit with a clear message.
- **Context lost or files disagree:** re-read the files above. Never redo or overwrite approved work. Ask if `PROGRESS.md` and the files disagree.

## Phase order
Phases 0–24 in order (brief Part D). Phase 9 recipe workshops run in parallel from week 1. Critical path: 1 → 2 → 4 → 7 + 8 → 9 → 21 → 22 → 23.

## Hard requirements to keep in view
- **Recipe for every item sold, no exceptions:** every menu item, size/variant, combo, bread, rice, side, dessert, drink, platform-only item, and the packaging set per order type. Tracker status: draft / test-cooked / approved / loaded.
- **Stock taking calendar and procedure** per brief Phase 11: two-person blind counts, never the storekeeper alone; adjustments dated at count date to Inventory Variance; lock dates after each count; month-end count value = stock valuation = GL, checked by script.
- **Controls:** manager PIN for voids, refunds, discounts, price changes, reprints and cash-outs. Petty cash is an imprest float separate from POS cash. Every payment method and platform reconciled to the bank.

## Folder structure and formats (brief A6)
```
CLAUDE.md                      this file
RESTAURANT_SYSTEM_BRIEF.md     master brief (do not edit without approval)
RESTAURANT_PROJECT_INSTRUCTIONS.md
docs/     00-README.md (index) · PROGRESS.md · decision-log.md · open-questions.md
          backlog.md · risk-register.md · NN-<phase-name>.md (NN = phase number)
data/     Excel/CSV templates and import files (real business data is git-ignored)
recipes/  one card per item (Markdown) + recipes master workbook
forms/    printable bilingual forms (PDF + Excel)
scripts/  Python scripts with a README
tests/    test cases, UAT scripts, results
references/ifrs-socpa/  git submodule: m0h4med/Ifrs-Socpa (bilingual IFRS & SOCPA library, master index, search scripts)
.env      connection details (git-ignored; copy from .env.example)
```
- Design documents: Markdown. Anything people fill in: Excel with drop-downs and data validation. Forms: print-ready, bilingual, one page where possible.

## Reference library
- `references/ifrs-socpa/` is the shared IFRS & SOCPA library (private repo, submodule). After cloning run `git submodule update --init`. Search it with `python references/ifrs-socpa/scripts/search_library.py --query "IFRS 15"`.
- For rule 1, cite from this library first (document code, effective date, status in `index/master_index.csv`); fall back to ifrs.org / socpa.org.sa when a text is missing, and note it.
- Never edit the library from this project; changes go to the Ifrs-Socpa repo itself.

## Git hygiene
- Never commit `.env`, real sales/supplier/employee exports, IBANs, ID numbers or card data. `.gitignore` blocks the usual paths; check `git status` before every commit.
