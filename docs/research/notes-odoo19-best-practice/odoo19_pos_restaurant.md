# Odoo 19 POS for a full-service restaurant in Saudi Arabia: native features, configuration for control, Enterprise needs and gaps

Method note: these facts come from the official Odoo 19.0 docs and from the Odoo Community source on branch 19.0 (github.com/odoo/odoo, checked out 2026-12-07). The Enterprise repo is private and was not inspected. Anything about Enterprise-only modules that is not stated in a 19.0 doc is marked [UNVERIFIED for 19]. "Community" below means the module exists in the public 19.0 branch under LGPL-3. All Odoo S.A. modules (Community and Enterprise) can be used on Odoo Online. Third-party App Store modules cannot be installed on Odoo Online (project CLAUDE.md rule 2), even where the App Store page lists "Odoo Online" availability (see the delivery section).

Addons present in Community 19.0 with prefixes pos_/l10n_sa_/l10n_gcc_ ([GitHub tree 19.0/addons](https://github.com/odoo/odoo/tree/19.0/addons)): l10n_gcc_invoice, l10n_gcc_pos, l10n_sa, l10n_sa_edi, l10n_sa_edi_pos, l10n_sa_pos, l10n_sa_withholding_tax, pos_account_tax_python, pos_adyen, pos_cashdro, pos_cashmatic, pos_discount, pos_dpopay, pos_edi_ubl, pos_event, pos_glory_cash, pos_hr, pos_hr_restaurant, pos_imin, pos_loyalty, pos_mercado_pago, pos_mollie, pos_mrp, pos_online_payment(_self_order), pos_pine_labs, pos_qfpay, pos_razorpay, pos_repair, pos_restaurant, pos_restaurant_adyen, pos_restaurant_loyalty, pos_restaurant_stripe, pos_safaricom, pos_sale(_loyalty/_margin), pos_self_order (+ adyen/pine_labs/qfpay/razorpay/sale/stripe/viva_com variants), pos_sms, pos_stripe, pos_viva_com, pos_worldline. **Not in Community 19.0:** pos_preparation_display (kitchen display), pos_urban_piper, pos_iot, pos_settle_due. These are therefore Enterprise or renamed. A raw fetch of `19.0/addons/pos_preparation_display/__manifest__.py` returned 404, and so did fetches for pos_urban_piper, pos_iot and pos_viva_wallet.

## Restaurant mode: floors, tables, courses, presets, fiscal positions/pricelists, bill splitting, tips, service charge

### Takeaway
All of this is native and in Community (pos_restaurant): floors and tables, table merging, courses with "fire", bill printing and splitting, tips via a tip product, and order-type **presets**. Each preset carries its own pricelist and fiscal position. So Dine-in Family, Dine-in Singles, Takeaway, Own Delivery and one preset per platform can each map to a different pricelist and tax/fiscal treatment. Odoo 19 Community has **no native service-charge feature**.

### Cited Findings
- The pos_restaurant module (Community, LGPL-3, `depends: point_of_sale`) provides "Bill Printing… Bill Splitting… Kitchen Order Printing: allows you to print orders updates to kitchen or bar printers". — [pos_restaurant/__manifest__.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/pos_restaurant/__manifest__.py)
- Floors: `restaurant.floor` has name, linked POS configs, background image/colour, tables, sequence and active. Tables: `restaurant.table` has floor, table_number, shape (square/round), position, size, seats, colour, **parent_id ("The parent table if this table is part of a group of tables")** and active. — [pos_restaurant/models/pos_restaurant.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/pos_restaurant/models/pos_restaurant.py)
- POS config restaurant fields: `iface_splitbill`, `iface_printbill`, `floor_ids`, `set_tip_after_payment`, and `default_screen` (tables/register). — [pos_restaurant/models/pos_config.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/pos_restaurant/models/pos_config.py)
- Each order stores `table_id`, `customer_count` (guests) and `course_ids`. `restaurant.order.course` has `fired`, `fired_date` and `index`, and order lines carry `course_id`. — [pos_restaurant/models/pos_order.py](https://github.com/odoo/odoo/blob/19.0/addons/pos_restaurant/models/pos_order.py), [restaurant_order_course.py](https://github.com/odoo/odoo/blob/19.0/addons/pos_restaurant/models/restaurant_order_course.py)
- **Presets** (`pos.preset`, in core point_of_sale) have: label, **pricelist_id**, **fiscal_position_id**, identification required (none / address / name), `is_return` ("All quantity in the cart will be in negative"), colour, `use_timing` with a resource calendar, slot capacity and interval time. POS config has `use_presets`, `default_preset_id` and `available_preset_ids`. pos_restaurant adds `use_guest` (forces guest count). — [point_of_sale/models/pos_preset.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_preset.py), [pos_config.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_config.py), [pos_restaurant/models/pos_preset.py](https://github.com/odoo/odoo/blob/19.0/addons/pos_restaurant/models/pos_preset.py)
- POS config also keeps the older `fiscal_position_ids` / `default_fiscal_position_id` ("useful for restaurants with onsite and take-away services that imply specific tax rates") and `available_pricelist_ids`. — [pos_config.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_config.py)
- Docs: to use presets, enable "Take out / Delivery / Members" and set a default preset. "Dine In" assigns a table or tab, "Takeout" takes a name and time slot, and "Delivery" requires a customer and time slot. Presets can apply capacity limits based on opening hours. Courses: "Course 1" fires when the order is sent, and later courses are fired from the floor plan or orders view. Bill splitting is "Allow Bill Splitting" and works by payment, sub-order or transfer. Tips use a tip product. Adding a tip after payment through Stripe/Adyen terminals is US only. Booking installs the Appointments app. — [Odoo docs: Restaurant features (master branch; 19.0 page assumed equivalent)](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/restaurant.html)
- Tips config: `iface_tipproduct` and `tip_product_id` ("used as reference on customer receipts"). — [pos_config.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_config.py)
- Global discount is a separate Community module (`module_pos_discount`, "Global Discounts"). Line discounts are `manual_discount` (default True). — [pos_config.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_config.py)
- A grep for "service charge"/"service_charge" across the 19.0 Community addons checked out (pos_restaurant, point_of_sale models, pos_hr, l10n_sa_*) found no hits. — [odoo/odoo 19.0](https://github.com/odoo/odoo/tree/19.0/addons/pos_restaurant)

### Inferences
- Recommended preset design: Dine-in Family, Dine-in Singles (or one Dine-in preset with Family/Singles as **separate floors**), Takeaway, Own Delivery (identification = address), plus one preset per platform (Jahez, HungerStation, Keeta…), each with its own pricelist (platform menu prices are usually marked up). All Saudi sales are 15% VAT standard-rated, so fiscal positions are mainly useful to remap accounts/taxes, not to change rates. Separate revenue accounts per channel are better done by analytic/preset reporting than by fiscal position [ASSUMPTION: confirm with the tax specialist].
- Family vs singles sections fit best as two `restaurant.floor` records (each can be limited to certain POS configs) rather than as presets.
- Service charge workaround: a "Service charge" product added manually or through a pricelist/loyalty rule. If used, VAT treatment (part of the taxable consideration) must be confirmed [UNVERIFIED].

### Gaps
- The 19.0 restaurant doc page itself could not be fetched (robots error). The master-branch text was used and may differ slightly from 19.0.
- No official confirmation was found on whether Enterprise 19 adds a service-charge feature.

## Preparation printers vs Preparation Display (KDS): edition and routing by category to stations

### Takeaway
**Preparation (kitchen) printers are Community.** Each printer is linked to a set of POS categories, so a printer can be a station: main kitchen, tandoor, BBQ, beverages. The **Preparation Display (KDS) is not in Community 19.0** (no `pos_preparation_display` in the public branch), so it needs Enterprise. It also routes by POS category, per POS, with configurable stages and alert timers.

### Cited Findings
- `pos.printer` has `printer_type` (`iot` "Use a printer connected to the IoT Box" or `epson_epos` "Use an Epson printer"), `proxy_ip`, `epson_printer_ip`, and **`product_categories_ids` "Printed Product Categories"**. POS config has `printer_ids` ("Order Printers") and `is_order_printer`. — [point_of_sale/models/pos_printer.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_printer.py), [pos_config.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_config.py)
- Docs: enable "Preparation Printers", create printers and assign product categories. Kitchen orders print when sent, and cancellation tickets print when a printer is configured. — [Odoo docs: Restaurant features](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/restaurant.html)
- Preparation Display (19.0 doc): enable it in POS settings under Preparation. Each display is created under Point of Sale ▸ Orders ▸ Preparation Display. You choose the POS feeding it and "the POS Product categories sent to this display". Stages are user-defined with colours and an alert time in minutes, and the timer turns red when exceeded. Items are crossed off individually or all at once. "Recall" moves an order back a stage. A customer display shows "Ready for pickup" / "Almost there". The page does not state the edition. — [Odoo 19.0 docs: Preparation display](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/preparation.html)
- `pos_preparation_display` is absent from the Community 19.0 branch (raw manifest returns 404). — [odoo/odoo 19.0 addons](https://github.com/odoo/odoo/tree/19.0/addons)
- Many third-party v19 KDS modules exist on the App Store (for example pos_kitchen_screen_odoo, pos_kitchen_display_kds, sh_pos_kitchen_screen). They are not usable on Odoo Online. — [apps.odoo.com 19.0 pos_kitchen_screen_odoo](https://apps.odoo.com/apps/modules/19.0/pos_kitchen_screen_odoo), [pos_kitchen_display_kds](https://apps.odoo.com/apps/modules/19.0/pos_kitchen_display_kds)

### Inferences
- Without an IoT box, use Epson ePOS-capable network printers (TM-m30 family or similar), which print directly from the browser by IP. IoT Box is a paid Odoo hardware item and is Enterprise-oriented [UNVERIFIED for 19].
- Station design: POS categories Tandoor, BBQ/Grill, Curries/Main kitchen, Rice/Biryani, Beverages and Desserts, each mapped to its own printer or KDS station. The packaging set should be in a category with no printer.

### Gaps
- An explicit Odoo statement that KDS is Enterprise in 19 was not retrieved. The inference rests on its absence from Community and on 17/18 practice [UNVERIFIED for 19].

## Employee login (pos_hr): rights per employee, manager approval, gaps

### Takeaway
pos_hr is Community, auto-installed, and supports PIN and/or badge login. Rights are **three coarse levels per POS** (Minimal / Basic / Manager), not per-action permissions. Price changes can be limited to managers, and cash in/out and session closing are limited to managers. Minimal employees cannot use refunds, negative quantities or discounts. **There is no native "manager enters PIN to approve this cashier's void/discount/refund" override.** The cashier must lock the screen and the manager must log in, or a third-party module is needed. Deleting or reducing lines already sent to the kitchen is not specifically controlled. Instead it prints a cancellation ticket, and `order_edit_tracking` keeps an audit.

### Cited Findings
- pos_hr: "allows Employees (and not users) to log in to the Point of Sale application using a barcode, a PIN number or both. The actual till still requires one user but an unlimited number of employees can log on". It is `auto_install: True`, LGPL-3, and includes a **daily sales report wizard** and a single-employee sales report. — [pos_hr/__manifest__.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/pos_hr/__manifest__.py)
- The config fields are `minimal_employee_ids`, `basic_employee_ids` and `advanced_employee_ids` ("Employees with manager access"). Users with the PoS Manager group are auto-added to the manager list. — [pos_hr/models/pos_config.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/pos_hr/models/pos_config.py)
- The 19.0 doc describes the levels this way. Minimal: lock/unlock and reload data. Basic: adds settling sales orders, cancelling orders, selecting another pricelist, changing a product price and switching fiscal positions. Advanced: adds backend access. Login is by badge, by name list, or by digits-only PIN set on the employee's Settings tab. The doc does not mention a manager override. — [Odoo 19.0 docs: Multi-employee management](https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/extra/employee_login.html)
- Code-level controls in 19.0 (front-end JS):
  - `cashierHasPriceControlRights()` returns `!config.restrict_price_control || cashier._role == "manager"`. The config field is `restrict_price_control` "Restrict Price Modifications to Managers". — [point_of_sale pos_store.js](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/static/src/app/services/pos_store.js), [pos_config.py](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_config.py)
  - The discount button is disabled when `!config.manual_discount || cashier._role === "minimal"`. — [product_screen.js](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/static/src/app/screens/product_screen/product_screen.js)
  - Minimal employees are blocked from the "-" key (negative quantity / return). The Ticket screen's refund area is hidden for minimal. The product-info popup is hidden for minimal. — [pos_hr order_summary.js](https://github.com/odoo/odoo/blob/19.0/addons/pos_hr/static/src/app/screens/product_screen/order_summary/order_summary.js), [pos_hr ticket_screen.xml](https://github.com/odoo/odoo/blob/19.0/addons/pos_hr/static/src/app/screens/ticket_screen/ticket_screen.xml)
  - **Cash in/out button** is shown only if no cashier or `cashier._role == "manager"`. — [pos_hr Chrome.js](https://github.com/odoo/odoo/blob/19.0/addons/pos_hr/static/src/app/Chrome.js)
  - Session closing in the POS UI is limited to manager-role employees linked to an admin user (closing_popup.js check `cashier._role == "manager" && cashier._user_role == "admin"`). — [pos_hr closing_popup.js](https://github.com/odoo/odoo/blob/19.0/addons/pos_hr/static/src/app/components/popups/closing_popup/closing_popup.js)
- `order_edit_tracking` "Track orders edits: Store edited orders in the backend" is default off and should be turned on. — [pos_config.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_config.py)
- Third-party v19 modules that offer manager-PIN validation or granular rights include te_pos_manager_validation, dev_pos_access_rights, eb_pos_access_rights, pos_access_management_aura and pos_emp_access_bits. These are not reviewed, and Odoo Online cannot use them. — [te_pos_manager_validation](https://apps.odoo.com/apps/modules/19.0/te_pos_manager_validation), [dev_pos_access_rights](https://apps.odoo.com/apps/modules/19.0/dev_pos_access_rights), [pos_access_management_aura](https://apps.odoo.com/apps/modules/19.0/pos_access_management_aura)

### Inferences
- Mapped against the project control list (manager PIN for voids, refunds, discounts, price changes, reprints and cash-outs):

  | Control | Native status |
  |---|---|
  | Price change | Native, via restrict_price_control + roles |
  | Refunds | Partial: blocked for Minimal only |
  | Discounts | Partial: blocked for Minimal only; Basic can discount |
  | Cash in/out | Native: manager only |
  | Close session | Native |
  | Voids / line deletion before payment | Not controlled per role (only audit + kitchen cancel ticket) |
  | Reprint | Not controlled |
  | Open drawer without sale | Not controlled [UNVERIFIED] |
  | Manager PIN override on the cashier's screen | Missing natively |

- So the requirement "manager PIN for voids/refunds/discounts/reprints" needs one of three things: a third-party module (which forces Odoo.sh or on-premise), a small custom module, or a procedural workaround (cashiers at Minimal, manager logs in to do the action, then locks). The workaround is native and Online-compatible but slower.
- Waiters should be Minimal, cashiers Basic, and the shift manager Manager. Turn on order_edit_tracking and preparation cancellation tickets.

### Gaps
- Whether Basic employees can delete lines already sent to the kitchen without restriction was not traced in pos_restaurant code. Line deletion appears uncontrolled [UNVERIFIED].
- Odoo 19 Enterprise may add controls. Not checked.

## Cash control: float, cash in/out, denomination count, differences, closing/posting, Z report

### Takeaway
All of this is native in Community. Cash control (opening/closing count) is automatic when a cash payment method exists. Coins and bills (`pos.bill`) support counting by denomination. Cash in/out are recorded as statement lines with a reason. Closing differences post to the cash journal's **Profit Account / Loss Account**. A maximum authorised difference can be set. Closing a session posts one aggregated journal entry. Daily sales reports are available. ZATCA invoices are created per order (see the Saudi section).

### Cited Findings
- `cash_control` "Advanced Cash Control" is computed ("Check the amount of the cashbox at opening and closing"). Other fields: `set_maximum_difference` with `amount_authorized_diff`, `iface_cashdrawer` ("Automatically open the cashdrawer"), `cash_rounding` / `rounding_method` / `only_round_cash_method`, and `last_session_closing_cash`. — [pos_config.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_config.py)
- `pos.bill` "Coins/Bills" has a value and links to POS configs. This is the denomination list used for counting. — [point_of_sale/models/pos_bill.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_bill.py)
- Session closing: `cash_register_difference = balance_end_real − balance_end`. `_post_statement_difference` posts a loss to `cash_journal_id.loss_account_id` ("Cash difference observed during the counting (Loss) - closing") or a profit to `profit_account_id`, and raises an error if those accounts are not defined. `get_cash_in_out_list()` lists cash moves from statement lines. — [point_of_sale/models/pos_session.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_session.py)
- The register cannot be opened while offline ("The register cannot be opened while offline"). — [opening_control_popup.js 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/static/src/app/components/popups/opening_control_popup/opening_control_popup.js)
- pos_hr adds a daily sales report wizard (`wizard/pos_daily_sales_reports.xml`) and a per-employee sales report. — [pos_hr/__manifest__.py](https://github.com/odoo/odoo/blob/19.0/addons/pos_hr/__manifest__.py)
- Integrated cash machines exist in Community 19: pos_cashdro, pos_cashmatic and pos_glory_cash. — [odoo/odoo 19.0 addons](https://github.com/odoo/odoo/tree/19.0/addons)

### Inferences
- Set SAR denominations (0.25 to 500 riyal) in Coins/Bills. Set Profit/Loss accounts on the POS cash journal to dedicated "Cash over/short" accounts. Set a small maximum difference so larger variances need a manager. Keep petty cash on a separate cash journal, never as POS cash-out (project rule).
- Cash-out reasons are free text, not a controlled list. A reason-code discipline must come from an SOP [UNVERIFIED for 19].

### Gaps
- Exact Z-report contents in 19 (payment breakdown, taxes, discounts, refunds, cash moves) were not opened. The report template file `report_saledetails` was not inspected.

## Payment methods: cash, integrated terminals, manual card with outstanding account, customer account, per-platform methods

### Takeaway
Payment methods have type Cash / Bank / Customer Account (pay_later), with an outstanding account, a receivable account, and "split transactions" (per-customer receivable lines). One payment method per delivery platform (Bank-type, with its own outstanding/receivable account) is native and Online-compatible, and is the recommended way to reconcile each platform's settlement to the bank. The integrated terminals in Community 19 are Adyen, Stripe, Viva.com, Worldline, Mollie, Pine Labs, Razorpay, QFPay, DPO Pay, Mercado Pago and Safaricom. **None is confirmed for Saudi mada/acquirers (no Geidea, Network International, HyperPay or Moyasar module in 19.0 Community)**, so card terminals will probably be **standalone, entered manually** in Odoo.

### Cited Findings
- `pos.payment.method` fields: `outstanding_account_id`, `receivable_account_id`, `is_cash_count`, `journal_id`, `split_transactions`, `use_payment_terminal`, `type` (cash / bank / pay_later "Customer Account"), `payment_method_type` (integration) and `qr_code_method`. — [point_of_sale/models/pos_payment_method.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_payment_method.py)
- The terminal addons present in 19.0 Community are pos_adyen, pos_stripe, pos_viva_com, pos_worldline, pos_mollie, pos_pine_labs, pos_razorpay, pos_qfpay, pos_dpopay, pos_mercado_pago, pos_safaricom and pos_imin. — [odoo/odoo 19.0 addons](https://github.com/odoo/odoo/tree/19.0/addons)
- pos_restaurant's `set_tip_after_payment` adjusts the terminal authorisation. The docs say this is US only via Stripe/Adyen. — [Odoo docs: Restaurant features](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/restaurant.html)

### Inferences
- Recommended setup:
  - Cash: the POS cash journal.
  - "Card – mada/Visa (manual)": Bank type, posting to a "Card clearing" outstanding account and cleared on acquirer settlement.
  - Customer Account: for corporate or staff accounts only.
  - "Jahez", "HungerStation", "Keeta", "ToYou", "The Chefz": Bank type, each with its own outstanding (or receivable) account, cleared against the platform payout net of commission.
  - Customer Account (pay_later) requires a customer on the order.
- Adyen is the only integrated option likely to support Saudi cards [UNVERIFIED: Adyen KSA acquiring and mada support must be checked with Adyen].

### Gaps
- No Saudi-acquirer Odoo 19 terminal integration was verified. A search on the App Store for Geidea/NeoLeap/HyperPay v19 POS was not done within budget.

## Offline mode

### Takeaway
The 19 POS keeps working through short outages. Orders are queued locally and pushed when back online. However, **the register cannot be opened offline, and the session must not be closed while unsynced orders exist.** In Saudi Arabia every POS order is invoiced and submitted to ZATCA synchronously when synced, so offline orders get their ZATCA invoice and QR only after reconnection.

### Cited Findings
- POS code shows the "Offline Orders" dialog: "Some orders could not be submitted to the server due to internet connection issues. You can exit the Point of Sale, but do not close the session before the issue has been resolved." — [pos_store.js 19.0](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/static/src/app/services/pos_store.js)
- POS ships a service worker (`service_worker.js`) for offline asset caching. — [point_of_sale/static/src/app](https://github.com/odoo/odoo/tree/19.0/addons/point_of_sale/static/src/app)
- "The register cannot be opened while offline." — [opening_control_popup.js](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/static/src/app/components/popups/opening_control_popup/opening_control_popup.js)
- The general Odoo 19 offline-mode doc covers read-only backend offline only, not POS. — [Odoo 19.0 docs: Offline mode](https://www.odoo.com/documentation/19.0/applications/general/offline_mode.html)
- l10n_sa_edi_pos runs ZATCA EDI synchronously when the invoice is generated: "We restore ZATCA EDI processing here since it is legally required to run synchronously". — [l10n_sa_edi_pos/models/pos_order.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/l10n_sa_edi_pos/models/pos_order.py)

### Inferences
- A receipt printed offline will not carry a valid Phase-2 QR/hash, because the invoice is created server-side on sync. ZATCA allows reporting simplified invoices within 24 hours, but the document given to the customer must contain the QR [UNVERIFIED: the Odoo offline receipt contents and ZATCA position need testing in the sandbox]. Mitigations: a 4G backup router (strongly recommended), plus an SOP for reprinting receipts after sync.
- Third-party "offline" v19 modules exist (pos_offline_restaurant, sh_pos_offline_pwa), but they are not Odoo-Online compatible and are risky for ZATCA. — [pos_offline_restaurant](https://apps.odoo.com/apps/modules/19.0/pos_offline_restaurant)

### Gaps
- Behaviour of ZATCA invoice generation for orders synced late was not tested. Neither was what the offline receipt shows. This needs a staging test.

## Saudi POS localisation: l10n_sa_pos and l10n_sa_edi_pos (ZATCA Phase 2)

### Takeaway
Both modules are **Community, LGPL-3, by Odoo S.A.** and are available on Odoo Online.
- l10n_sa_pos (auto-installed) adds the GCC receipt format and QR.
- l10n_sa_edi_pos makes **every POS order an invoice** (forced `to_invoice`), submitted to ZATCA (reporting for simplified B2C, clearance for B2B with a customer address) in real time from the POS invoice journal. It blocks opening the POS until that journal is onboarded, and shows a "ZATCA Validation Error" if submission fails.
- Refunds also get `to_invoice` (credit notes).
- Onboarding is per journal, using a Fatoora OTP. The API mode is Sandbox / Simulation / Production, and once Production is used you cannot switch back.

### Cited Findings
- l10n_sa_pos depends on l10n_gcc_pos and l10n_sa, loads the zxing QR library, is `auto_install: True` and LGPL-3. — [l10n_sa_pos/__manifest__.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/l10n_sa_pos/__manifest__.py)
- l10n_sa_edi_pos "Saudi Arabia - E-invoicing (Simplified)" depends on l10n_sa_pos and l10n_sa_edi, is LGPL-3 and described as "ZATCA E-Invoicing, support for PoS". — [l10n_sa_edi_pos/__manifest__.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/l10n_sa_edi_pos/__manifest__.py)
- l10n_sa_edi depends on account_edi, account_edi_ubl_cii, l10n_sa, base_vat and certificate, and includes an OTP wizard and ZATCA UBL 2.1 templates. — [l10n_sa_edi/__manifest__.py 19.0](https://github.com/odoo/odoo/blob/19.0/addons/l10n_sa_edi/__manifest__.py)
- `pos.config.open_ui` raises "The invoice journal of the point of sale %s must be properly onboarded according to ZATCA specifications" if the journal has the sa_zatca EDI format but is not ready. `pos.order` exposes `l10n_sa_invoice_qr_code_str` and `l10n_sa_invoice_edi_state` from the invoice. — [l10n_sa_edi_pos models 19.0](https://github.com/odoo/odoo/blob/19.0/addons/l10n_sa_edi_pos/models/pos_config.py), [pos_order.py](https://github.com/odoo/odoo/blob/19.0/addons/l10n_sa_edi_pos/models/pos_order.py)
- The JS sets `to_invoice = true` when `isInvoiceMandatoryForSA()`. It skips the automatic PDF download (the PDF is generated on demand). On an EDI error it shows "ZATCA Validation Error… The Receipt and Invoice generated here are not valid documents… resolve the errors first". Settlement of due amounts (`pos_settle_due`) is noted as "only available if enterprise:pos_settle_due module is installed". — [order_payment_validation.js](https://github.com/odoo/odoo/blob/19.0/addons/l10n_sa_edi_pos/static/src/app/utils/order_payment_validation.js), [models/pos_order.js](https://github.com/odoo/odoo/blob/19.0/addons/l10n_sa_edi_pos/static/src/overrides/models/pos_order.js)
- l10n_sa_pos ticket_screen sets `destinationOrder.to_invoice = true` on refunds, so refunds become credit notes. — [l10n_sa_pos ticket_screen.js](https://github.com/odoo/odoo/blob/19.0/addons/l10n_sa_pos/static/src/overrides/components/ticket_screen/ticket_screen.js)
- 19.0 docs:
  - Onboarding the PoS invoice journal: POS Settings ▸ Accounting ▸ Default Journals ▸ Invoices ▸ ZATCA tab ▸ Onboard ▸ 6-digit OTP from Fatoora Portal.
  - The API mode (Sandbox / Simulation / Production) is set in Accounting settings under "Saudi Arabia Electronic Invoicing".
  - Once switched to Production and an invoice is submitted, you cannot switch back.
  - OTPs expire after 60 minutes, and each sales journal must be onboarded separately.
  - Simulation and rejected invoices are not legally valid.
  - B2C generates a QR and is reported to the Fatoora reporting endpoint. An invoice with a related contact (invoicing address) goes to clearance (B2B).
  - The Phase-2 QR appears on the printed receipt and the PDF and can be verified with the ZATCA app.
  - Arabic is mandatory, and bilingual is allowed. Enable "Gulf Cooperation Council Format" under POS Settings ▸ Bills & Receipts.
  - Credit notes need a ZATCA reason.
  - Response codes: 202 = accepted with warnings, 400 = rejected, 401 = certificate issue, 413/429/5xx = resend.
  - The doc does not cover offline behaviour or edition.
  
  — [Odoo 19.0 docs: Saudi Arabia](https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/saudi_arabia.html)
- Third-party v19 ZATCA POS modules exist (am_l10n_sa_edi_pos_direct, zatca_integration, ynt_sa_zatca_v19). Given that native support exists, they are not needed. — [am_l10n_sa_edi_pos_direct](https://apps.odoo.com/apps/modules/19.0/am_l10n_sa_edi_pos_direct), [zatca_integration](https://apps.odoo.com/apps/modules/19.0/zatca_integration)

### Inferences
- The compliance and production CSIDs are obtained by Odoo during the "Onboard" OTP step. The docs do not separate them, so they need testing in Sandbox and Simulation on staging (project rule 4).
- Because every order becomes an `account.move`, volume will be high (one invoice per ticket). Session closing then reconciles invoices against the POS receivable. This is a performance and accounting-volume consideration, especially for Odoo Online [UNVERIFIED].
- Delivery-platform orders: the platform customer usually receives the platform's own invoice. Whether the restaurant must issue a simplified invoice to the end customer or a B2B invoice to the platform depends on the platform contract model (agent vs principal). This needs the tax specialist [UNVERIFIED].

### Gaps
- Exact Arabic/bilingual receipt layout fields were not inspected (order_receipt.xml in l10n_sa_edi_pos).
- Whether the B2B (clearance) path is triggered from the POS whenever a customer with an address is set (for example own-delivery customers with an address) needs testing. It could unintentionally send B2C delivery orders to clearance.

## Delivery-platform integrations for Odoo 19 (Jahez, HungerStation, Keeta, ToYou, The Chefz)

### Takeaway
No Odoo S.A. native connector for Saudi platforms was found. Odoo's own "Online food delivery" (Urban Piper, Enterprise) is not in Community 19.0. In 17/18 it was documented mainly for India, and Saudi platform coverage is unverified. Third-party v19 App Store modules exist for HungerStation, Jahez, Keeta and The Chefz, but all are unreviewed and require Odoo.sh or on-premise. Fallback: manual entry using one preset, pricelist and payment method per platform.

### Cited Findings
- `mn_food_aggregator_pos` (publisher Moaz Nabil):
  - Price and licence: USD 1,000 one-time, OPL-1, platform commissions not included.
  - Platforms: HungerStation (retail shops only), Keeta, Jahez, Ninja and The Chefz. ToYou is not listed.
  - Compatibility: claims Community & Enterprise.
  - Reviews: none. A buyer question (30 Sep 2026) asked about ToYou and Ninja. The last update date is not shown.
  
  — [apps.odoo.com mn_food_aggregator_pos 19.0](https://apps.odoo.com/apps/modules/19.0/mn_food_aggregator_pos)
- `pos_hungerstation` (publisher "Odoo GlobalOps", **not confirmed to be Odoo S.A.**):
  - Price and licence: USD 180, OPL-1, "requires Odoo Enterprise Edition".
  - Integration: direct HungerStation Partner API. It receives orders into the open POS session, pushes price and availability to the Catalog API, marks ready or rejects, syncs dispatch and cancellation by webhook, and auto-rejects when the session is closed.
  - Caveat: the author says it was built from public docs and must be tested in sandbox.
  - Reviews and date: none shown, no update date.
  
  — [apps.odoo.com pos_hungerstation 19.0](https://apps.odoo.com/apps/modules/19.0/pos_hungerstation)
- Other v19 listings found but not inspected: de_foodics_integration, mn_foodics_connector, talabat_connector, restaurant_paymob. Jahez connectors were found only for v14/15 (easyerps_jahez_sale, easyerps_pos_jahez_sale). — [talabat_connector 19.0](https://apps.odoo.com/apps/modules/19.0/talabat_connector), [easyerps_pos_jahez_sale 14.0](https://apps.odoo.com/apps/modules/14.0/easyerps_pos_jahez_sale)
- Odoo has an "Online food delivery" (Urban Piper) doc page in the 18.0/19.0 docs tree, but the article body could not be retrieved. — [Odoo 18.0 docs: Online food delivery](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/online_food_delivery.html)
- `pos_urban_piper` is absent from the 19.0 Community branch. — [odoo/odoo 19.0 addons](https://github.com/odoo/odoo/tree/19.0/addons)

### Inferences
- App Store pages list "Odoo Online" availability, but third-party code cannot be installed on Odoo Online (project rule). Treat that label as misleading, or verify it with Odoo.
- Any connector requires a code security review, a sandbox test and the platform's API credentials. Platforms may restrict API access to approved POS partners [UNVERIFIED].

### Gaps
- Urban Piper's 19 country and provider coverage was not retrieved, and it is not known whether it covers KSA aggregators.
- No connector was found for ToYou.

## Loyalty/gift cards and self-order (backlog)

### Takeaway
pos_loyalty (loyalty programs, coupons, gift cards, eWallet) and pos_self_order (QR menu / table ordering / kiosk) are both in Community 19.0. The restaurant variant is pos_restaurant_loyalty, and self-order has online-payment variants (Adyen, Stripe, Viva.com, etc.). Self-order orders would also become ZATCA invoices.

### Cited Findings
- pos_loyalty, pos_restaurant_loyalty, pos_self_order, pos_online_payment_self_order and pos_self_order_adyen/stripe/viva_com/razorpay/qfpay/pine_labs are in Community 19.0. — [odoo/odoo 19.0 addons](https://github.com/odoo/odoo/tree/19.0/addons), [pos_self_order manifest](https://github.com/odoo/odoo/blob/19.0/addons/pos_self_order/__manifest__.py), [pos_loyalty manifest](https://github.com/odoo/odoo/blob/19.0/addons/pos_loyalty/__manifest__.py)
- The Odoo restaurant doc says free QR codes are available for all subscription types. — [Odoo docs: Restaurant features](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/restaurant.html)

### Inferences
- Defer to the backlog. Gift cards sold at the POS are a liability (IFRS 15 contract liability) and need a VAT treatment decision (voucher rules) before they are enabled.

### Gaps
- Kiosk/self-order edition specifics for 19 were not checked.
