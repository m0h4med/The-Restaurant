# Risk register

Seeded from brief Part E on 2026-12-07. Likelihood and impact (H/M/L) are first estimates for review in Phase 2.

| ID | Risk | Likelihood | Impact | Mitigation | Owner | Phase | Status |
|---|---|---|---|---|---|---|---|
| R-01 | Old POS data lost when the seller's subscription ends | H | H | Export everything in Phase 1 | Finance Mgr | 1 | open |
| R-02 | Card or platform payouts still paid to the seller's account | H | H | Switch payouts in Phase 1; written agreement with the seller | Finance Mgr | 1 | open |
| R-03 | Seller's liabilities appear later (suppliers, staff EOS, fines) | M | H | Cut-off schedule; indemnities in the purchase agreement | Owner / Finance Mgr | 1, 3 | open |
| R-04 | Chef resists weighing; recipes not followed | H | M | Explain why; involve the chef; monthly portion audits | Rest. Mgr | 9 | open |
| R-05 | Recipe workshops take longer than planned | H | M | Start week 1; top sellers first; staged go-live (C5 Option B) | Finance Mgr | 9 | open |
| R-06 | Kit BoM deducts from the wrong location | M | M | Test in Sprint 3; vetted alternative | Claude Code | 9, 21 | open |
| R-07 | Edition or hosting does not support a needed feature | M | H | Decide at G2 with the module table | Finance Mgr | 4 | open |
| R-08 | Hardware not compatible with Odoo POS | M | M | Test real devices in Phase 4 | Claude Code | 4 | open |
| R-09 | Internet outage during service | M | M | Offline test, 4G backup, manual order pads | Rest. Mgr | 4, 22 | open |
| R-10 | ZATCA onboarding fails on go-live day | L | H | Sandbox and Simulation first; rehearsal | Finance Mgr | 6, 23 | open |
| R-11 | Staff turnover or low digital skills | H | M | Short guides in their language; trainer per shift; PIN roles | Rest. Mgr | 22 | open |
| R-12 | Cash theft or unrecorded sales | M | H | POS controls, daily reconciliation, surprise counts | Finance Mgr | 1, 14, 18 | open |
| R-13 | Supplier short weight or price inflation | M | M | Weigh at receiving; price lists and alerts | Storekeeper / Finance Mgr | 10 | open |
| R-14 | Licences expire or are not transferred | M | H | Compliance register with reminders | Rest. Mgr | 1, 17 | open |
| R-15 | Card settlements sit in the NeoLeap merchant account (not the company current account); funds or fees go unreconciled, or the account is not in the company's name | M | H | Treat NeoLeap as its own bank journal in Odoo; daily match POS card total ↔ NeoLeap statement ↔ transfer to company account; confirm account ownership in Phase 1 | Finance Mgr | 1, 14 | open |
| R-16 | One Odoo user for the restaurant: back-office actions cannot be traced to a person and ordering/receiving are not separated | H | M | POS employee PINs for all floor actions; exception reports reviewed by Finance; receiving sheets signed on paper; revisit user count in Phase 18 | Finance Mgr | 18 | open |
