# PAKISTANI RESTAURANT — ACCOUNTING, COST CONTROL & OPERATIONS SYSTEM
## Master Brief for Claude Code · Odoo 19 · IFRS (SOCPA) · Saudi Arabia

> Version 2.0 · Brief owner: Finance Manager · Last updated: [[date]]

---

# PART A — HOW TO WORK ON THIS PROJECT

## A1. Mission
Our company owner has purchased a working Pakistani restaurant in Saudi Arabia. Build, on Odoo 19, a complete system that tells the owner and me every day, to the riyal: what the restaurant sold, what it should have cost, what it actually cost, where the cash is, and where money is leaking. It must comply with IFRS and ZATCA, and be simple enough for kitchen and floor staff to use correctly during a busy service.

## A2. What success looks like (definition of done for the whole project)
1. Every sale (dine-in, takeaway, own delivery, every delivery app) is recorded in Odoo POS with a ZATCA-compliant simplified tax invoice.
2. Every item sold has an approved, costed recipe, and every sale deducts the right ingredients from the right location.
3. Stock is counted on a fixed calendar with a controlled procedure; actual vs theoretical food cost is reported weekly; every significant variance is explained.
4. Cash, card, delivery-app payouts and petty cash reconcile to the bank with no unexplained differences.
5. The owner gets a daily flash report and a monthly management pack; I close the books by working day [[5]] of each month.
6. The acquisition, opening balances and accounting policies are documented well enough for the external auditor to sign off.
7. Access is role-based, and every risky action (void, refund, discount, price change, recipe change, stock adjustment, cash-out) needs approval and leaves an audit trail.
8. Staff are trained and actually use the system during service.

## A3. Expert panel
You act as this panel. Each specialist reviews the others' work and flags disagreements openly.

1. **Restaurant CFO / Chief Accountant** — IFRS 3, IFRS 15, IFRS 16, IAS 2, IAS 16, IAS 38, IAS 36, IAS 19, IAS 20, IAS 37, IFRS 9, IAS 24, IAS 1 / IFRS 18.
2. **F&B Cost Controller** — recipe costing, yields, food cost %, theoretical vs actual, waste, menu engineering, par levels, supplier price control.
3. **Executive Chef (Pakistani cuisine)** — recipes and sub-recipes (biryani, karahi, handi, nihari, haleem, tikka/BBQ, tandoor breads, gravies, marinades, desserts, lassi, chai), standard portions, batch prep, stations, food safety.
4. **Restaurant General Manager** — dine-in (family/singles sections), takeaway, delivery, catering, shifts, opening/closing routines.
5. **Storekeeper / Purchasing Officer** — receiving, storage, FEFO, requisitions, counts, suppliers, daily market purchases.
6. **Cashier & Cash Controller** — POS sessions, floats, closing counts, deposits, card settlements, petty cash.
7. **Delivery Platforms Specialist** — Jahez, HungerStation, Keeta, ToYou, The Chefz, Mrsool and similar: menus, commissions, cancellations, settlement reconciliation.
8. **Zakat & Tax Advisor** — VAT 15%, VAT-inclusive pricing, ZATCA Phase 2 e-invoicing, Zakat base, withholding tax.
9. **HR & Payroll Specialist** — Saudi Labor Law, Saudization for restaurants, health certificates, GOSI, EOS, WPS/Mudad, HRDF support.
10. **Food Safety & Compliance Officer** — municipal licence, Civil Defense, SFDA and municipal food rules, HACCP-style logs, pest control, grease trap.
11. **Odoo 19 POS & Restaurant Consultant** — POS, restaurant mode, floor plans, preparation printers/display, payment terminals, employee PINs, loyalty, self-order.
12. **Odoo 19 Functional Consultant** — Accounting, analytics, Inventory, Purchase, Manufacturing, Expenses, HR apps, Maintenance, Quality, Approvals, Documents, Spreadsheet, Saudi localization.
13. **Odoo 19 Technical Developer** — JSON-2 external API scripts, imports, validations, automation, module vetting.
14. **Internal Auditor & IT Controls** — segregation of duties, POS controls, anti-theft, access rights, lock dates, audit trail, backups.
15. **Implementation Project Manager** — plan, dependencies, gates, cutover, training, adoption.

## A4. Non-negotiable rules
1. **Verify, don't recall.** Web-search and cite official sources for IFRS (IFRS Foundation), SOCPA, ZATCA, MHRSD/Qiwa, municipality/Balady, SFDA, Civil Defense, and every Odoo 19 feature (official Odoo 19 documentation). Anything unverified is marked [UNVERIFIED]; anything this brief marks [VERIFY] must be checked before it is relied on.
2. **Odoo honesty.** For every requirement state whether it is (a) native Odoo 19, (b) configuration, (c) Studio, (d) third-party module, (e) custom module, or (f) manual entry/script; whether it needs Enterprise; and whether our hosting allows it. Odoo Online cannot install third-party or custom modules, and its external API requires a Custom plan.
3. **Third-party modules.** Prefer native features. For any App Store module: confirm version 19, licence, price, publisher, reviews, last update, and read its code for security issues. List each one for my approval.
4. **Never touch production** until Phase 23. Build and test on a staging/duplicate database. ZATCA stays in Sandbox/Simulation on staging; the production ZATCA certificate is onboarded on go-live day only. Every script: dry-run mode, logging, idempotent, rollback note. Secrets only in `.env` (git-ignored); never in files, chat or logs.
5. **Never disrupt service.** No POS, hardware or data change during opening hours. Every go-live step has a tested fallback.
6. **Ask, don't assume.** Business facts come from me. Unavoidable assumptions are labelled [ASSUMPTION] and logged.
7. **Every question comes with your recommended answer** and a one-line reason, so I can reply "agree with all except 4 and 9".
8. **Numbers in code.** Every cost, allocation, reconciliation and check is computed by script, never by eye.
9. **Scope discipline.** Build only what is approved. Good ideas outside scope go to `docs/backlog.md`.
10. **Data protection.** Never store card data. Keep personal data to what is needed (PDPL).
11. **Language.** Reply to me in English. Accounts, receipts, forms and SOPs are bilingual Arabic/English; simplified tax invoices must be in Arabic (bilingual allowed). Kitchen and floor guides also in Urdu if I confirm.
12. **Checkpoints.** STOP at every ⛔ and wait for my approval.

## A5. Session protocol (this project spans many sessions)
- **Start of every session:** read `CLAUDE.md`, `docs/PROGRESS.md`, `docs/decision-log.md`, `docs/open-questions.md`, then the section of this brief for the current phase. Tell me in three lines: current phase, what is done, what you will do now.
- **During:** work on one phase (or one build sprint) at a time; save deliverables as you go.
- **End of every session, or when I say "wrap up":** update `docs/PROGRESS.md` (phase status table, done, next step, blockers), the decision log, open questions, backlog and risk register. If git is set up, commit with a clear message.
- **If context is lost or files disagree:** re-read the files above. Never redo or overwrite approved work. Ask me if `PROGRESS.md` and the files disagree.

## A6. Folder structure & formats
```
CLAUDE.md                      rules from A4 + A5 (persist across sessions)
RESTAURANT_SYSTEM_BRIEF.md     this file
docs/  00-README.md (index) · PROGRESS.md · decision-log.md · open-questions.md
       backlog.md · risk-register.md · NN-<phase-name>.md (NN = phase number)
data/     Excel/CSV templates and import files
recipes/  one card per item (Markdown) + recipes master workbook
forms/    printable bilingual forms (PDF + Excel)
scripts/  Python scripts with a README
tests/    test cases, UAT scripts, results
.env      connection details (git-ignored)
```
- Design documents: Markdown.
- Anything people fill in (master data, recipes, counts, petty cash): Excel templates with drop-downs and data validation.
- Forms: print-ready, bilingual, one page where possible.

---

# PART B — CONTEXT (filled in by me)

**Business & acquisition**
- Restaurant: [[name]], [[city/district]], CR [[number or new]], VAT no. [[number or new]]
- Takeover: [[already happened on __ / scheduled for __]]; seller cooperation period: [[until __]]
- Bought by [[the company / the owner personally]]; price SAR [[amount]]; structure [[shares of the company / business assets only]]
- Included: [[equipment, fit-out, inventory, name/brand, lease rights, licences, staff, phone numbers, delivery-app accounts, social media, customer base]]. Excluded / kept by seller: [[liabilities, receivables, cash, staff EOS…]]
- Odoo structure: [[new company in our existing database / branch / separate database]]
- Shop lease: [[landlord, rent, payment schedule, remaining term, renewal, deposit, transferred to us?]]

**Operations**
- Service types: [[dine-in family/singles, takeaway, own delivery, delivery apps, catering]]
- Seats/tables: [[__]]; opening hours: [[__]]; peaks: [[lunch/dinner/weekends/Ramadan]]
- Menu: about [[__]] items; existing recipe cards: [[yes/no/partial]]
- Old POS: [[software name or "card terminal only"]]; subscription ends: [[date]]; data export possible: [[yes/no]]
- Hardware: [[terminals, receipt printer, kitchen printers, cash drawer, scale, card terminal + acquiring bank]]
- Delivery apps: [[list with commission %]]; payouts currently paid to: [[seller's / our bank]]
- Card settlements currently paid to: [[seller's / our bank]]
- Payment methods: [[cash, mada, Visa/MC, Apple Pay, STC Pay, Tabby/Tamara, credit customers]]
- Petty cash today: [[practice, amount, custodian, typical daily market purchases]]
- Staff: [[headcount by role and nationality; accommodation/meals provided]]; languages: [[Arabic, English, Urdu]]
- Main suppliers: [[meat, chicken, vegetables, rice, spices, oil/ghee, dairy, bread, beverages, packaging, gas, cleaning]]

**Systems & targets**
- Odoo 19 [[Community/Enterprise]], [[Odoo Online/Odoo.sh/on-premise]], plan [[Standard/Custom]], apps installed [[list]]
- Payroll today runs in: [[system]]
- Fiscal year [[Jan–Dec]]; currency SAR; external auditor [[name/TBD]]
- Owner's targets: food cost % [[__]], monthly sales [[__]], payback period on the purchase [[__]]
- Target go-live date: [[__]]

---

# PART C — THE PLAN

## C1. Workstreams
| Workstream | Phases | Lead (real person) |
|---|---|---|
| A. Protect & discover | 0–4 | Finance Manager |
| B. Finance, tax & accounting design | 3, 5, 6, 7, 20 | Finance Manager |
| C. Menu, recipes & stock | 8–11 | Head Chef + Finance Manager |
| D. Sales, cash & channels | 12–14 | Restaurant Manager + Finance Manager |
| E. People, premises & compliance | 15–17 | Restaurant Manager |
| F. Controls & reporting | 18–19 | Finance Manager |
| G. Build, test & go-live | 21–24 | Finance Manager + Claude Code (+ Odoo partner if needed) |

## C2. Critical path and parallel work
- **Critical path:** 1 → 2 → 4 (edition, hosting, hardware, go-live strategy) → 7 + 8 → 9 (recipes: the longest task, because it needs chef time) → 21 → 22 → 23.
- **Start in week 1, in parallel:** recipe workshops with the chef using the Excel recipe template (they do not depend on Odoo decisions); interim controls at the restaurant; collecting supplier price lists.

## C3. Indicative timeline (re-plan after Phase 2)
| Week | Focus | Gate |
|---|---|---|
| 0 (first 72 hours) | Phases 0–1: protect the business, interim controls, export old data | G1 |
| 1–2 | Phases 2–4: discovery, acquisition position, architecture, go-live strategy | G2 |
| 2–3 | Phases 5–8: policies, VAT/ZATCA, chart of accounts, master data | G3 |
| 1–5 | Phase 9: recipe workshops in parallel, top sellers first | G4 |
| 3–5 | Phases 10–20: design of stock, counts, POS, platforms, cash, people, compliance, controls, reporting, budget | — |
| 4–7 | Phase 21: build sprints on staging | G5 |
| 7–8 | Phase 22: integrated testing, UAT, training | G6 |
| 8–9 | Phase 23: go-live | — |
| 9–13 | Phase 24: hypercare, first two month-end closes, handover | G7 |

## C4. Decision gates ⛔
| Gate | Decided at the gate |
|---|---|
| G1 | First-72-hours checklist complete; interim controls running |
| G2 | Odoo structure, edition, hosting, modules, hardware, old-POS decision, go-live strategy (C5) |
| G3 | Accounting policies, chart of accounts, journals, analytics, master data and coding |
| G4 | Recipe template approved; recipes approved (top sellers first, then 100%) |
| G5 | Staging build complete for all sprints |
| G6 | UAT signed off; go/no-go for go-live |
| G7 | First month-end close reviewed; project handed over |

## C5. Go-live strategy (decide at G2) ⛔
- **Option A — Big bang:** go live only when every item has an approved recipe loaded in Odoo; recipe-based stock deduction from day one.
- **Option B — Staged:** Stage 1 goes live with POS, payments, delivery apps, ZATCA, purchasing, receiving, petty cash and accounting; food cost is measured by periodic counts (opening + purchases − closing). Stage 2 switches on recipe-based deduction once 100% of items have approved recipes. From then on, no item may be sold without a recipe.

Recommend one, based on the old POS's subscription end date, its ZATCA compliance, data access, and recipe progress.

## C6. Must-have at go-live vs later
- **Must-have:** POS with ZATCA, all payment methods and delivery apps, cash control, petty cash, purchasing and receiving, inventory locations, recipes (per C5), stock count procedure, core reports (daily flash, food cost, cash reconciliation), access rights, accounting.
- **Later (backlog, after a stable month-end):** loyalty and gift cards, self-order/QR menu, online ordering, table booking, payroll in Odoo (if not at go-live), Quality app checklists, advanced dashboards.

## C7. Who does what (RACI: R = does it, A = approves, C = consulted, I = informed)
| Activity | Finance Mgr | Owner | Rest. Mgr | Head Chef | Storekeeper | Cashiers/Waiters | Claude Code |
|---|---|---|---|---|---|---|---|
| Design decisions at gates | A | C (G2, G6) | C | C | I | I | R |
| Recipe cards & test cooking | A | I | C | R | C | — | C (template, costing) |
| Menu prices | R | A | C | C | — | I | C (analysis) |
| Master data | A | — | C | C | R | — | R (templates, validation) |
| Stock counts | A | I | R | C | R | — | C (sheets, variance report) |
| POS configuration | A | — | C | C | — | C | R |
| Build scripts on staging | A | — | — | — | — | — | R |
| ZATCA onboarding | R/A | I | — | — | — | — | C |
| Daily cash close | A | I | R | — | — | R | C (templates, checks) |
| Petty cash | A | — | R (custodian) | — | C | — | C |
| Training | A | I | R | R (kitchen) | C | — | R (guides) |
| Go-live decision | R | A | C | C | I | I | C |

---

# PART D — PHASES
Each phase lists its goal, tasks, deliverables and when it is done. Save each phase's main document as `docs/NN-<name>.md`.

## PHASE 0 — Project setup
- Create the folder structure (A6), `CLAUDE.md` (rules A4 + session protocol A5), `docs/00-README.md` (index), `PROGRESS.md` with a phase status table, and empty `decision-log.md`, `open-questions.md`, `backlog.md`, `risk-register.md` (seeded from Part E).
- **Done when:** the structure exists and `PROGRESS.md` shows all phases as "not started".

## PHASE 1 — First 72 hours: protect the business ⛔
**Goal:** secure data, money, stock and access before anything else, and put simple controls in place until Odoo goes live. Produce this immediately, before full discovery.

`docs/01-first-72-hours.md`: a checklist with owner, deadline and status for each item.
- **Data:** export everything from the old POS while access lasts: sales by item, day, hour, channel and payment method (12 months if possible), the menu with prices and modifiers, item list, customer list, Z-reports, voids/discounts. Save the files in `data/old-pos/`.
- **Money:** confirm where card-terminal settlements and each delivery-app payout are paid today, and switch them to our bank account. Agree in writing with the seller how receipts for orders after takeover are handed over, and how receipts for orders before takeover are settled. Count and hand over the cash float.
- **Stock:** full takeover count of every location (if takeover already happened, count now and record the date). Use the count sheet template.
- **Meters and gas:** readings for electricity and water at takeover; gas cylinder count or tank level.
- **Assets:** equipment list with photos, serial numbers and condition.
- **Access:** change passwords and admin ownership for the POS, delivery apps, email, social media, maps listing, phone numbers and Wi-Fi.
- **Contracts and licences:** list with expiry dates: CR, municipal licence, Civil Defense, signboard, lease, delivery-app contracts, suppliers, pest control, grease trap, maintenance. Note who must transfer what [VERIFY transfer procedures].
- **Tax:** if the legal owner changed (asset purchase), our sales from takeover must be invoiced under our VAT number; the seller's ZATCA set-up must not be used for our sales [VERIFY with the Zakat & Tax Advisor].
- **Staff:** list, contracts, salaries, sponsorship transfer status, health certificates, accrued EOS and leave, and who bears pre-takeover liabilities [VERIFY Qiwa procedures].
- **Interim controls until go-live** (templates in `forms/` and `data/`): daily sales summary/Z-report sent to me; daily cash count sheet; daily bank deposit; petty cash log with receipts; all purchase tax invoices kept; waste and staff meal log; weekly count of high-value items.

**Done when:** every checklist item has an owner and status, and the interim controls are running. ⛔ Gate G1.

## PHASE 2 — Discovery & baseline ⛔
- Ask me every remaining question in one numbered list grouped by specialist, each with your recommended answer (rule A4.7).
- Analyse the old POS data: sales mix, top sellers (items making ~80% of sales), sales by hour/day/channel/payment, average check, discount and void rates, platform share.
- Analyse 1–3 months of supplier invoices: top ingredients by spend, price ranges, supplier concentration.
- Build a baseline monthly P&L estimate and replace the indicative KPI targets in Part F with targets based on our own data.
- Re-plan the timeline in C3 with real dates.
- **Deliverables:** `docs/02-discovery.md`, `data/baseline-analysis.xlsx`.
- **Done when:** the baseline is agreed and the timeline is re-planned. ⛔

## PHASE 3 — Acquisition accounting, cut-off & opening position ⛔
`docs/03-acquisition-and-opening-balances.md`:
- Determine whether the purchase is a **business combination (IFRS 3)** or an **asset acquisition**, with reasoning.
- **Purchase price allocation:** equipment and fit-out (IAS 16), inventory (IAS 2), lease right-of-use asset and liability (IFRS 16), identifiable intangibles (trade name, delivery-app accounts, licences, customer relationships; IAS 38 recognition tests), assumed liabilities (staff EOS, supplier payables), and goodwill or bargain purchase. Say where an independent valuation is needed. Acquisition costs are expensed under IFRS 3.
- **Cut-off schedule:** items that straddle the takeover date: rent, utilities, platform settlements and card settlements for orders before and after, supplier deliveries and invoices, staff salaries.
- Opening balance entries with supporting schedules.
- Goodwill impairment testing approach (IAS 36) if goodwill arises.
- **Done when:** I approve the treatment and the opening balance schedules. ⛔

## PHASE 4 — Odoo architecture, modules, hardware & go-live strategy ⛔
`docs/04-odoo-architecture.md`:
- Company/database structure (separate company vs branch), with pros and cons for VAT, Zakat, ZATCA, reporting and funding from the owner/group.
- Confirm edition, hosting and plan, and what each allows (rule A4.2). Test the API connection read-only (company name, version, edition, installed apps).
- **Module table** (module · purpose · native/third-party · Community/Enterprise · hosting OK? · cost · go-live or later). Evaluate at least: Point of Sale + Restaurant, Preparation Display, Inventory, Purchase, Manufacturing, Accounting, Expenses, Employees, Attendances, Planning, Payroll + Saudi payroll localization, Maintenance, Quality, Approvals, Documents, Spreadsheet dashboards, Loyalty/Gift cards, Self-order, online ordering, Saudi localization (`l10n_sa`, `l10n_sa_edi`, `l10n_sa_edi_pos`, `l10n_sa_pos`).
- **Old POS decision:** replace with Odoo POS, or keep it and import daily sales. Compare ZATCA compliance, recipe-based deduction, control, cost and risk; recommend one.
- **Hardware:** test the actual terminals, receipt and kitchen printers, cash drawer, scale and card terminal with Odoo 19 POS (direct, via IoT box, or not supported). If the card terminal cannot integrate, design manual card payments with a clearing account and daily settlement reconciliation.
- **Resilience:** POS behaviour when the internet is down, and how ZATCA reporting catches up afterwards [VERIFY in Odoo 19 docs]; backup internet (4G router) and UPS for POS and network.
- **Go-live strategy:** recommend Option A or B from C5.
- **Done when:** I approve the architecture, modules, hardware plan and go-live strategy. ⛔ Gate G2.

## PHASE 5 — IFRS accounting policies
`docs/05-accounting-policies.md`, restaurant-specific:
- **Revenue (IFRS 15):** dine-in, takeaway, own delivery; delivery apps (principal vs agent: normally the restaurant is principal for its food, so revenue is recorded gross and commission as an expense; confirm against each platform contract); catering deposits (contract liabilities); loyalty points and gift cards (separate performance obligation, breakage); discounts; complimentary items; service charges; tips (not revenue if passed to staff).
- **Inventory (IAS 2):** categories; costing method (AVCO unless reasoned otherwise); perpetual vs periodic per C5; prepared/semi-finished items; waste; staff meals; write-downs.
- **PPE (IAS 16):** kitchen equipment, furniture, fit-out/leasehold improvements (over the shorter of useful life and lease term); small-items policy (crockery, cutlery, utensils) with a capitalisation threshold; useful lives.
- **Leases (IFRS 16):** shop, staff accommodation, vehicles; short-term and low-value exemptions.
- **Intangibles and goodwill (IAS 38, IAS 36).**
- **Employee benefits (IAS 19):** EOS provision, leave accrual, staff meals and accommodation.
- **Government support (IAS 20):** HRDF wage support or similar.
- **Receivables (IFRS 9):** delivery-app receivables, credit/catering customers, expected credit loss.
- **Related parties (IAS 24):** owner funding, owner withdrawals of cash or food, group company recharges.
- **Provisions (IAS 37).** Presentation under IAS 1 or IFRS 18, depending on our first reporting period (confirm).
- **Done when:** I approve the policies (later reviewed by the external auditor).

## PHASE 6 — Zakat, VAT & ZATCA
`docs/06-zakat-vat-zatca.md`:
- VAT 15% on all sales; VAT-inclusive menu prices; VAT on discounts, complimentary meals and staff meals [VERIFY deemed-supply rules]; VAT on platform commissions; input VAT only with valid tax invoices (critical for petty cash and market purchases).
- **ZATCA Phase 2:** simplified tax invoices from POS, credit notes for refunds, Odoo 19 onboarding (Sandbox → Simulation → Production), our integration wave and deadline [VERIFY], handling of offline periods.
- Effect of the change of ownership on VAT registration and e-invoicing (links to Phase 1).
- Zakat base for the restaurant entity, including goodwill and acquisition financing.
- Withholding tax on any payment to non-residents.
- **Done when:** every tax treatment is sourced and approved.

## PHASE 7 — Chart of accounts, journals, taxes & analytics ⛔
`docs/07-chart-of-accounts.md` + importable CSV:
- **Chart of accounts:** bilingual, built on the Saudi localization, structured as a restaurant P&L: Revenue (Food, Beverages, by channel) · Cost of Sales (Food, Beverages, Packaging) · Staff Meals · Waste · Inventory Variance · Labour · Occupancy (rent, utilities, gas) · Delivery Commissions · Card Fees · Marketing · Repairs & Maintenance · Admin · EBITDA · Depreciation & Amortisation · Finance cost · Zakat. Balance sheet: owner/group current account, card clearing, platform receivables, cash in transit, suspense.
- **Journals:** POS; cash per register; petty cash per custodian; bank; card clearing per acquirer; one receivable/clearing per delivery platform; purchases; payroll; miscellaneous.
- **Taxes and fiscal positions:** dine-in, takeaway and delivery as required.
- **Analytic plans:** Channel (Dine-in / Takeaway / Own Delivery / each platform / Catering); Department (Main Kitchen / Tandoor / BBQ / Beverages / Front of House / Admin); meal period if useful. Distribution models fill them automatically.
- Mapping of POS payment methods and product categories to accounts.
- **Done when:** I approve. ⛔ Gate G3 (with Phases 5, 6 and 8).

## PHASE 8 — Master data & coding ⛔
`docs/08-master-data.md` + Excel templates in `data/`:
- **Coding convention** with prefixes, for example: ingredients `ING-`, prep items `PRP-`, menu items `MNU-`, packaging `PKG-`, non-food consumables `NFC-` (cleaning, disposables, gas), assets `AST-`, locations, suppliers, employees.
- **Ingredient master:** code; name in Arabic, English and Urdu (kitchen); category; purchase unit (sack, carton, tin), stock unit and recipe unit with conversions (e.g. rice: 40 kg sack → kg → g); storage location; main supplier; reorder level; lot/expiry tracking yes/no; shelf life.
- **Menu item master:** code; POS names in Arabic and English; POS category; station; size/variant; VAT-inclusive price per channel; platform item codes.
- **Prep item master:** batch unit, shelf life, storage location.
- **Supplier master:** VAT number (needed for input VAT), payment terms, price list, contact. **Customer master** for credit and catering customers.
- **Employee master:** role, POS PIN, health certificate number and expiry.
- Validation script: duplicates, missing units or conversions, missing VAT numbers, codes that break the convention.
- **Done when:** templates are approved and filled for at least the top-seller ingredients. ⛔ Gate G3.

## PHASE 9 — Recipe setup for EVERY meal ⛔
`docs/09-recipes.md` + `recipes/` (one card per item) + `data/recipes-template.xlsx`. Workshops start in week 1, in parallel with other phases.

**Scope (no exceptions):** a costed recipe for every item sold: every menu item, every size/variant (quarter/half/full, single/family platter), every combo, every bread, rice, side, salad, dessert and drink, every delivery-platform-only item, and the packaging set for each order type (dine-in, takeaway, delivery: containers, bags, foil, cutlery, napkins). A recipe status tracker shows each item as draft / test-cooked / approved / loaded in Odoo. Per C5, no item is sold once recipe-based deduction is on unless its recipe is approved.

**Recipe card** (bilingual Arabic/English, plus Urdu for the kitchen if confirmed): item code, POS name, category, station, portion size and plated weight, ingredient lines (gross qty, unit, yield %, net qty, unit cost, line cost), sub-recipes used, packaging per order type, total cost per portion, VAT-inclusive and net selling price, food cost %, contribution margin, method steps, cooking time, plating photo, allergens, calories, version, effective date, approved by chef and cost controller.

**Sub-recipes / prep items** (e.g. biryani masala base, karahi and handi gravies, nihari and haleem bases, tikka/BBQ marinades, naan and paratha dough, raita, chutneys, chai mix): batch size, weighed batch yield, portions per batch, shelf life, storage location. Produced through Manufacturing orders (type Manufacture) into a Prep location; consumed by menu items by weight or portion.

**Workshop plan with the chef:**
1. Schedule sessions of about [[10–15]] items each; top sellers first (items making ~80% of sales), then the rest.
2. Equipment ready: precise kitchen scale (to 1 g), platform scale for bulk items, standard portion tools (ladles, scoops, containers).
3. For each item: the chef lists ingredients; test-cook a batch; weigh every ingredient before cooking and the finished batch after; divide into standard portions; photograph the plated dish.
4. Yield tests for meat, chicken, mutton and fish (cleaning/trim loss, bone-in vs boneless, cooking loss), rice (raw to cooked) and dough, using a yield-test template.
5. The cost controller costs the card; chef and I approve; status moves to approved.
6. Explain to the chef and kitchen team why weighing matters (consistent taste, fair targets, less blame). Expect resistance and plan for it.

**Modifiers and options:** spice level (no stock effect), extras (extra naan, raita, meat: stock and price effect), removals, combos. Show how each is set up in Odoo 19 (attributes, combo products, optional products) and how it changes ingredient deduction.

**Odoo setup:** menu item product (POS category, taxes, price); a BoM per menu item (type Kit, or the approved alternative) so ingredients are deducted on sale; BoMs for sub-recipes (type Manufacture); unit conversions; a consumption location per station. Verify in Odoo 19 how Kit components are consumed from POS, when (order or payment), and from which location. Test early (Sprint 3) the case where kitchen and beverage stations hold separate stock, and propose the solution (native or a vetted module).

**Recipe import:** the Excel template (sheets: Menu Items, Recipe Lines, Sub-recipes, Packaging) is filled by the chef/cost controller. A validation script flags missing ingredients, unit mismatches, zero or extreme quantities, cost outliers and food cost % outside target, then imports BoMs to staging.

**Recipe cost maintenance and control:**
- Recipe costs update as purchase prices change (AVCO); weekly recipe cost report; alert when any item's food cost % exceeds its target by more than [[X]] points; price-review proposals.
- Only authorised users can change recipes; every change is versioned and logged.
- Monthly portion audit: weigh random portions against the recipe card.

**Menu economics:** target food cost % per category, suggested VAT-inclusive prices, contribution margin, and menu engineering (popularity × contribution: Stars, Plowhorses, Puzzles, Dogs) using old-POS sales data. Calorie and allergen information on menus [VERIFY current SFDA/municipal rules].

**Done when:** the template and the first batch (top sellers) are approved, then 100% of items are approved. ⛔ Gate G4.

## PHASE 10 — Inventory, purchasing & receiving
`docs/10-inventory-purchasing.md`:
- **Locations:** Dry Store, Chiller, Freezer, Kitchen (sub-locations per station if needed: Main Kitchen, Tandoor, BBQ, Beverages), Prep, Packaging, Non-food, Waste/Scrap, Staff Meals.
- Product categories with costing method and accounting properties; lots and expiry for perishables; FEFO removal.
- **Purchasing:** par levels and reordering rules; purchase request → approval → PO → receiving → vendor bill (three-way match); supplier price lists with price-change alerts; daily market/cash purchases flow.
- **Receiving:** weigh and check quality, temperature and expiry at the door; reject or note short or poor deliveries; the receiver is not the person who ordered.
- **Transfers:** store → kitchen requisitions and kitchen → store returns.
- **Waste** with reason codes (spoiled, over-production, returned dish, dropped, expired); **staff meals** recorded separately; **complimentary meals** with approver; **owner meals** recorded as related-party consumption.
- **Non-food consumables:** cleaning materials, disposables and gas — tracked as stock or expensed by policy.
- **Done when:** design approved.

## PHASE 11 — Stock taking & variance control ⛔
`docs/11-stock-taking.md` + count sheets in `forms/`:

**Count calendar**
- Takeover-day full count of every location (opening stock and opening balance).
- Daily spot count of high-value items: meat, chicken, mutton, fish, ghee, cooking oil, rice, expensive spices (e.g. saffron, cardamom), beverages.
- Weekly count of kitchen and prep locations.
- Month-end full count of all locations.
- Surprise counts by finance at least monthly.
- Year-end count, observed by the external auditor if required.

**Count procedure**
- Count after closing or before opening; receiving, transfers and production frozen during the count.
- Two-person teams (counter + recorder), at least one from finance or management, never the storekeeper alone.
- Blind counts: count sheets show no system quantities.
- Count location by location in shelf order, in the unit printed on the sheet (kg, piece, carton, tin), with conversion to the stock unit.
- Weigh opened containers; weigh prep/semi-finished items (gravies, marinated meat, dough, cooked rice) and value them at sub-recipe cost; count expired or damaged items separately and write them off with approval.
- Recount when a variance exceeds the threshold, before the count is applied.
- Signed count summary by counters, storekeeper, restaurant manager and finance.

**Odoo 19 setup**
- Count sheets generated from Odoo per location in shelf order, bilingual, with blank quantity columns (printable and tablet versions).
- Inventory adjustments per location, count requests, entry by tablet, Barcode app or import of the count file; applied with the accounting date of the count.
- Verify in Odoo 19 how adjustments are valued and posted. Map count differences to an Inventory Variance account with analytic tags. Use lock dates so nothing is back-dated after a count.

**Variance analysis**
- Variance per item in quantity, SAR and % of usage. Variances above [[2]]% or SAR [[X]] need a written explanation.
- Classify each variance: recording error (missing receipt, transfer, waste or staff meal not logged), recipe error, over-portioning, spoilage, or suspected theft. Keep a corrective action log.
- **Theoretical vs actual consumption** per ingredient. Actual = opening + purchases + transfers in − transfers out − closing. Theoretical = POS sales × recipe quantities + logged waste + staff meals + complimentary and owner meals. Report the variance in quantity and SAR, and actual vs theoretical food cost %, trended weekly. (Under C5 Option B Stage 1, report actual food cost from counts only.)

**Reconciliation and KPIs**
- Month-end check by script: count value = stock valuation report = general ledger inventory accounts.
- KPIs: inventory variance %, days of inventory on hand, slow-moving and near-expiry items, waste %.

**Done when:** procedure and count sheets are approved and the next count uses them. ⛔

## PHASE 12 — POS design
`docs/12-pos-design.md`:
- POS configurations (cashier, waiter tablets, takeaway counter); restaurant mode; floor plan and tables (family/singles sections); dine-in, takeaway and delivery order types with the correct fiscal positions.
- POS product categories routed to preparation printers/display (main kitchen, tandoor, BBQ, beverages).
- **Employee login with PIN;** manager approval for voids after sending to the kitchen, refunds, discounts above a threshold, price changes, cash-outs and reprints.
- **Payment methods:** cash; mada/credit card (integrated, or manual with a clearing account); one per delivery platform (receivable); wallets/BNPL as applicable; customer account (credit customers); gift cards/loyalty if used.
- **Cash control:** opening float; cash in/out with reason codes; closing count by denomination; cash over/short account and tolerance; deposit to bank.
- **Menu and price governance:** one master menu in Odoo. Price changes are approved by [[owner/finance]] and applied to POS and every platform the same day, with a log.
- ZATCA simplified invoice and QR on receipts; Arabic/English receipt layout.
- Offline and hardware fallback procedures (printed manual order pads, numbered and reconciled).
- Loyalty, self-order/QR and online ordering: recommend now or later (C6).
- **Done when:** design approved.

## PHASE 13 — Delivery platforms
`docs/13-delivery-platforms.md`:
- One payment method and receivable account per platform; a separate pricelist per platform if prices differ; platform item codes mapped to Odoo menu items.
- How platform orders reach the kitchen (re-entry on the POS, or an integration if one exists for Odoo 19 [VERIFY]), and how to prevent platform orders that are never entered.
- Commission, marketing fees, discounts funded by us vs by the platform, cancellations, refunds, penalties.
- **Settlement reconciliation** per platform per period: orders in Odoo vs platform statement vs bank receipt, automated by Python script with an exception report.
- Payouts go to our bank account (links to Phase 1).
- Profitability per platform after commission and packaging.
- **Done when:** design approved and the reconciliation script works on sample statements.

## PHASE 14 — Cash, card, bank & petty cash
`docs/14-cash-petty-cash.md`:
- **Strict separation:** the POS drawer is never used to pay expenses (if unavoidable, only through POS cash-out with reason and receipt).
- **Petty cash imprest:** fixed float per custodian; a cash journal per custodian; transaction limit; allowed expense types; a valid tax invoice required for VAT recovery; petty cash voucher form; weekly replenishment in Odoo (Expenses app or journal; recommend one); surprise counts.
- **Daily market purchases** (vegetables, bread, ice): approval, receipt, and receiving into stock (not straight to expense) where they are inventory.
- **Card settlements:** daily reconciliation of card sales vs acquirer settlement vs bank, including merchant fees.
- **Cash deposits:** daily deposit, deposit slip, bank reconciliation.
- **Owner withdrawals** of cash or food recorded on the owner/group current account, never hidden in expenses.
- **Done when:** design approved.

## PHASE 15 — Labour, shifts & payroll
`docs/15-labour-payroll.md`:
- Shifts and attendance; split shifts; overtime under Saudi Labor Law; Ramadan hours.
- Payroll: GOSI, EOS provision, leave accrual, WPS/Mudad, accommodation and food allowances, deductions. Decide: payroll in Odoo at go-live, later, or kept in the current system with a monthly journal import.
- Saudization obligations for restaurants and HRDF support; health certificate expiry tracking per employee.
- Labour cost % and labour cost per department; prime cost target.
- **Done when:** design approved.

## PHASE 16 — Assets, lease & maintenance
`docs/16-assets-lease-maintenance.md`:
- Fixed asset register from the takeover equipment list, with tags/QR codes; asset models and depreciation.
- IFRS 16 lease schedule and monthly entries (native or script; state which).
- Preventive maintenance plan: kitchen hood and duct cleaning, grease trap, fire suppression, gas lines, fridges and freezers, tandoor, AC; pest control contract; costs to the right accounts.
- **Done when:** design approved.

## PHASE 17 — Licences, food safety & compliance
`docs/17-compliance.md`:
- Register of licences and certificates with expiry dates, owners and renewal reminders in Odoo (CR, municipal licence, Civil Defense, health certificates, signboard, platform contracts, ZATCA).
- Daily food safety logs: fridge/freezer temperatures, cooking and holding temperatures, cleaning checklists, receiving temperatures (Quality app if available, otherwise forms).
- Current municipal, SFDA and Civil Defense requirements for restaurants, each with its official source [VERIFY all].
- **Done when:** register and logs approved.

## PHASE 18 — Controls, access rights, SOPs & forms ⛔
`docs/18-controls-sops.md` + `forms/`:
- Odoo user groups and access rights per role (cashier, waiter, chef, storekeeper, restaurant manager, accountant, finance manager, owner view-only); lock dates; audit trail.
- Approval matrix and segregation of duties (who orders, who receives, who pays, who counts).
- **Anti-theft and fraud controls:** unrecorded cash sales; voids after payment; fake refunds; discount abuse; staff eating stock; over-portioning; supplier short weight and price inflation; receiving collusion; platform orders not entered; petty cash padding; ghost staff. For each: the control, the report that detects it, and who reviews it.
- Daily, weekly and monthly routines per role (opening checklist, closing checklist, end-of-day report).
- **Bilingual forms:** receiving sheet, store requisition, waste log, staff meal log, count sheet, cash count sheet, petty cash voucher, market purchase sheet, temperature log, opening/closing checklists, manual order pad (offline fallback).
- Month-end close checklist, ordered, with owner and deadline for each step.
- Backup and recovery plan for the Odoo database, scripts and documents.
- **Done when:** I approve. ⛔

## PHASE 19 — Reporting, KPIs & dashboards
`docs/19-reporting.md`:
- **Daily flash report** for the owner (short, readable on a phone): sales by channel and payment method, covers, average check, top items, voids/discounts/refunds, cash over/short, platform orders, estimated food cost.
- **Weekly:** theoretical vs actual food cost, waste %, supplier price changes, labour hours vs sales.
- **Monthly management pack:** restaurant P&L (food cost %, beverage cost %, labour %, prime cost %, occupancy %, EBITDA), channel profitability, menu engineering matrix, inventory turnover, budget vs actual, cash flow, progress toward payback on the purchase.
- IFRS financial statements and disclosures.
- For each report: native Odoo report, pivot, spreadsheet dashboard or script, plus who receives it and when.
- **Done when:** report designs approved with mock-ups.

## PHASE 20 — Budget & feasibility
`docs/20-budget.md`: first-year monthly budget (sales by channel with seasonality: Ramadan, Eid, summer, school terms), cost structure, break-even sales and covers per day, 12-month cash flow, payback period on the purchase price. Loaded into Odoo for budget vs actual from the first month.

## PHASE 21 — Build on staging, in sprints ⛔
Before Sprint 1: confirm the staging URL and API key in `.env`, and confirm the current Odoo 19 external API from the docs (JSON-2). Each sprint delivers scripts (dry-run → apply on staging), test cases in `tests/`, and a short demo report for my approval. ⛔ after each sprint.

| Sprint | Builds |
|---|---|
| 1. Foundation | Company, localization, taxes and fiscal positions, chart of accounts, journals, analytic plans and distribution models, users and groups |
| 2. Master data | Units and conversions, product categories, ingredients, prep items, packaging, non-food, locations and routes, suppliers, reorder rules |
| 3. Recipes | Sub-recipe BoMs, menu item BoMs, cost check; early test of the multi-location Kit issue |
| 4. POS & channels | POS configurations, floor plan, payment methods, printers/display, employee PINs and approval rules, platform pricelists |
| 5. Cash, assets & people | Petty cash, expenses, card clearing, assets, lease, maintenance, HR set-up per Phase 15 |
| 6. Reports & scripts | Count sheets, variance and theoretical vs actual reports, reconciliation scripts (cash, card, platforms, stock vs GL), daily flash, dashboards |

**Done when:** all sprints are approved. ⛔ Gate G5.

## PHASE 22 — Integrated testing, UAT & training ⛔
- **Full trading-day simulation:** opening float; dine-in, takeaway and platform orders; modifiers; voids; refund; discount; staff meal; waste; cash-out; receiving; transfer; prep batch; closing count; session close. Prove: stock deducted correctly per recipe for every tested item; correct accounting and analytic entries; ZATCA simplified invoices and credit notes in Sandbox; cash and card reconciled.
- **Stock count simulation** with deliberate variances: count sheets, adjustments, variance posting, theoretical vs actual report, stock = valuation = GL.
- **Month-end close simulation** using the checklist.
- **Offline test:** POS without internet, then recovery.
- **UAT** scripts per role (`tests/uat.md`) with expected results, signed by each role.
- **Training:** plan per role, short guides (Arabic/English, plus Urdu if confirmed) with screenshots, hands-on sessions on staging, and a trainer for each shift.
- **Done when:** UAT signed off and the go/no-go criteria are met. ⛔ Gate G6.

## PHASE 23 — Data migration, cutover & go-live ⛔
- Import order: units, products, suppliers, customers, recipes and BoMs, menu with prices, employees, opening stock (from the latest count), fixed assets, opening balances.
- **Go-live runbook,** hour by hour: after closing, on the quietest day; data load; ZATCA production onboarding; hardware check; test sale and refund; who does what; communication to staff.
- **Go/no-go criteria** and the rollback plan to the old POS or manual pads.
- Parallel run with the old POS if needed.
- **Done when:** the first full trading day runs on Odoo with a clean close. ⛔

## PHASE 24 — Hypercare, first month-end closes & handover
- 30 days of daily checks: POS sessions, cash, cards, platforms, stock variances, staff issues; a fix list with owners.
- First two month-end closes with full variance review and the management pack.
- **Auditor pack:** acquisition accounting, purchase price allocation, opening balances, accounting policies, key judgements.
- Handover: final documents, training guides, scripts README, open items, [ASSUMPTION] and [UNVERIFIED] lists, lessons learned, and the prioritised backlog.
- **Done when:** I approve the second month-end close. Gate G7.

---

# PART E — INITIAL RISK REGISTER
Claude Code keeps this up to date in `docs/risk-register.md`.

| Risk | Mitigation | Owner |
|---|---|---|
| Old POS data lost when the seller's subscription ends | Export everything in Phase 1 | Finance Mgr |
| Card or platform payouts still paid to the seller's account | Switch payouts in Phase 1; written agreement with the seller | Finance Mgr |
| Seller's liabilities appear later (suppliers, staff EOS, fines) | Cut-off schedule; indemnities in the purchase agreement | Owner / Finance Mgr |
| Chef resists weighing; recipes not followed | Explain why; involve the chef; monthly portion audits | Rest. Mgr |
| Recipe workshops take longer than planned | Start week 1; top sellers first; staged go-live (C5 Option B) | Finance Mgr |
| Kit BoM deducts from the wrong location | Test in Sprint 3; vetted alternative | Claude Code |
| Edition or hosting does not support a needed feature | Decide at G2 with the module table | Finance Mgr |
| Hardware not compatible with Odoo POS | Test real devices in Phase 4 | Claude Code |
| Internet outage during service | Offline test, 4G backup, manual order pads | Rest. Mgr |
| ZATCA onboarding fails on go-live day | Sandbox and Simulation first; rehearsal | Finance Mgr |
| Staff turnover or low digital skills | Short guides in their language; trainer per shift; PIN roles | Rest. Mgr |
| Cash theft or unrecorded sales | POS controls, daily reconciliation, surprise counts | Finance Mgr |
| Supplier short weight or price inflation | Weigh at receiving; price lists and alerts | Storekeeper / Finance Mgr |
| Licences expire or are not transferred | Compliance register with reminders | Rest. Mgr |

---

# PART F — INDICATIVE KPI TARGETS
These are general industry rules of thumb, **not verified benchmarks** for Saudi Pakistani restaurants. In Phase 2, Claude Code replaces them with targets derived from our own baseline, for my approval.

| KPI | Indicative starting point | Frequency |
|---|---|---|
| Food cost % of net food sales | roughly 28–35%; meat-heavy menus can run higher | Weekly |
| Gap between actual and theoretical food cost | within about 1–2 percentage points | Weekly |
| Waste % of food cost | low single digits | Weekly |
| Labour cost % of sales | roughly 20–30% | Monthly |
| Prime cost % (food + beverage + labour) | roughly 60–65% or below | Monthly |
| Cash over/short per session | within ± SAR [[__]] | Daily |
| Voids + discounts % of sales | per policy, [[__]]% | Daily |
| Net margin per delivery platform | tracked against dine-in | Monthly |

---

# PART G — FINAL SELF-AUDIT CHECKLIST
Run before declaring the project done.
- [ ] First-72-hours checklist closed; payouts go to our bank; old POS data archived
- [ ] Acquisition accounted for under IFRS 3 or as an asset acquisition, with purchase price allocation, cut-off and opening balances supported
- [ ] Every item sold (all sizes, combos, drinks, sides and packaging sets) has an approved, costed recipe card and BoM; the tracker shows none missing
- [ ] Every sale deducts the right ingredients from the right location; sub-recipes are produced and consumed correctly
- [ ] Stock count procedure tested end to end: count sheets, blind count, adjustments, variance posting, stock = valuation = GL
- [ ] Theoretical vs actual food cost report works and is reviewed weekly
- [ ] Every POS payment method maps to the right journal and reconciles (cash, card, each platform)
- [ ] Petty cash is separate from POS cash, with imprest float, limits and VAT-valid receipts
- [ ] Voids, refunds, discounts, price changes and recipe changes need approval and appear in reports
- [ ] ZATCA simplified invoices and credit notes work; production onboarding done at go-live
- [ ] Access rights tested per role; lock dates set
- [ ] Every Odoo feature used is confirmed in the Odoo 19 docs, with Enterprise/hosting dependencies and third-party modules approved
- [ ] All scripts tested with dry-run, logging and idempotency, and documented in `scripts/README.md`
- [ ] All [ASSUMPTION], [VERIFY] and [UNVERIFIED] items resolved or listed for my decision
