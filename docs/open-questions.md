# Open questions

Each question has a recommended answer and a one-line reason (CLAUDE.md rule 7). Reply by number, e.g. "agree with all except 3".

| # | Specialist | Question | Recommended answer | Reason | Status | Answer |
|---|---|---|---|---|---|---|
| 1 | Cash Controller | The card terminal is a **NeoLeap** device (Al Rajhi app) and settles to the NeoLeap merchant account, not straight to the company current account. Whose name is the NeoLeap merchant account in (company, owner, or the seller)? | It must be in the company's name with our CR and VAT number; if not, switch it in the first 72 hours. | Card money landing in anyone else's account is risk R-02. | answered | Company name (Finance Manager, 2026-12-07) |
| 2 | Cash Controller | How and when does money move from NeoLeap to the company current account (automatic daily sweep, manual transfer)? Can we download a NeoLeap settlement statement (CSV/Excel) with fees per transaction? | Ask for daily automatic transfer and a downloadable statement. | Needed for the daily POS ↔ NeoLeap ↔ bank match. | answered | NeoLeap can be linked to the company bank account: transfers then free; unlinked costs SAR 5 per transfer. Recommendation: link it. Statement with per-transaction fees can be downloaded (confirmed). |
| 3 | Odoo Functional | With one Odoo user for the restaurant, who uses it (restaurant manager or storekeeper)? | Restaurant manager; storekeeper works through POS PIN and paper receiving sheets entered by the manager. | One login cannot separate ordering from receiving, so Finance review covers that gap. | open | |
| _(the full Phase 2 question list will be added here)_ | | | | | | |

## Assumptions in force
Label: `[ASSUMPTION]`. Each must be confirmed or replaced.

| # | Assumption | Phase | Status |
|---|---|---|---|
| _(none yet)_ | | | |
