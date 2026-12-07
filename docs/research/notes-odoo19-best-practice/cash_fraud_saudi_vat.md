# Cash handling, anti-fraud controls and Saudi VAT/ZATCA rules for a restaurant in Saudi Arabia (as of December 2026)

Scope note: 18 web lookups were made. Primary sources fetched: ZATCA guidelines (Tax Invoicing and Records; Input Tax Deduction, 3rd ed. May 2026; Retail Sector; Electronic Commerce; E-Invoicing Detailed Guideline), the 2026 ACFE Report to the Nations, the EY restaurant loss-prevention brochure, an Al Rajhi Bank POS fee schedule, and Gulf News reporting of the Ministry of Commerce e-payment mandate. Generic cash-room practice (blind counts, safe drops and so on) was **not** backed by a fetched primary source in this pass. Those items are marked [UNVERIFIED] or listed as inferences.

## 1. POS cash handling (float, one cashier per drawer, blind counts, over/short, safe drops, deposits, segregation)

### Takeaway
Our sources do not prescribe the mechanics of cash-room practice. They do show that the strongest documented fraud deterrents are surprise counts, management review and proactive data monitoring. Each roughly halves median loss and detection time. A restaurant's cash routine should therefore be built around independent, unannounced and data-driven checks rather than trust.

### Cited Findings
- Surprise audits are linked to about 50% lower median loss ($74,000 vs $149,000) and about 50% faster detection (8 vs 16 months). Only 44% of organisations use them. — [ACFE 2026 Report to the Nations](https://mn.gov/mmb-stat/documents/internal-control/fraud-awareness-week/2026-ACFE-report-to-the-nations.pdf)
- Management review is linked to about 55% lower loss and 44% faster detection (10 vs 18 months). Proactive data monitoring is linked to about 53% lower loss and 44% faster detection (9 vs 16 months). — [ACFE 2026](https://mn.gov/mmb-stat/documents/internal-control/fraud-awareness-week/2026-ACFE-report-to-the-nations.pdf)
- Lack of internal controls was the primary weakness in 33% of cases, and override of existing controls in 19%. Together with lack of management review, these account for about 70% of cases. — [ACFE 2026](https://mn.gov/mmb-stat/documents/internal-control/fraud-awareness-week/2026-ACFE-report-to-the-nations.pdf)
- Cash schemes run about 12 months before detection: skimming median loss $45,000 (9% of cases), cash larceny $45,000 (8%), register disbursements $14,000 (3%). — [ACFE 2026](https://mn.gov/mmb-stat/documents/internal-control/fraud-awareness-week/2026-ACFE-report-to-the-nations.pdf)
- Tips are the top detection method at 43%, about three times internal audit (15%). Employees provide 55% of tips. This supports an anonymous whistle-blowing channel. — [ACFE 2026](https://mn.gov/mmb-stat/documents/internal-control/fraud-awareness-week/2026-ACFE-report-to-the-nations.pdf)
- EY recommends manager approval for high-risk POS transaction types and in-store video linked to case management. — [EY Loss Prevention Services for Restaurants](https://www.ey.com/content/dam/ey-unified-site/ey-com/en-gl/services/assurance/documents/ey-loss-prevention-services-for-restaurants.pdf)
- Since 2020, cafes and restaurants must offer electronic payment, so cash is only one of several tenders to reconcile (see section 7). — [Gulf News, July 2020](https://gulfnews.com/world/gulf/saudi/saudi-arabia-makes-electronic-payment-mandatory-at-cafes-and-restaurants-1.72885457)

### Inferences
- Standard practice [UNVERIFIED: no primary source fetched]:
  - **Float and accountability:** a fixed opening float counted and signed by both cashier and manager. One cashier per drawer per shift, with a unique POS login and no shared PINs.
  - **Blind close:** the cashier counts by denomination and enters the amount without seeing the expected figure. A manager then compares counted and expected amounts in the POS closing.
  - **Over/short:** a small tolerance (house policy, for example SAR 5–10 per shift). Variances are posted to a Cash Over/Short account and logged per cashier. A repeated or large variance escalates to the Finance Manager.
  - **Safe drops:** made when the drawer exceeds a ceiling, recorded in the POS as cash-out to the safe with two signatures.
  - **Deposits:** daily bank deposit of the full takings less the float. The deposit slip or cash-in-transit (CIT) receipt is matched to the POS Z-total by script.
  - **Segregation of duties:** the person who counts cash is not the person who records the deposit or reconciles the bank.
- Odoo 19 POS natively supports the main pieces: opening cash control, closing count with a difference posted to a profit/loss account, cash in/out movements, and per-employee login (Odoo docs). Whether the cashier can be stopped from seeing the expected amount on close (a true blind count) needs checking in Odoo 19 [UNVERIFIED].

### Gaps
- No primary source fetched for specific over/short tolerances, safe-drop ceilings or CIT practice in KSA (for example, SAMA-licensed CIT companies). Recommend checking a hospitality internal audit manual or Big Four restaurant controls checklist.
- Not checked: whether any SAMA or Ministry of Commerce rule caps cash amounts per retail transaction. None was found in this pass.

## 2. Card payments: reconciliation, merchant fees (mada vs Visa/MC), chargebacks

### Takeaway
Saudi acquirers charge much less for mada debit than for credit cards. In Al Rajhi's published schedule, mada is about 0.7–0.8% with a cap, "eating places and restaurants" credit is 1.90%, and international cards are 2.5% + SAR 0.10. Fees are netted or charged by the acquirer, so card income must be reconciled through four points: POS tender total, terminal batch, acquirer settlement report, and bank credit, with fees booked by card type.

### Cited Findings
- Al Rajhi Bank POS fee schedule:
  - mada debit is 0.80%, capped at "160" (unit not stated, presumably SAR). The footnote gives 0.70% for transactions of SAR 100 or less.
  - Domestic credit cards: 1.25% + SAR 0.15 for quick-service restaurants, and 1.90% for "eating places and restaurants". The general category is 2.50%.
  - International credit cards: 2.5% + SAR 0.10.
  - A low-transaction fee applies to devices with monthly sales under SAR 15K; the amount is not stated.
  - No effective date is shown. — [Al Rajhi Bank, Reprice Debit and Credit for POS](https://www.alrajhibank.com.sa/-/media/Project/AlrajhiPWS/Shared/Home/Business/Products/Reprice-Debit-and-Credit-for-POS-1.pdf)
- SAMA has issued a guide reducing banking and payment service fees, reported by Saudi Gazette. The article could not be fetched, so its merchant-fee content is unconfirmed. — [Saudi Gazette (not fetched)](https://saudigazette.com.sa/article/657623/SAUDI-ARABIA/SAMA-cuts-banking-and-payment-service-fees-under-new-guide)
- EY lists "tip padding" as a known scheme: card tips keyed by hand into the POS and skimmed in small amounts. — [EY](https://www.ey.com/content/dam/ey-unified-site/ey-com/en-gl/services/assurance/documents/ey-loss-prevention-services-for-restaurants.pdf)

### Inferences
- **Daily reconciliation steps (script, per CLAUDE.md rule 8):**
  - (a) POS card tender by terminal = terminal end-of-day batch.
  - (b) Batch = acquirer settlement file (gross, fee, net, per card scheme).
  - (c) Net = bank credit, usually T+1 [UNVERIFIED: confirm with the restaurant's acquirer].
  - (d) Fee % per scheme = contracted rate.
- Because the fee spread is about 0.8% vs 1.9–2.5%, the card-type mix matters. Odoo payment methods could be split into mada / Visa-MC / international / Apple Pay if the terminal reports card type [ASSUMPTION; check against the terminal integration].
- Chargebacks are rare for card-present restaurant sales. They should still go to a suspense account with a log until resolved [UNVERIFIED: no source fetched].
- Merchant fees charged by a Saudi bank carry 15% VAT, recoverable with a valid tax invoice from the acquirer [UNVERIFIED: whether each acquirer issues monthly tax invoices for fees].

### Gaps
- Current SAMA-mandated mada merchant fee caps, and whether the 0.8%/SAR 160 cap is still current in 2026, are unconfirmed.
- Not checked: Saudi Payments (mada scheme operator) chargeback rules and timelines.

## 3. Delivery platforms (Jahez, HungerStation, Keeta, ToYou, The Chefz)

### Takeaway
Public data on commissions and settlement cycles is thin and mostly from secondary blogs. Jahez is reported at 15–25% commission (as low as 10% for high-volume chains), plus marketing fees, onboarding fees and penalties for restaurant-caused cancellations. ZATCA's position is clear: where the app only connects the restaurant to customers, the restaurant is the supplier of the food. It must invoice and account for output VAT on the full order value, and the app's commission is a separate standard-rated service.

### Cited Findings
- Jahez commission is 15–25% per order, negotiable "as low as 10%" for high-volume or chain restaurants. A flat monthly fee is occasionally used instead. Extra charges include marketing/promotional fees, a one-time setup fee, cancellation penalties for restaurant-caused cancellations, and peak/geographic adjustments. The source is a third-party blog, not Jahez terms. The payout cycle is not stated. — [Menuviel blog (secondary)](https://blog.menuviel.com/jahez-fees-and-commissions-for-restaurants/)
- The same source gives no figures for HungerStation or ToYou and does not mention Keeta or The Chefz. — [Menuviel](https://blog.menuviel.com/jahez-fees-and-commissions-for-restaurants/)
- ZATCA e-commerce guideline, section 4.4 "Applications Delivery Food":
  - Under the "restaurant connectivity" model, the app is not the principal. The restaurant keeps menu and prices and invoices the customer, and the app reports only its fee.
  - Under the "driver connectivity" model, the app is principal for the delivery consideration.
  - If the app buys and resells the food, it is principal and taxes its margin. — [ZATCA Guideline on Electronic Commerce](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-on-Electronic-Commerce-under-VAT-Provisions.pdf)
- Where a platform is a declared agent, its commission is a separate agency service at the standard rate. A declared agent may issue the principal's invoice, showing the principal's details, but the principal stays liable for output tax. — [ZATCA e-commerce guideline, 4.1.1–4.1.4](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-on-Electronic-Commerce-under-VAT-Provisions.pdf)
- EY flags under-reporting of delivery orders where third-party apps are not integrated with the POS. Its estimate is that 15–20% of franchisees under-report sales by at least 15%. — [EY](https://www.ey.com/content/dam/ey-unified-site/ey-com/en-gl/services/assurance/documents/ey-loss-prevention-services-for-restaurants.pdf)

### Inferences
- **VAT:** output VAT is due on the gross customer price of every platform order, not on the net payout. Commission is booked gross as an expense, and its 15% VAT is reclaimed only with the platform's Arabic tax invoice that shows its VAT number.
- **Three-way match by script for each platform and period:**
  - (a) Order IDs and gross values in POS (Odoo POS order-type/pricelist per platform)
  - (b) Platform statement (orders, cancellations, refunds, commission, marketing, penalties, net)
  - (c) Bank credit
  - Any platform order not found in POS is a red flag: an unrecorded sale, or potentially cash-on-delivery taken by staff.
- Use a separate receivable account per platform so that unsettled balances age visibly.
- Cancellations and penalties: tag each cancelled order with its reason (restaurant / customer / rider), because restaurant-caused cancellations attract penalties [the penalty basis is from a secondary source only].

### Gaps
- No primary platform terms found for HungerStation, Keeta, ToYou or The Chefz commissions, settlement frequency (weekly/bi-weekly) or statement format. Merchant contracts are not public. **Ask the Finance Manager for the actual contracts and a sample statement from each platform.**
- Not checked: whether platforms issue the restaurant's simplified invoice to the customer on its behalf (declared-agent self-billing), or whether the restaurant's own POS must issue and report it to ZATCA. This affects Phase 2 reporting counts.

## 4. Petty cash imprest system

### Takeaway
VAT rules shape petty cash design. Input VAT on petty-cash and market purchases is recoverable only with a valid tax invoice, or a correctly issued simplified invoice, that carries the supplier's name, address, VAT number and Arabic details. Manual invoices issued during an e-invoicing device failure do not qualify. Cash purchases from unregistered market vendors carry no recoverable VAT.

### Cited Findings
- A simplified invoice issued correctly under the Implementing Regulations can serve as alternative evidence for deducting input tax. Other documents are accepted only at ZATCA's discretion, and the recipient should still seek a valid tax invoice. — [ZATCA Input Tax Deduction Guideline, 3rd ed. May 2026, s.8.1](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-on-Input-Tax-Deduction-under-VAT-Provisions.pdf); [ZATCA Tax Invoicing and Records Guideline, s.9.5](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-for-Tax-Invoicing-and-Records-under-VAT-Provisions.pdf)
- A simplified tax invoice may be issued for supplies under SAR 1,000, or for any supply to a non-taxable natural person. It must show date, supplier name, address and tax number, the goods or services, the consideration, and the VAT amount or a statement that the price includes 15% VAT. — [ZATCA Tax Invoicing Guideline s.4.3.1–4.3.2](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-for-Tax-Invoicing-and-Records-under-VAT-Provisions.pdf)
- An invoice without the required Arabic information is not a valid tax invoice. It may be accepted as alternative evidence only at ZATCA's discretion, with a certified translation on request. — [ZATCA Input Tax Deduction Guideline s.8.1.1](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-on-Input-Tax-Deduction-under-VAT-Provisions.pdf)
- Manual invoices issued while a supplier's e-invoicing device is down "are not eligible for VAT deduction". — [ZATCA E-Invoicing Detailed Guideline](https://zatca.gov.sa/en/E-Invoicing/Introduction/Guidelines/Documents/E-Invoicing_Detailed__Guideline.pdf)
- Input tax not paid to the supplier within 12 months of the supply month must be reversed, and can be reclaimed once paid. Late claims are allowed, but not more than 5 calendar years after the year of supply. — [ZATCA Input Tax Deduction Guideline s.9–10.2](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-on-Input-Tax-Deduction-under-VAT-Provisions.pdf)
- ACFE: expense-reimbursement schemes make up 13% of cases (median loss $36,000) and run longest before detection (18 months). Register disbursements make up 3% (median $14,000). These are the schemes that petty cash padding and fake refunds fall into. — [ACFE 2026](https://mn.gov/mmb-stat/documents/internal-control/fraud-awareness-week/2026-ACFE-report-to-the-nations.pdf)

### Inferences
- Imprest design [UNVERIFIED: standard practice, no primary source fetched]:
  - A fixed float (e.g. SAR 2,000–5,000) kept in a locked box separate from POS cash, and never topped up from the till.
  - A pre-numbered bilingual voucher for every payout, with the original receipt attached.
  - A per-item limit, with anything above it bought on PO/bank transfer.
  - Replenishment only for the exact total of approved vouchers (float = cash + vouchers at all times).
  - Surprise counts by someone other than the custodian. ACFE data supports this as the most effective deterrent.
- In Odoo: book each voucher as an expense with VAT only if the receipt has the supplier's VAT number and the required details. Otherwise book with no tax. A VAT-number field on the voucher, plus a script check of the 15-digit format, gives evidence for each claim.

### Gaps
- No official KSA guidance on petty-cash limits; this is house policy. Not checked: ZATCA's position on VAT-number verification of suppliers (the ZATCA VAT number lookup service exists [UNVERIFIED]).

## 5. Common restaurant theft and fraud schemes: preventive control and detective report

### Takeaway
Food-service fraud is dominated by corruption (supplier kickbacks), billing and non-cash (inventory) schemes, more than till skimming, per ACFE 2026 food service data. Controls must therefore cover purchasing and receiving as much as the POS. POS-side schemes (voids, comps, discounts, walkouts, unrecorded delivery orders) are best caught by exception reports by employee and by proactive data monitoring.

### Cited Findings
- ACFE 2026, food service and hospitality (53 cases): median loss $100,000. Most common schemes are corruption 45%, billing 30%, non-cash 28% and expense reimbursements 25%. — [ACFE 2026](https://mn.gov/mmb-stat/documents/internal-control/fraud-awareness-week/2026-ACFE-report-to-the-nations.pdf)
- Across all industries: billing is 21% of cases (median $90,000) and payroll (ghost staff) is 10% (median $63,000). — [ACFE 2026](https://mn.gov/mmb-stat/documents/internal-control/fraud-awareness-week/2026-ACFE-report-to-the-nations.pdf)
- EY's list of restaurant schemes:
  - Check voids: a cash-paid check is voided and the cash taken.
  - Coupon fraud: a discount is applied without a customer coupon.
  - Employee-meal discount abuse: "up to 40%" of employee meal discounts are fraudulent.
  - Comp stacking: free items given in exchange for larger tips.
  - Fake walkouts: cash pocketed and the check reported as a walkout.
  - Tip padding.
  - "Wagon wheel": a paid item is moved to another table and the difference pocketed.
  - Unintegrated delivery orders left out of sales. — [EY](https://www.ey.com/content/dam/ey-unified-site/ey-com/en-gl/services/assurance/documents/ey-loss-prevention-services-for-restaurants.pdf)
- EY cites National Restaurant Association figures: employee theft is about 75% of inventory shortages and about 4% of sales, and 56% of servers in a US chain study committed identifiable theft at least once. — [EY](https://www.ey.com/content/dam/ey-unified-site/ey-com/en-gl/services/assurance/documents/ey-loss-prevention-services-for-restaurants.pdf)
- EY's detective toolset: risk scoring of transactions, employees, stores and promotions, plus dashboards for check voids, walkouts and comp stacking, built from POS, tender, discount, shift and inventory data. — [EY](https://www.ey.com/content/dam/ey-unified-site/ey-com/en-gl/services/assurance/documents/ey-loss-prevention-services-for-restaurants.pdf)
- ZATCA prohibits e-invoicing solutions from deleting or altering issued invoices. Cancellation needs a credit note plus a new invoice, and invoice counters cannot be reset. This makes "voids after payment" traceable once invoices are issued. — [ZATCA E-Invoicing Detailed Guideline s.6.5](https://zatca.gov.sa/en/E-Invoicing/Introduction/Guidelines/Documents/E-Invoicing_Detailed__Guideline.pdf)

### Inferences
Scheme-to-control matrix. Preventive and detective controls are standard practice, and Odoo feasibility should be checked per CLAUDE.md rule 2.

| Scheme | Preventive control | Detective report |
|---|---|---|
| Unrecorded cash sale (no ring-up) | Every order through POS/KDS: kitchen fires only from a POS ticket; receipt always printed with a ZATCA QR; "meal free if no receipt" sign [UNVERIFIED practice] | KDS tickets vs POS orders; recipe theoretical usage vs actual stock usage; sales per hour vs covers |
| Void after payment / check void | Manager PIN for voids; post-payment cancel only by credit note (ZATCA) | Voids and credit notes by employee, time and tender; voids after payment; voids at shift end |
| Fake refunds | Manager PIN; refund to original tender; customer details on refunds over a threshold | Refunds by employee; cash refunds as % of cash sales; refunds with no original order |
| Discount / coupon abuse | Predefined discounts only; manager PIN for manual discounts | Discount % by employee vs peer average; discounts on cash tenders |
| Comps / staff meals abuse | Staff meal as a separate POS "order type" with an allowance; comps by manager PIN with a reason code | Comps by employee/manager; staff meals vs headcount on shift |
| Sweethearting (friends undercharged) | CCTV over the till; customer-facing display | Avg ticket by cashier; item-mix anomalies; discount/void ratio by cashier |
| No-sale drawer opens | Drawer opens only on a cash tender; no "no sale" key, or PIN-protected | No-sale count by employee |
| Fake walkouts / wagon wheel | Pay at counter, or close the table before the guest leaves; table transfer logged | Walkout/unpaid report; table transfers after payment |
| Unrecorded delivery-platform orders | Platform orders entered or integrated into POS; separate order type | Platform statement vs POS order-ID match (section 3) |
| Staff eating stock / over-portioning | Recipe cards, portion tools, staff meal policy | Theoretical vs actual food cost by item; variance by category after each count |
| Supplier short-weight / receiving collusion | Weigh and count on receipt by someone not the buyer; 3-way match PO-GRN-invoice | Price/quantity variance report; purchase price history; supplier concentration |
| Kickbacks (corruption, 45% of food-service cases) | Approved supplier list; competitive quotes; buyer rotation; conflict-of-interest declarations | Price vs market benchmark; one buyer per supplier; split POs under approval limit |
| Ghost staff | HR/payroll separate from approval; WPS payment to the employee's own IBAN; Qiwa/GOSI roster match | Payroll roster vs attendance vs GOSI; duplicate IBANs |
| Petty cash padding | Imprest, vouchers with original receipts, surprise counts | Vouchers without a VAT number; round amounts; repeated vendors; split purchases |

- Since the ACFE food-service profile is dominated by corruption and billing, purchasing/receiving controls deserve as much design effort as POS controls.

### Gaps
- No ACFE hospitality-specific guide was fetched (ACFE materials are often member-only). The 56% / 40% / 75% statistics are US-based NRA figures quoted by EY, so applicability to KSA is untested.

## 6. Saudi VAT and ZATCA rules affecting daily operations

### Takeaway
- **Rate and pricing:** VAT is 15%, and retail prices must be shown VAT-inclusive (VAT = 15/115 of price, rounded to the halala).
- **Receipts:** B2C receipts are simplified tax invoices in Arabic (bilingual allowed).
- **E-invoicing Phase 2:** each invoice is cryptographically stamped, carries a 9-tag QR, and is reported to FATOORA within 24 hours. Cancellations go only by credit note.
- **Integration waves:** Wave 25 (published 24 July 2026) covers taxpayers with VAT-subject revenue above SAR 187,500 in any of 2022–2025, with an integration deadline of 1 February 2027.
- **Records:** kept at least 6 years, electronically, in the Kingdom and in Arabic.

### Cited Findings
- **Price display and VAT on price:** retail prices must include VAT, computed as 15/115 of the tax-inclusive price, with VAT rounded to the nearest halala. Shelf prices must be shown as the advertised VAT-inclusive price. — [ZATCA Retail Sector Guideline s.4.1, FAQ 1](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-For-Retail-Sector-under-VAT-Provisions.pdf)
- **Simplified tax invoice:**
  - Permitted under SAR 1,000, or for any supply to a non-taxable natural person.
  - Minimum content: issue date; supplier name, address and VAT number; description; total consideration; and the VAT amount or a statement that the price includes 15% VAT.
  - Business customers above SAR 1,000 need a full tax invoice. — [ZATCA Tax Invoicing Guideline s.4.3](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-for-Tax-Invoicing-and-Records-under-VAT-Provisions.pdf); [ZATCA Retail Guideline s.12.1, FAQ 5](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-For-Retail-Sector-under-VAT-Provisions.pdf)
- **Arabic:** all invoices must be issued in Arabic, and other languages are allowed in addition. Arabic text is conclusive, and other languages are treated as translation only. — [ZATCA Tax Invoicing Guideline s.4.2.1](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-for-Tax-Invoicing-and-Records-under-VAT-Provisions.pdf)
- **Phase 2 mechanics:**
  - Simplified invoices and their credit/debit notes are reported to FATOORA in XML within 24 hours of generation. B2B tax invoices are cleared in real time before they are shared with the buyer.
  - Simplified invoices are stamped locally with the ZATCA-issued CSID and carry a 9-tag TLV base64 QR code. A print or agreed format is given to the buyer immediately. — [ZATCA E-Invoicing Detailed Guideline s.2.15, 4.2.2, 6.4](https://zatca.gov.sa/en/E-Invoicing/Introduction/Guidelines/Documents/E-Invoicing_Detailed__Guideline.pdf)
- **Offline POS:**
  - The 24-hour reporting window still applies, and the device sends automatically once reconnected.
  - If the deadline is missed, the taxpayer notifies ZATCA via a form.
  - If a device breaks, the taxpayer notifies ZATCA, issues manual invoices, and later generates and reports the e-invoices. — [ZATCA E-Invoicing Detailed Guideline](https://zatca.gov.sa/en/E-Invoicing/Introduction/Guidelines/Documents/E-Invoicing_Detailed__Guideline.pdf)
- **Prohibited functions:** anonymous access or default passwords; altering or deleting issued invoices (cancellation needs a credit note and a new invoice); modifying logs; changing system time; resetting the invoice counter (ICV); more than one invoice sequence; exporting stamping keys. Every document carries the previous invoice hash (PIH) chain. — [ZATCA E-Invoicing Detailed Guideline s.5.6, 6.5](https://zatca.gov.sa/en/E-Invoicing/Introduction/Guidelines/Documents/E-Invoicing_Detailed__Guideline.pdf)
- **Credit/debit notes:** issued for cancellation, return, change in value or error. They must state the note type and the original invoice serial number, and must be issued within the time limit tied to the month after the event. Notes for simplified invoices may reference a range of invoices. — [ZATCA Tax Invoicing Guideline s.7](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-for-Tax-Invoicing-and-Records-under-VAT-Provisions.pdf); [E-Invoicing Detailed Guideline s.4.3](https://zatca.gov.sa/en/E-Invoicing/Introduction/Guidelines/Documents/E-Invoicing_Detailed__Guideline.pdf)
- **Waves:**
  - Wave 25 covers taxpayers with VAT-subject revenue above SAR 187,500 in 2022, 2023, 2024 or 2025. Criteria were published 24 July 2026, with an integration deadline of 1 February 2027.
  - ZATCA notifies each wave at least six months ahead.
  - Phase 1 (generation) began 4 December 2021. — [KPMG TaxNewsFlash July 2026](https://kpmg.com/us/en/taxnewsflash/news/2026/07/saudi-arabia-e-invoicing-mandatory-for-taxpayers-with-revenue-above-sar-187500.html); [ZATCA Wave 25 news](https://zatca.gov.sa/en/MediaCenter/News/Pages/Wave25-E-invoicing.aspx); [EY alert, Aug 2026](https://www.ey.com/en_gl/technical/tax-alerts/saudi-arabia-announces-25th-wave-of-phase-2-e-invoicing-integration)
- **Input VAT recovery:**
  - Requires use in taxable activity and holding a valid tax invoice. A correctly issued simplified invoice is acceptable alternative evidence. Non-Arabic invoices are not valid tax invoices.
  - Manual invoices issued in a supplier's device failure are not deductible.
  - Input VAT is reversed if the supplier is unpaid after 12 months. — [ZATCA Input Tax Deduction Guideline](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-on-Input-Tax-Deduction-under-VAT-Provisions.pdf); [E-Invoicing Detailed Guideline](https://zatca.gov.sa/en/E-Invoicing/Introduction/Guidelines/Documents/E-Invoicing_Detailed__Guideline.pdf)
- **Blocked input tax (Article 50):**
  - Not deductible: hospitality and catering (unless legally required, e.g. contractual site meals for workers); entertainment; private use by owners or employees; restricted motor vehicles (cars up to 10 seats not used exclusively for business, plus their fuel and maintenance).
  - Statutory staff health insurance is deductible, but enhanced cover above the legal minimum is restricted. — [ZATCA Input Tax Deduction Guideline s.7](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-on-Input-Tax-Deduction-under-VAT-Provisions.pdf)
- **Deemed supply:**
  - Goods: arises when goods are used for non-business purposes or supplied without consideration (except trivial gifts and samples).
  - Services: arises when services are used privately or supplied free.
  - VAT applies only where input tax was deducted. — [ZATCA Input Tax Deduction Guideline s.2](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-on-Input-Tax-Deduction-under-VAT-Provisions.pdf)
- **Gifts/samples exemption:** gifts or samples are not taxable supplies up to SAR 200 per recipient per year and SAR 50,000 total per year. A free item bundled with a paid item is a discount on the whole sale, not a separate supply. — [ZATCA Retail Guideline s.7.1.1, 7.2](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-For-Retail-Sector-under-VAT-Provisions.pdf)
- **Platform commission:** where the app acts as the restaurant's agent, its commission is a separate standard-rated (15%) service. The restaurant is the supplier of the food and accounts for output VAT on the full order. — [ZATCA E-commerce Guideline s.4.1, 4.4](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-on-Electronic-Commerce-under-VAT-Provisions.pdf)
- **Record retention:**
  - General records: at least 6 years from the end of the tax period.
  - Capital assets: 5 years longer, or useful life plus 5 years.
  - Real estate: at least 15 years.
  - Records must be electronic, accessible on a server in the Kingdom, and in Arabic, with tamper controls. — [ZATCA Tax Invoicing Guideline s.8.3](https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-for-Tax-Invoicing-and-Records-under-VAT-Provisions.pdf)

### Inferences
- **Staff meals:**
  - Free staff meals from stock on which input VAT was deducted are a possible deemed supply. Employer-provided meals that are a legal or contractual obligation may fall under the "legally required" carve-out.
  - The treatment depends on the employment contracts and should be confirmed with a tax adviser [UNVERIFIED application to restaurants].
  - Practical design: ring staff meals in POS as a zero-price "staff meal" order type so that stock is relieved by recipe. Compute any deemed-supply VAT by script at cost/market value per policy.
- **Customer comps and promos:** a free dessert with a meal is a discount, not a deemed supply. Stand-alone free meals given to guests count against the SAR 200 per recipient / SAR 50,000 per year gift threshold.
- **Hosting:** the requirement for records on a server in the Kingdom has implications for Odoo Online hosting [UNVERIFIED whether ZATCA accepts Odoo SaaS hosting outside KSA; flag for the Odoo hosting decision].
- **Wave timing:** if the restaurant entity had VAT-subject revenue above SAR 187,500 in any year 2022–2025, its Phase 2 deadline is 1 Feb 2027 at the latest, or earlier if it was in a prior wave. A new entity may be outside current waves but must still be Phase 1 compliant. **Ask the Finance Manager for the ZATCA wave notification letter.**

### Gaps
- Not fetched: the VAT Implementing Regulations text (Articles 50, 53) and the 2025 amendments (PwC alerts exist). Section numbers above are from the guidelines.
- No restaurant-specific ZATCA guide was found on service charges or tips.
- Not checked: ZATCA penalties for e-invoicing breaches and for showing prices exclusive of VAT.
- Not confirmed: whether waves beyond 25 (lower thresholds) were announced after July 2026.

## 7. Saudi rules on cash and mandatory e-payment

### Takeaway
Since July/August 2020, Saudi restaurants and cafes must offer electronic payment. The requirement was introduced as phase 5 of the anti-concealment (Tasattur) programme, run jointly by the Ministry of Commerce, the municipal ministry and SAMA. Refusing card payment draws "maximum" penalties. No legal cap on accepting cash was found.

### Cited Findings
- The mandate took effect 29 July 2020 as the fifth phase of the anti-concealment programme. It covers restaurants (including fast food and seafood), cafes, buffets, cafeterias, food trucks, juice and ice-cream shops. Activities not yet covered had until 25 August 2020. The aim is to cut cash circulation. Refusal to offer e-payment attracts the "maximum" legal penalties (amounts not stated). Implementation is by the Ministry of Commerce, the Ministry of Municipal and Rural Affairs and SAMA. — [Gulf News, July 2020](https://gulfnews.com/world/gulf/saudi/saudi-arabia-makes-electronic-payment-mandatory-at-cafes-and-restaurants-1.72885457); also [Ministry of Commerce news, 28-07-2020](https://mc.gov.sa/en/mediacenter/News/Pages/28-07-20-01.aspx) (not fetched)

### Inferences
- Card acceptance must be continuously available. A terminal outage plan (backup terminal or SoftPOS) is a service-continuity and compliance item, not only a convenience.
- Anti-concealment (Tasattur) enforcement uses e-payment data to compare declared revenue with card flows. A high cash share relative to peers may draw scrutiny [UNVERIFIED].

### Gaps
- No SAMA rule found limiting cash receipts per transaction for restaurants. Not checked: current penalty amounts under the Anti-Concealment Law for e-payment refusal.
