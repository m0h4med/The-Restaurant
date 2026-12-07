# GitHub scouting: Odoo 19 restaurant setup and Claude skills

Date: 2026-12-07 · Requested by: Finance Manager · Status: **awaiting approval** (CLAUDE.md rule 3: nothing third-party is installed without approval)

## How this was checked
- GitHub repository search (stars, last push, licence) for Odoo 19 restaurant/POS/recipe/inventory/ZATCA repos and for Claude skills (Odoo, IFRS, Saudi tax, restaurant).
- Shortlisted repos were cloned read-only. For each: Odoo 19 branch present, licence read, files counted, and a scan for red flags (piped shell installs, `eval`, base64 payloads, instructions to hide things from the user). Hits found were all benign (env-var reads, security advice).
- Native Odoo 19 modules were confirmed by listing `addons/` on the `19.0` branch of `odoo/odoo` (Community source). Enterprise modules are not in that repo and are marked [VERIFY].
- Odoo Online cannot install any third-party or OCA module (rule 2). Everything in sections 2 and 3 applies only if we host on Odoo.sh or on-premise. Hosting is decided at G2 (Phase 4).

## 1. Headline findings
1. **There is no credible ready-made "restaurant system" for Odoo 19 on GitHub.** Every restaurant-specific Odoo 19 repo found has 0–1 stars, a single author, and usually no licence. The best "setup" is the **native Odoo 19 restaurant stack + selected OCA modules + our own scripts**, which is what the brief already plans.
2. **OCA (Odoo Community Association) already has 19.0 branches** for the modules that matter most to us: stock counts with recount thresholds and variance reasons, location freeze during counts, waste reason codes, purchase requests with approval, audit log, management reporting (MIS Builder) and budgets.
3. **No Odoo 19 integration exists on GitHub for Jahez, HungerStation, Keeta, ToYou or The Chefz.** Phase 13 should plan re-entry on the POS with controls, unless the Odoo Apps store has a vetted one [VERIFY on apps.odoo.com in Phase 13].
4. **No recipe-costing module for Odoo 19.** Native BoMs (Kit for menu items, Manufacture for sub-recipes) + `pos_mrp` + our validation/costing scripts remain the plan.
5. **Best skills found:** Open Accountants (Saudi VAT, e-invoicing, Zakat, WHT, GOSI, IFRS 3/15/16/18; heavily cited to zatca.gov.sa) but its licence needs a paid licence for organisations over 5 people. Two MIT skills are usable free: an Odoo JSON-2 integration skill and a general IFRS skill.

## 2. Native Odoo 19 stack (confirmed in `odoo/odoo` 19.0)
| Module | Purpose for us | Type | Edition |
|---|---|---|---|
| `pos_restaurant` | Floor plan, tables, course/kitchen sending, bill splitting | native | Community |
| `pos_hr`, `pos_hr_restaurant` | Employee login with PIN, per-employee rights | native | Community |
| `pos_mrp` | Sell Kit-BoM products from POS (recipe deduction) | native | Community |
| `pos_discount` | Global discount with control | native | Community |
| `pos_loyalty`, `pos_restaurant_loyalty` | Loyalty/gift cards (backlog B-001) | native | Community |
| `pos_self_order` | QR/self-order (backlog B-002) | native | Community |
| `pos_online_payment` | Online payments | native | Community |
| `l10n_sa`, `l10n_sa_pos` | Saudi chart, taxes, POS localisation | native | Community |
| `l10n_sa_edi`, `l10n_sa_edi_pos` | ZATCA Phase 2 e-invoicing incl. POS simplified invoices | native | Community source; [VERIFY] whether the Accounting app needed for it is Enterprise-only |
| `l10n_sa_withholding_tax` | Saudi WHT | native | Community |
| `mrp`, `stock_account` | Sub-recipe production, stock valuation (AVCO) | native | Community |
| `hr_expense` | Petty cash / expenses | native | Community |
| Preparation Display, full Accounting, Assets, Budgets, Payroll (SA), Documents, Approvals, Quality, Spreadsheet dashboards | | native | **Enterprise** [VERIFY each in Phase 4] |

## 3. OCA modules with a 19.0 branch (Odoo.sh / on-premise only)
Licence: AGPL-3 or LGPL-3 (OCA standard). Publisher: Odoo Community Association. All repos pushed within the last 3 weeks.

| Brief need | OCA module (repo) | Recommendation |
|---|---|---|
| Phase 11: recount when variance exceeds threshold | `stock_inventory_discrepancy` (stock-logistics-warehouse) | **Shortlist** |
| Phase 11: reason for each variance | `stock_inventory_justification` (stock-logistics-warehouse) | **Shortlist** |
| Phase 11: freeze movements during counts | `stock_inventory_lockdown`, `stock_location_lockdown` (stock-logistics-warehouse) | **Shortlist** |
| Phase 11: count sessions per location | `stock_inventory` (stock-logistics-warehouse) | Evaluate vs native count requests |
| Phase 10: waste with reason codes | `scrap_reason_code` (stock-logistics-workflow) | **Shortlist** |
| Phase 10: block negative stock | `stock_no_negative` (stock-logistics-workflow) | Evaluate (may block service if recipes are wrong) |
| Phase 10: purchase request → approval → PO | `purchase_request` (purchase-workflow) | **Shortlist** (Community has no Approvals app) |
| Phase 10: supplier price control | `purchase_last_price_info`, `purchase_order_supplierinfo_update` (purchase-workflow) | Shortlist |
| Phase 18: audit trail of changes | `auditlog` (server-tools) | **Shortlist** |
| Phase 18: backups | `auto_backup` (server-tools) | Shortlist if on-premise |
| Phase 18: lock dates per journal | `account_journal_lock_date`, `account_lock_date_update` (account-financial-tools) | Shortlist |
| Phase 16: asset register (if Community) | `account_asset_management` (account-financial-tools) | Only if we are not on Enterprise |
| Phase 14: bank reconciliation (if Community) | `account_reconcile_oca` (account-reconcile) | Only if we are not on Enterprise |
| Phase 19: management pack, EBITDA, budget vs actual | `mis_builder`, `mis_builder_budget` (mis-builder), `account_ebitda_report`, `account_financial_report`, `account_tax_balance` (account-financial-reporting), `account_budget_oca` | **Shortlist** |
| Phase 19/21: Excel reports and SQL views | `report_xlsx`, `bi_sql_editor`, `kpi` (reporting-engine) | Shortlist |
| Phase 24: year-end closing | `account_fiscal_year_closing` (account-closing) | Later |

OCA `pos` has only 6 modules migrated to 19.0 so far (e.g. `pos_session_sequence`, `pos_edit_order_line`); none is critical for us.

## 4. Restaurant-specific repos found (not recommended)
| Repo | What | Why not |
|---|---|---|
| ahmedsolangi/odoo-smart-restaurant, IbrahemIsbieh/Smart-Restaurant, TanvirAhmedCSE/restaurant-pos-odoo-19 | Odoo 19 restaurant addons | 0 stars, single author, no licence, overlaps native |
| elfenick/odoo-kds, PremPT/odoo-kitchen-display | Kitchen display for Odoo 19 Community | 0–1 stars; only consider if we are on Community and need a KDS |
| Gitjaphet/pos_action_lock_intc | Password for discounts/refunds/cancellations (Odoo 19) | 0 stars, no licence; native `pos_hr` rights cover most of this [VERIFY in Phase 12] |
| JibenCL/odoo-recipe-costing | Recipe costing | Last updated 2017 |
| NBrain-Studio/…zatca…, matif157/odoo-gulf-einvoicing, amr-devops/l10n_sa_edi_pos_direct | ZATCA modules | Native `l10n_sa_edi_pos` covers Phase 2; third-party ZATCA is a compliance risk |
| clawnify/OpenKitchen (MIT, 8★) | Standalone recipe-costing app | Not Odoo; useful only as a design reference for recipe cards |

## 5. Claude skills and connectors
### Already available in this project (no install needed)
- **odoo-tools plugin** (connect, export, studio-style changes over RPC, Odoo 10–19). Use read-only first in Phase 4.
- **xlsx, docx, pdf skills** for Excel templates with validation (recipes, counts, petty cash) and bilingual forms.

### Candidates from GitHub
| # | Skill | Licence | Quality | Recommendation |
|---|---|---|---|---|
| S1 | **openaccountants/openaccountants**: `saudi-arabia-vat`, `saudi-einvoice`, `sa-zakat`, `sa-withholding-tax`, `sa-gosi-saudization`, `ifrs3-business-combinations`, `ifrs15-revenue`, `ifrs16-leases`, `ifrs18-presentation`, `financial-reporting-workflow-base` | Open Accountants Skills Licence v2.0: free only for organisations with **5 or fewer** staff and contractors; otherwise a **commercial licence** is required | Best found: 540★, updated today, ~55 citations to zatca.gov.sa per Saudi skill, plain Markdown, no executable code | **Use only if we buy a licence** (or the company qualifies). Strongest fit for Phases 3, 5, 6 and 15 |
| S2 | **txampa/claude-skill-odoo-integration** | MIT | 20★, updated 2026-12-03; covers Odoo 19 JSON-2 API and its gotchas; Node.js examples (our scripts are Python) | **Adopt** as reference for Phase 21 scripts |
| S3 | **ramyatrouny/ifrs-skill** | MIT | 33★; broad IFRS/IAS coverage with some ifrs.org citations | **Adopt**, always cross-checked against IFRS Foundation text (rule 1) |
| S4 | mart337i/odoo-skills (`odoo-19.0` and dev skills) | **No licence file** | 83★, good Odoo dev content | Do not copy. Reference only if we build a custom module |
| S5 | ivnvxd/mcp-server-odoo (MCP server) | MPL-2.0 | 424★, active, JSON-2 on Odoo 19, read-only mode | Fallback if odoo-tools does not fit our hosting |
| — | qeemah-cloud/skills (ZATCA, VAT, GOSI) | MIT | Marketing content, links to a vendor site, no official citations | Reject |
| — | restaurant marketing/review skills | MIT | Off-scope (marketing, reviews) | Reject (backlog if wanted) |

## 6. Proposed next step (on approval)
1. Vendor S2 and S3 into this repo under `.claude/skills/`, with their LICENSE files and a pinned commit, so every session on this project loads them.
2. S1: decide whether to buy the Open Accountants commercial licence (or confirm the company qualifies as a small business). Until then, not installed.
3. Record the OCA shortlist as a candidate list for the Phase 4 module table; final choice at G2 once edition and hosting are known.

## 7. If we stay on Odoo Online: rebuild the OCA ideas instead of installing them
Asked 2026-12-07: can we copy the OCA logic so it works on Odoo Online?

**Yes, as a clean rebuild of the idea, not a copy of the code.** Odoo Online cannot load any module code, but it does allow Studio fields, automation rules and Python server actions (sandboxed, no imports), and external scripts over the JSON-2 API (Custom plan only). The `odoo-payroll` project already works this way (WPS file built in a server action). We read the OCA code to learn the rules, then write our own small server actions. Licence: OCA is AGPL/LGPL; learning from it and writing our own code is fine, and even copied code used only internally triggers no obligation to publish, but a clean rewrite keeps us free of that question.

| OCA module | On Odoo Online | How | Effort |
|---|---|---|---|
| `scrap_reason_code` | **Not needed** | Native in 19: `stock.scrap.reason.tag` on scrap orders (checked in 19.0 source) | none |
| `purchase_request` | **Not needed** | Native PO two-step approval (`po_double_validation`, checked in 19.0 source) + Enterprise Approvals app for purchase requests [VERIFY on our plan] | config |
| `mis_builder`, budgets, EBITDA | **Not needed** | Enterprise custom financial reports, Budgets and Spreadsheet dashboards [VERIFY] | config |
| `account_asset_management`, `account_reconcile_oca` | **Not needed** | Enterprise Assets and Bank reconciliation | config |
| `auto_backup` | **Not needed** | Odoo Online runs backups itself | none |
| `auditlog` | Partly native | Field tracking on key models (Studio "track changes") + native accounting audit trail [VERIFY]. A full every-field log is not possible | Studio |
| `stock_inventory_discrepancy` (recount above threshold) | **Rebuild** | Studio threshold field (% and SAR) per product category + automation rule that blocks "Apply" on a count line when the stored `inventory_diff_quantity` breaks the threshold and no recount flag is set | small server action |
| `stock_inventory_justification` (variance reason) | **Rebuild** | Studio selection field on count lines (recording error, recipe error, over-portioning, spoilage, suspected theft) + rule: required before Apply when diff ≠ 0 | Studio + small rule |
| `stock_location_lockdown` (freeze during count) | **Rebuild, with care** | Studio "count in progress" flag on locations + rule blocking transfers in/out of a flagged location. Must exempt nothing and only run after closing, because it would also block POS sales from that location | server action + SOP |

Every rebuild follows rule 4: built and tested on staging, stored in `scripts/server_actions/` with a README and rollback note, approved before go-live.
