# Odoo 19: inventory, recipes, stock valuation, accounting controls and hosting limits for a restaurant

Research date: 2026-12-07. Method note: odoo.com (docs site, pricing page, forum, App Store) refused automated fetches from this environment (robots/egress 403). Primary evidence was therefore taken from (a) the **official Odoo 19.0 documentation source** (github.com/odoo/documentation, branch 19.0, the RST files the docs site is built from) and (b) the **Odoo 19.0 source code** (github.com/odoo/odoo, branch 19.0). Source links below point to those files. Pricing figures come from secondary sources and are labelled. Forum/known-issue evidence could not be read and is listed as a gap.

Abbreviations: CE = Community Edition (LGPL, in github.com/odoo/odoo); EE = Enterprise-only (module not present in the odoo/odoo 19.0 repo). A module is classed CE when its `__manifest__.py` exists in odoo/odoo 19.0; EE when it returns 404 there.

---

## Q1. Recipe deduction: Kit BoMs sold through POS (pos_mrp) — when, from where, and how to split kitchen vs beverage stations

### Takeaway
In Odoo 19, a menu item with a **Kit (phantom) BoM** sold in POS is exploded into its ingredient moves when the POS picking is created, either **per order in real time (the default)** or **once at session close**. All ingredients are taken from the **single source location of the POS config's operation type**, so kitchen vs bar separation needs either separate POS configs/operation types per station or one shared "service" location fed by internal transfers. Routes do not apply to normal POS sales.

### Cited Findings
**Module and edition**
- `pos_mrp` is a CE link module (`depends: ['point_of_sale', 'mrp']`, `auto_install: True`, `license: LGPL-3`). It installs automatically when POS and Manufacturing are both installed. — [pos_mrp/__manifest__.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/pos_mrp/__manifest__.py)
- Kits need both Manufacturing and Inventory installed. A kit is "a type of bill of materials (BoM) that can be manufactured and sold… sets of unassembled components". — [Odoo 19 docs: Kits](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/manufacturing/advanced_configuration/kit_shipping.rst)

**When stock moves are created**
- Company setting `point_of_sale_update_stock_quantities` has two values: `'closing'` ("At the session closing: A picking is created for the entire session when it's closed") and `'real'` ("In real time: Each order sent to the server create its own picking"). **Default = `'real'`.** — [point_of_sale/models/res_company.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/res_company.py)
- Each session copies the setting into `update_stock_at_closing` when it opens. — [pos_session.py (19.0), ~line 353](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_session.py)
- `_should_create_picking_real_time()` returns `not session.update_stock_at_closing or _force_create_picking_real_time()`. The force applies when the order is invoiced under Anglo-Saxon accounting, or when it refunds a ship-later order. — [pos_order.py (19.0), ~lines 1352–1356](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_order.py)
- In closing mode, `_create_picking_at_end_of_session()` groups all closed orders' lines by customer location and creates one picking per destination. — [pos_session.py (19.0), ~line 820](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_session.py)
- Orders with a `shipping_date` (ship later) use `_launch_stock_rule_from_pos_order_lines()`, i.e. procurement/routes, instead of the direct picking. — [pos_order.py (19.0), `_create_order_picking`](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_order.py)
- The picking is created and validated immediately (`_action_done()`) **inside a savepoint that silently swallows `UserError`/`ValidationError`** (`except (UserError, ValidationError): pass`). A picking that fails validation stays un-done with no error shown to the cashier. — [point_of_sale/models/stock_picking.py (19.0), lines ~49–54 and ~112–117](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/stock_picking.py)
- Only lines whose product `type == 'consu'` (Goods) are stocked. Service and Combo parent lines are filtered out. — [stock_picking.py (19.0), `_create_picking_from_pos_order_lines`](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/stock_picking.py)

**From which location**
- Positive (sale) pickings use `location_id = picking_type.default_location_src_id`, where `picking_type = config.picking_type_id` (the POS config's Operation Type). Destination is the operation type's default destination, or the customer's `property_stock_customer`. — [stock_picking.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/stock_picking.py); [pos_order.py (19.0) `_create_order_picking`](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_order.py)
- Refund pickings go to `picking_type.return_picking_type_id.default_location_dest_id` if a return type is set, otherwise back to the source location. — [stock_picking.py (19.0) lines ~101–106](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/stock_picking.py)
- Kit explosion happens in `mrp` `stock.move._action_confirm()` → `action_explode()`. Each component move is a `copy_data` of the kit move with product, UoM, quantity and `bom_line_id` replaced. **Location fields are inherited from the kit move**, so every ingredient leaves the POS operation type's source location. Explosion is recursive (a kit inside a kit is exploded again), and only components of type `consu` produce moves. — [mrp/models/stock_move.py (19.0), `action_explode`, `_prepare_phantom_move_values`, `_generate_move_phantom` (~lines 385–525)](https://github.com/odoo/odoo/blob/19.0/addons/mrp/models/stock_move.py)
- The kit product's move is cancelled and unlinked after explosion, so the kit (menu item) itself never holds stock. — same file, `action_explode`

**Costing of kits sold in POS**
- `pos_mrp` overrides `_get_pos_anglo_saxon_price_unit` to sum each component's unit cost × qty per kit (with UoM conversion), and `_get_product_cost_with_moves` to use `moves._get_kit_price_unit(...)`. — [pos_mrp/models/pos_order.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/pos_mrp/models/pos_order.py)
- At session close, for storable products with `valuation == 'real_time'`, the session's journal entry books expense (COGS, mapped through the order's fiscal position) against the product's stock valuation account, using each move's `_get_price_unit()`. — [pos_session.py (19.0), ~lines 1024–1053](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/pos_session.py)

**Kitchen/bar printing (operational, not stock)**
- POS Restaurant (CE module `pos_restaurant`) supports floor plans, sending orders to kitchen or bar printers, bill splitting, tips, and eat-in/take-out taxes and presets (Dine In / Takeout / Delivery). — [Odoo 19 docs: Restaurant features](https://github.com/odoo/documentation/blob/19.0/content/applications/sales/point_of_sale/restaurant.rst)
- `pos_preparation_display` (Kitchen Display) is not in the odoo/odoo 19.0 repo (404), so it is **EE**. — [odoo/odoo 19.0 addons](https://github.com/odoo/odoo/tree/19.0/addons)

**Third-party alternatives (App Store, v19; not reviewed)**
- App Store listings exist for 19.0, including `pos_stock_bom`, `dev_pos_bill_of_material_bom`, `pos_product_bom`, `pos_bom`, `ts_pos_manufacture` and `cds_bom_kit_revenue_pos`. Their licence, price, reviews and code were **not** checked because the App Store could not be fetched. — [apps.odoo.com search results: pos_stock_bom 19.0](https://apps.odoo.com/apps/modules/19.0/pos_stock_bom), [ts_pos_manufacture 19.0](https://apps.odoo.com/apps/modules/19.0/ts_pos_manufacture), [pos_bom 19.0](https://apps.odoo.com/apps/modules/19.0/pos_bom)

### Inferences
- **Recommended native design:** Menu item = Goods product **without** "Track Inventory", with a **Kit** BoM. Ingredients and prep items = Goods products **with** Track Inventory. The POS operation type's source location is the location actually consumed. This needs no customisation and is CE. (Based on the code paths above.)
- **Station separation, three native options:**
  1. **One POS config per station** (e.g. "Kitchen POS" and "Bar/Juice POS"), each with its own operation type and source location (WH/Kitchen, WH/Bar). Accurate, but waiters would have to ring drinks on a different POS, which is usually impractical for a single-till restaurant.
  2. **A single "Service/Line" location** for the one POS (recommended for a single-outlet restaurant). All recipe consumption hits it. The main store issues to it by internal transfer, or by reordering rules with a "Resupply from WH/Stock" route. Variance is measured on the main store plus the service location. Simplest, and it matches how kit explosion works.
  3. **Child locations under the POS source location** (e.g. WH/Stock/Kitchen, WH/Stock/Bar). Reservation may take quants from either child according to the removal strategy. Consumption is **not** deterministic per station, so this is not recommended for variance by station.
- **The "Manufacture BoM with auto-production" alternative** (each POS sale triggers an MO) is not native for POS. Normal POS lines do not run procurement rules, only ship-later orders do. It would need a third-party module or custom code, which is impossible on Odoo Online. Manufacture BoMs are therefore best kept for **batch prep items** (Q2), and kits for **plated menu items**.
- **Control risk:** because validation errors are swallowed, a script/daily check should list POS pickings not in `done` state, together with negative quants in the service location. This is a check for the brief's "numbers in code" rule.
- **Real-time vs closing:** use **real time** (the default). Stock and margins are then current during service, and each order's picking is traceable. Closing mode creates one large picking per session; this is faster for high-volume outlets but delays visibility.

### Gaps
- Forum threads on known kit/POS issues in 18/19 (e.g. "kit products not consuming components", "MRP POS on Odoo 18") were found in search but could not be read (odoo.com blocked). Specific v19 bugs are therefore **[UNVERIFIED for 19]**.
- Whether Odoo 19 lets POS stock go negative without a warning when an ingredient is short was not confirmed in code. [UNVERIFIED]. Test on staging.
- Whether `pos_mrp`'s cost filter (`_get_stock_moves_to_consider`, which checks BoM-line attribute values against `product_template_variant_value_ids` only) mis-costs lines driven by **no_variant** attributes was not tested. [UNVERIFIED]. Test on staging (see Q3).

---

## Q2. Sub-recipes (gravies, marinades, dough, biryani base): MOs into a Prep location, by-products, yield, UoM conversion, costing

### Takeaway
Model each prep item as a stocked product with a **Manufacture BoM** (CE `mrp`). Produce it with Manufacturing Orders, from raw-material stock into a Prep/Kitchen location, and consume it as a component in menu-item kits. Yield is set in the BoM quantity, with by-products optional. Odoo 19 UoMs use a reference-unit ratio model (sack → kg → g). With perpetual valuation, the MO books component cost into the finished prep item through the Production location's account.

### Cited Findings
- Manufacturing (`mrp`) is CE. `mrp_workorder` (work-order tablet/shop floor extras) and `quality_control` are not in the CE repo, so they are EE. — [odoo/odoo 19.0 addons: mrp](https://github.com/odoo/odoo/tree/19.0/addons/mrp); 404 for `mrp_workorder`, `quality_control` in the same repo
- Sub-assemblies (multi-level BoMs) are documented in 19, i.e. a component that has its own BoM. — [Odoo 19 docs: Sub-assemblies](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/manufacturing/advanced_configuration/sub_assemblies.rst)
- **By-products**: enable Manufacturing → Configuration → Settings → By-Products. A By-products tab then appears on BoMs. By-product quantities are registered when the MO is marked Done. — [Odoo 19 docs: By-products](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/manufacturing/workflows/byproducts.rst)
- By-products carry a `cost_share` (%). The total cost share per variant cannot exceed 100% (validation in code). — [mrp/models/mrp_bom.py (19.0) ~lines 205–209](https://github.com/odoo/odoo/blob/19.0/addons/mrp/models/mrp_bom.py)
- BoM `consumption` setting: *Allowed with warning*, or *Blocked* ("only a manager can close a manufacturing order when the BoM consumption is not respected"). — [mrp_bom.py (19.0) ~lines 70–78](https://github.com/odoo/odoo/blob/19.0/addons/mrp/models/mrp_bom.py)
- **Reordering rules** on a product with the *Manufacture* route create MOs, not RFQs, when the forecast falls below Min. — [Odoo 19 docs: Reordering rules](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/reordering_rules.rst)
- **UoM in 19**: Inventory → Configuration → Units & Packagings. "Each unit of measure can also use a reference unit to convert between different units". Example: 1 yard = 0.9144 of reference unit m. The purchase UoM is defined in the Purchase tab via the vendor pricelist, and Odoo converts purchase UoM to inventory UoM on receipts. Sales units are now "Packagings". — [Odoo 19 docs: Units of measure and packagings](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/inventory/product_management/configure/uom.rst)
- The same page still says "Purchase units of measure must be in the same category as the default unit of measure", although 19 replaced categories with reference units. The docs are internally inconsistent here. — [same page](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/inventory/product_management/configure/uom.rst)
- **MO accounting (perpetual)**: "the Valuation account for finished products and components is updated when a manufacturing order is validated, and the Cost of Production account serves as the counterpart account for both". The Cost of Production account is set on locations of type *Production*. — [Odoo 19 docs: Inventory valuation (Accounting)](https://github.com/odoo/documentation/blob/19.0/content/applications/finance/accounting/get_started/inventory_valuation.rst)
- In code, a stock move creates an immediate journal entry only when the product is storable, valued, `valuation == 'real_time'`, and the source or destination location has a `valuation_account_id` (as Production and Inventory Loss locations do). — [stock_account/models/stock_move.py (19.0) `_should_create_account_move`, `_get_account_move_line_vals`](https://github.com/odoo/odoo/blob/19.0/addons/stock_account/models/stock_move.py)
- Company fields include `account_production_wip_account_id` and `account_production_wip_overhead_account_id` (WIP accounts). — [stock_account/models/res_company.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/stock_account/models/res_company.py)

### Inferences
- **Recommended pattern:** raw ingredients bought in a purchase UoM (sack 25 kg, carton 12 L) with inventory UoM kg or L. Recipe lines use g or ml (reference-unit conversion). Prep items (e.g. "Karahi gravy, kg" or "Biryani rice base, kg") get a Manufacture BoM. Set the BoM quantity to the **actual tested yield** (e.g. inputs make 8.5 kg, so the BoM is for 8.5 kg). Odoo then computes cost per kg automatically from component costs (AVCO), so the yield percentage is held in the BoM rather than in a manual factor.
- Use a "Kitchen Prep" location (internal) as the MO destination, and make it (or the shared service location) the POS operation type's source, so kits consume prep items where they were produced.
- Reordering rules (Min/Max = par levels) on prep items with the Manufacture route can propose daily prep MOs automatically (CE).
- Set BoM consumption to **Blocked** for high-cost items (meat), so over-consumption needs a manager to close the MO. This is a native control.

### Gaps
- Behaviour of byproduct `cost_share` under AVCO for a restaurant (e.g. bones or stock from meat butchery) was not tested. [UNVERIFIED].
- Odoo 19 "Units & Packagings" migration details (removal of UoM categories) were not read in full. Confirm on staging that a g → kg → sack chain converts correctly on POs and receipts.

---

## Q3. Product variants/attributes and combo products in POS 19: effect on BoM deduction (half/full portion, extra naan)

### Takeaway
Odoo 19 handles both cases natively. (1) **Attributes**, including "never create variant" ones such as Half/Full, drive which kit BoM lines are consumed through *Apply on Variants*, because POS passes the selected no_variant values into the stock move. (2) In **Combos**, each chosen item is its own order line and is deducted (and kit-exploded) on its own; the combo parent is not stocked.

### Cited Findings
- In POS, attributes and values are set on the product's Attributes & Variants tab. A value can be flagged "Available on Food Delivery". — [Odoo 19 docs: POS Products](https://github.com/odoo/documentation/blob/19.0/content/applications/sales/point_of_sale/products.rst)
- BoM *Apply on Variants* assigns components to attribute values. Values of the same attribute are OR, and different attributes are AND. Components with no value apply to every variant. "The same matching logic applies when configuring operations and by-products." — [Odoo 19 docs: Manufacturing product variants](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/manufacturing/advanced_configuration/product_variants.rst)
- POS stock move values include `never_product_template_attribute_value_ids = line.attribute_value_ids.filtered(create_variant == 'no_variant')`. — [point_of_sale/models/stock_picking.py (19.0) line ~131](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/stock_picking.py)
- Kit explosion passes `never_attribute_values=move.never_product_template_attribute_value_ids` to `bom.explode()`. `_skip_bom_line` then keeps a BoM line only if its no_variant values match the ones passed, and lines with no value for that attribute stay valid. — [mrp/models/stock_move.py (19.0) line ~405](https://github.com/odoo/odoo/blob/19.0/addons/mrp/models/stock_move.py); [mrp/models/mrp_bom.py (19.0) `_skip_bom_line` ~line 777](https://github.com/odoo/odoo/blob/19.0/addons/mrp/models/mrp_bom.py)
- **Combo**: product type *Combo*, built from Combo Choices with "Maximum items", "Includes items" and an "Extra Price" per option. Combo taxes come from the individual choice products. — [Odoo 19 docs: POS Products → Product combos](https://github.com/odoo/documentation/blob/19.0/content/applications/sales/point_of_sale/products.rst)
- Only `type == 'consu'` lines are stocked, so combo parent lines (type `combo`) are skipped and the chosen child item lines (Goods) are stocked. — [stock_picking.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/models/stock_picking.py)
- The POS docs state that stock tracking requires type Goods **or Combo** with Track Inventory. — [Odoo 19 docs: POS Products → Stock management](https://github.com/odoo/documentation/blob/19.0/content/applications/sales/point_of_sale/products.rst)

### Inferences
- **Half/Full portion:** use one product "Chicken Karahi" with a no_variant attribute "Portion: Half | Full" (with a price extra), and one kit BoM in which the meat and gravy lines are duplicated per value (Half line 250 g, Full line 500 g) using Apply on Variants. This avoids variant explosion and stays native. Alternatively, use dynamic/always variants for distinct products. Both reach kit explosion, but the no_variant path depends on the 19 code above.
- **Extra naan / add-ons:** model as separate Goods products (each with its own kit, e.g. dough + ghee) added as normal lines or as combo options. Avoid attributes for add-ons whose cost must be tracked unless each value maps to a BoM line.
- **Combo meals:** each selected item deducts its own recipe. Put packaging (box, cutlery set) in its own kit item or in the order-type preset process. Per-order-type packaging still has to be added as a line (or by automation), because POS does not deduct per order type natively. [inference]
- Test the cost side: `pos_mrp._get_stock_moves_to_consider` filters BoM lines against `product.product_template_variant_value_ids` only. COGS for **no_variant**-driven lines could therefore be mis-attributed in margin reports even though stock deduction is correct. Stage test required.

### Gaps
- Whether a combo item's Extra Price is reflected correctly in revenue per item for margin reporting was not checked.
- No official v19 doc page was found that explicitly describes kits sold through POS combos. The behaviour above is derived from code.

---

## Q4. Inventory valuation in Odoo 19: AVCO perpetual, category accounts, what changed in 19, landed costs

### Takeaway
Odoo 19 **redesigned stock accounting**. The `stock.valuation.layer` model is gone, and the company or category chooses **"Periodic (at closing)"** or **"Perpetual (at invoicing)"**. Under perpetual, COGS is posted when invoices, or for POS the session close, are posted. Receipts and deliveries without an invoice reach the GL through a **Stock Closing entry** (manual, daily or monthly). Interim stock input/output accounts are gone, replaced by one Valuation account plus a **Variation account**. Inventory-loss and production locations post immediately to their own accounts. AVCO, FIFO and Standard remain available. Landed costs are CE.

### Cited Findings
- Settings in Accounting → Configuration → Settings → Inventory Valuation: Inventory Valuation (*Perpetual (at invoicing)* or *Periodic (at closing)*), Periodic Valuation (*Manual / Daily / Monthly* closing entry), Inventory Cost Method (*Standard / FIFO / AVCO*), Valuation Account, Journal. Other accounts sit on "Inventory Loss" and "Production" locations. "Default accounts, inventory valuation methods, and costing methods can be overridden by setting them on the product category form." — [Odoo 19 docs: Inventory valuation](https://github.com/odoo/documentation/blob/19.0/content/applications/finance/accounting/get_started/inventory_valuation.rst)
- Perpetual: "Inventory valuation is updated when bills or invoices are posted. The expense account (COGS) is debited when invoices are posted. Combined with the stock closing process, Perpetual (at invoicing) inventory valuation is updated for deliveries and receipts, even if there is no invoice or vendor bill yet." In perpetual, it is "more common to set the Periodic Valuation to Manual and generate closing entries only when a fiscal period closes". — same
- Variation account: under Anglo-Saxon perpetual, it can be a current-asset account (interim tracking) or an expense account (simpler). It acts as a "buffer account until the accrual entries are recorded". — same
- Inventory Valuation report (Accounting → Review → Inventory Valuation) shows Initial Balance, Inventory Loss, Cost of Production, Stock Variation and Ending Stock. **Generate Entry** creates a draft "Stock Closing" entry as of a chosen date. — same
- Accrual reports: Bill To Receive, Invoices To Be Issued, Billed Not Received, Invoiced Not Delivered, each with "Create Accrual Entries". — same
- Upgrade from 18 to 19: "The migration script automatically transfers non-zero balances from the legacy stock input/output accounts to the stock valuation account". — same
- Code: `product.valuation` selection = `periodic` ("Periodic (at closing)") / `real_time` ("Perpetual (at invoicing)"), from the category `property_valuation` or the company `inventory_valuation`. — [stock_account/models/product.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/stock_account/models/product.py)
- Code: the company has `account_stock_journal_id`, `account_stock_valuation_id`, `inventory_period`, `inventory_valuation`, `cost_method`, `action_close_stock_valuation()` and a cron `_cron_post_stock_valuation()`. All are in CE `stock_account`. — [stock_account/models/res_company.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/stock_account/models/res_company.py)
- Code: `stock_valuation_layer.py` no longer exists in 19.0 `stock_account/models`. The models list includes a new `product_value`. — [stock_account/models/__init__.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/stock_account/models/__init__.py)
- Code: a per-move journal entry is created only when a location on the move has a `valuation_account_id`. Its date = `force_period_date` context or today. — [stock_account/models/stock_move.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/stock_account/models/stock_move.py)
- Kit doc: a tracked kit is "Recommended for Anglo-Saxon Accounting: If the COGS needs to be recorded in journals". An untracked kit is "Recommended for Continental Accounting". Reordering rules should be at component level. — [Odoo 19 docs: Kits](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/manufacturing/advanced_configuration/kit_shipping.rst)
- AVCO accounting is documented separately for 19. — [Odoo 19 docs: Average price valuation](https://github.com/odoo/documentation/blob/19.0/content/applications/finance/accounting/get_started/avg_price_valuation.rst)
- `stock_landed_costs` is present in the odoo/odoo 19.0 repo, so it is **CE**. — [odoo/odoo 19.0 addons/stock_landed_costs](https://github.com/odoo/odoo/tree/19.0/addons/stock_landed_costs)

### Inferences
- For IFRS (IAS 2), a restaurant would typically choose **AVCO + Perpetual (at invoicing)**, with Periodic Valuation set to **Monthly** (or Manual at month-end close). Every POS session close then posts COGS, and the month-end Stock Closing entry trues up the GL to the Inventory app. The project's "count value = valuation = GL" script check should compare: (a) the Inventory app stock value at the count date, (b) the Inventory Valuation report's Ending Stock, and (c) the GL balance of the valuation account after the closing entry is posted.
- Set the **Inventory adjustment** (Inventory Loss type) location's Loss Account to an "Inventory Variance" expense account, and the scrap/waste location to a "Food Waste" account. Count differences and waste then post immediately and do not mix into the Variation account.
- Note the doc tip about **kits being tracked** for Anglo-Saxon. In the POS code, the kit move is replaced by component moves, so COGS is computed from the components either way. The doc tip addresses sales-order kits. Treat this as something to verify on staging, not as a design rule.
- Product category design: separate categories (Meat & Poultry, Dairy, Dry Goods, Produce, Beverages, Packaging, Prep Items) give separate valuation/COGS accounts by category for food-cost reporting.

### Gaps
- Whether the Accounting → Review → Inventory Valuation **report** and the accrual reports are CE or EE was not confirmed. The underlying closing logic is in CE `stock_account`, but the report UI likely depends on EE `account_reports` / `account_accountant`. [UNVERIFIED]
- Landed-cost behaviour with the new 19 valuation model (no layers) was not read.

---

## Q5. Physical inventory in 19: count requests, counted quantity, accounting date, adjustment location/account, barcode, import, lots/expiry and FEFO

### Takeaway
Physical Inventory (Inventory → Operations → Physical Inventory) is CE. It supports **Request a Count** (assign user, scheduled date, **hide expected quantity** for blind counts), per-location cycle frequencies, an **Accounting Date** per quant that dates the journal entry, adjustment reasons, history (who counted and who applied), and revert. The barcode count workflow is EE (`stock_barcode`). Lots/expiry with FEFO are CE.

### Cited Findings
- Physical Inventory columns: Location, Product, Lot, Counted, Difference, Unit, Inventory Frequency, Product Category, Last Count Date, Scheduled (defaults to 31 Dec), User, On Hand. Optional columns: **Accounting Date** ("The date on which the adjustments are accounted for in the Odoo Accounting app"), Expiration Date, Package. — [Odoo 19 docs: Inventory adjustments](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/count_products.rst)
- Apply All / Apply opens a pop-up with **Inventory Reason** (default "Physical Inventory") and **Counting Date**. Applying creates a stock move in Moves History. — same
- **Request a Count** pop-up: *Assign to*, *Scheduled at*, *Show Expected Quantity* ("Whether the assigned user can see the expected quantity"). "In the Odoo Barcode app, users can only view inventory counts that are assigned to them, and are scheduled for today or earlier." — same
- If stock moves happen between the count and applying it, "Odoo asks for confirmation before applying the inventory adjustment". In code, `is_outdated` = "Quantity has been moved since last count". — same; [stock/models/stock_quant.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/stock/models/stock_quant.py)
- Adjustment history: the user who counted appears in the Reference, and the user who applied appears in Done By. Revert is available via Moves History → Actions → Revert Inventory Adjustment (adds a "[reverted]" line). — [count_products.rst (19.0)](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/count_products.rst)
- Annual Inventory Day and Month is a setting (default 31 December). Relocation is restricted to administrators. — same
- **Cycle counts** are per location: set *Inventory Frequency* (days) on the location. Storage Locations must be enabled. — [Odoo 19 docs: Cycle counts](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/cycle_counts.rst)
- Code: `stock.quant.accounting_date`, help text "Date at which the accounting entries will be created in case of automated inventory valuation. If empty, the inventory date will be used." `_apply_inventory` groups by accounting date and applies with `force_period_date`, which `_create_account_move` uses as the entry date. — [stock_account/models/stock_quant.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/stock_account/models/stock_quant.py); [stock_account/models/stock_move.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/stock_account/models/stock_move.py)
- Inventory Loss location's Loss Account: "To exclude inventory adjustments from the Variation account at closing, configure an Inventory Adjustment location account (Inventory Loss location type)". Under perpetual, the valuation account "updates immediately in real time once the move is completed". — [Odoo 19 docs: Inventory valuation](https://github.com/odoo/documentation/blob/19.0/content/applications/finance/accounting/get_started/inventory_valuation.rst)
- `stock_barcode` is absent from the odoo/odoo 19.0 repo, so it is **EE**. — [odoo/odoo 19.0 addons](https://github.com/odoo/odoo/tree/19.0/addons)
- **Expiry**: product fields Expiration, Best Before, Removal and Alert dates. "To sell perishable products with expiration dates, the Removal Strategy for the Location… must be set to FEFO". Removal strategies can also be set on Product Categories. — [Odoo 19 docs: Expiration dates](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/inventory/product_management/product_tracking/expiration_dates.rst)

### Inferences
- **Two-person blind count (brief Phase 11):** assign the count to counter A with *Show Expected Quantity* off. Counter B verifies, or enters a second count on a printed or Excel sheet. A manager (not the storekeeper) applies the count. Done By and Reference give the separation-of-duties evidence. Odoo has no native "two independent counts then reconcile" step, so the second count must be on paper or Excel and compared by script before applying. [inference]
- **Date at count date:** the Accounting Date sets the **journal entry date**, but the quantity difference is computed against On Hand **at the time of applying**. Counts must therefore be applied **before service resumes** (or before any further moves), otherwise the difference includes later sales. The `is_outdated` warning helps. Recommendation: count after close, apply the same night, set Accounting Date = count date, then set the inventory lock date. [inference from code]
- **Import counts:** the Physical Inventory list is a standard list view, so Odoo's generic import (Product, Location, Counted Quantity) applies. A specific 19 doc page for count import was not found. [UNVERIFIED for 19]
- Lots/expiry only for items where it adds value (dairy, marinated meat batches). Tracking every ingredient by lot adds POS friction.

### Gaps
- No 19-specific doc for importing counted quantities was found.
- The barcode app's count workflow in 19 was not reviewed (EE).

---

## Q6. Scrap with reason tags, waste location, reordering rules/par levels, purchase approval, vendor pricelists, 3-way match

### Takeaway
Scrap with **reason tags** (`stock.scrap.reason.tag`), a dedicated **Inventory Loss** waste location with its own loss account, **Min/Max reordering rules** (par levels), **two-step PO approval** above an amount, PO locking, vendor pricelists, and the **received-quantities bill control policy** are all CE. **3-way matching** (blocking payment until goods are received) is a separate module `account_3way_match`, which is **EE**.

### Cited Findings
- Scrapping moves goods "from physical inventory and placing them in a virtual Inventory Loss location". The default scrap location is *Inventory adjustment*. You can create a dedicated *Inventory Loss* location with a **Loss Account** "to ensure that products scrapped to this location show up in the Profit and Loss". Scrap orders have an optional Scrap Reason and a "Replenish Quantities" checkbox. — [Odoo 19 docs: Scrap inventory](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/scrap_inventory.rst)
- Code: `stock.scrap.scrap_reason_tag_ids` (Many2many to `stock.scrap.reason.tag`) and `should_replenish`. — [stock/models/stock_scrap.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/stock/models/stock_scrap.py)
- Reordering rules: Product, Location, **Min** (trigger when forecast falls below it), **Max**, plus optional Trigger (auto/manual), Preferred route, Vendor, BoM and Multiple. Buy route creates an RFQ, Manufacture creates an MO. Odoo uses the top vendor in the vendor pricelist. — [Odoo 19 docs: Reordering rules](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/reordering_rules.rst)
- Code: `purchase` company fields `po_double_validation` ('one_step' / 'two_step' "Get 2 levels of approvals to confirm a purchase order"), `po_double_validation_amount` (default 5000), and `po_lock` ("Confirmed purchase orders are not editable"). — [purchase/models/res_company.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/purchase/models/res_company.py)
- Bill control policy on the product: *On ordered quantities* or *On received quantities* ("a bill is only created after all (or part) of the total order has been received"). "The 3-way matching feature is only intended to work with the Bill Control policy set to Received quantities." It is enabled at Purchase → Settings → Invoicing → 3-way matching. — [Odoo 19 docs: Manage vendor bills](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/purchase/manage_deals/manage.rst); [Odoo 19 docs: Control bills](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/purchase/manage_deals/control_bills.rst)
- Code: the setting `module_account_3way_match` installs `account_3way_match`, which is absent from odoo/odoo 19.0, so it is **EE**. — [purchase/models/res_config_settings.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/purchase/models/res_config_settings.py)
- Vendor pricelists live on the product's Purchase tab and define the purchase UoM and price. — [Odoo 19 docs: Vendor pricelists](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/purchase/products/pricelist.rst); [uom.rst (19.0)](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/inventory/product_management/configure/uom.rst)
- Doc inconsistency: the Control bills page says the default for Goods is "On delivered quantities", while the options listed are ordered/received. — [control_bills.rst (19.0)](https://github.com/odoo/documentation/blob/19.0/content/applications/inventory_and_mrp/purchase/manage_deals/control_bills.rst)

### Inferences
- Waste design: create a "Food Waste" location (type Inventory Loss) with Loss Account "Food waste expense". Add reason tags: Spoiled/expired, Over-production, Dropped/burnt, Returned by guest, Staff meal (or a separate "Staff Meals" loss location with its own account), Comp/complimentary. Each tag then gives a waste report by reason.
- Purchase controls in CE: two-step approval above an amount set by the Finance Manager, lock confirmed POs, and "On received quantities" bill control for all food Goods. Without EE `account_3way_match`, compare billed vs received by script (or with the Purchase "Billing status" filter).

### Gaps
- Whether Purchase approval can be tiered per user, or only by one company-wide threshold, beyond the two levels above. Finer approval would need Studio approval rules (EE/Custom plan). [UNVERIFIED for 19 detail]

---

## Q7. Accounting controls in 19: lock dates, audit trail, analytic plans/distribution models, budgets; CE vs EE

### Takeaway
Odoo 19 has five lock dates (Sales, Purchase, Tax return, Everything/fiscal year, and an **irreversible Hard Lock**) with time-limited exceptions. It also has a **Restrictive Audit Trail** option, SHA-256 hash chaining of posted entries per journal, analytic plans with mandatory applicability and distribution models, and analytic/financial budgets. The lock-date and audit-trail fields are in CE `account`. The Lock Dates screen, the budget module (`account_budget`) and the full Accounting app (`account_accountant`) are EE.

### Cited Findings
- Code: `res.company` fields `fiscalyear_lock_date`, `tax_lock_date`, `sale_lock_date`, `purchase_lock_date` and `hard_lock_date`, with per-user computed variants (exceptions). — [account/models/company.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/account/models/company.py)
- "Lock Everything" prevents modifying posted entries dated on or before the lock date, and posting new ones there (the accounting date is auto-moved to the day after). It is set at Accounting → Accounting → Lock Dates. Administrators can create exceptions "for me" or "for everyone", with a duration and a reason. The **Hard Lock** "is irreversible to ensure inalterability". — [Odoo 19 docs: Year-end closing](https://github.com/odoo/documentation/blob/19.0/content/applications/finance/accounting/reporting/year_end.rst)
- Code: `restrictive_audit_trail` ("Enable this option to prevent deletion of journal item related logs") and `force_restrictive_audit_trail` (forced for some localisations). — [account/models/company.py (19.0) ~line 259](https://github.com/odoo/odoo/blob/19.0/addons/account/models/company.py)
- Data inalterability: SHA-256 hash of name, date, journal, company, debit, credit, account and partner, chained to the previous entry's hash. Enabled per journal via "Secure posted entries with hash" or a secure-entries wizard. — [Odoo 19 docs: Data inalterability check report](https://github.com/odoo/documentation/blob/19.0/content/applications/finance/accounting/reporting/data_inalterability.rst)
- Analytic plans: Parent, **Default Applicability** (Optional / **Mandatory**: "The entry cannot be confirmed if no analytic account is selected" / Unavailable), and Applicability lines by domain, account prefix and product category. "The analytic distribution is prefilled based on the applicability and the analytic distribution models". — [Odoo 19 docs: Analytic accounting](https://github.com/odoo/documentation/blob/19.0/content/applications/finance/accounting/reporting/analytic_accounting.rst)
- Stock moves create analytic lines (`_create_analytic_move`, `_get_analytic_distribution`). — [stock_account/models/stock_move.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/stock_account/models/stock_move.py)
- Budgets: analytic budgets (by analytic account) and financial budgets (by GL account), enabled via Accounting → Settings → Budget Management. — [Odoo 19 docs: Budgets](https://github.com/odoo/documentation/blob/19.0/content/applications/finance/accounting/reporting/budget.rst)
- Code: the settings `module_account_budget` and `module_account_accountant` install modules that are absent from odoo/odoo 19.0, so both are **EE**. — [account/models/res_config_settings.py (19.0)](https://github.com/odoo/odoo/blob/19.0/addons/account/models/res_config_settings.py)

### Inferences
- Month-end routine: post the stock closing entry, then set Sales and Purchase lock dates and Lock Everything to month-end. Set the Tax lock after the ZATCA VAT return is filed. Use the Hard Lock only after the annual audit, because it cannot be undone.
- Enable Restrictive Audit Trail and hash on the Sales, POS and Misc journals from day one.
- One analytic plan, "Outlet/Channel" (Dine-in, Takeaway, Delivery-platform X), marked Mandatory for revenue and COGS account prefixes, supports per-platform reconciliation and margins.
- Lock dates are CE fields, but the friendly Lock Dates screen and the accounting reports are in EE Accounting. On CE the dates would be set via Settings, debug mode or a script. [UNVERIFIED for 19]

### Gaps
- Which menus or screens for lock dates and the audit trail exist in CE-only Invoicing was not confirmed.
- Analytic distribution model fields in 19 (partner, product, product category, account prefix, company) were not read in detail.

---

## Q8. Hosting limits: Odoo Online vs Odoo.sh vs on-premise; Studio, automation, server-action Python, JSON-2 API; pricing 2026

### Takeaway
**Odoo Online** runs standard apps only: no custom or App Store modules. Studio and Automation Rules, including **"Execute Code" Python actions**, run there. Studio forces the **Custom** plan. The **external JSON-2 API** (new in 19) is **available only on the Custom plan**, and API keys last at most 3 months. **Odoo.sh** (Custom plan + hosting fee) and **on-premise** (Custom plan for EE, or free CE) allow custom and third-party modules. Secondary sources (2026) put Standard at about USD 24.90–31.10 and Custom at about USD 37.40–46.80 per user per month, with Odoo.sh from about USD 42 per month.

### Cited Findings
- "Odoo Online is incompatible with custom modules or modules from the Odoo Apps Store." Online databases "can be used for long-term production or to thoroughly test Odoo, including customizations that do not require custom code". — [Odoo 19 docs: Odoo Online](https://github.com/odoo/documentation/blob/19.0/content/administration/odoo_online.rst)
- Moving on-premise to Online requires uninstalling all non-standard apps first. Online "intermediary versions" (e.g. 16.3) are not supported on Odoo.sh or on-premise, and must first be upgraded to the next major version before moving away from Online. — [Odoo 19 docs: Hosting](https://github.com/odoo/documentation/blob/19.0/content/administration/hosting.rst)
- **JSON-2 API**: "versionadded:: 19.0". "Access to data via the external API is only available on Custom Odoo pricing plans. Access to the external API is not available on One App Free or Standard plans." Authentication is a bearer API key. Keys cannot last more than three months and "must be rotated at least once every three months". — [Odoo 19 docs: External JSON-2 API](https://github.com/odoo/documentation/blob/19.0/content/developer/reference/external_api.rst)
- The legacy XML-RPC/JSON-RPC API is documented separately in 19 (`reference/external_rpc_api`). — [Odoo 19 docs: developer reference index](https://github.com/odoo/documentation/blob/19.0/content/developer/reference.rst)
- **Studio**: "Installing Studio in an Odoo database on the Standard pricing plan automatically triggers an upsell to the Custom pricing plan". On monthly contracts it switches automatically, and on yearly contracts an upsell order with a 30-day limit is created. — [Odoo 19 docs: Studio](https://github.com/odoo/documentation/blob/19.0/content/applications/studio.rst)
- **Automation rules, Execute Code**: an action to "execute Python code" with `env`, `model`, `record(s)`, `time/datetime/dateutil`, `float_compare` and `log()`. "Maintenance of custom code is not included in the Standard or Custom pricing plans and incurs additional fees." No statement restricts it to Odoo.sh or on-premise. — [Odoo 19 docs: Automation rules](https://github.com/odoo/documentation/blob/19.0/content/applications/studio/automated_actions.rst)
- Pricing (secondary, not official): Standard about USD 24.90/user/month (annual, first-year discount), about USD 31.10 afterwards. Custom about USD 37.40, rising to about USD 46.80. Custom adds Studio, Odoo.sh, external API, multi-company, and custom modules/code with Online, Odoo.sh or on-premise hosting. Odoo.sh about USD 42/month per project on top of licences. — [Glorium Technologies, "Odoo licensing" (updated 17 Jun 2026)](https://gloriumtech.com/odoo-licensing/)
- A second secondary source confirms that Custom adds Studio, multi-company and external API, and that Odoo.sh = Enterprise licence + hosting and supports custom modules, but gives no figures. Its dates are internally inconsistent (published 6 Dec 2026 vs "checked as of November 2026"). — [Activepieces, "Odoo Pricing 2026"](https://www.activepieces.com/blog/odoo-pricing-2026-plans-hosting-and-implementation.md)
- Official pricing pages (odoo.com/pricing, odoo.com/pricing-plan) exist but could not be fetched from this environment. — [odoo.com/pricing-plan](https://odoo.com/pricing-plan)
- Edition split confirmed from the CE repo (present = CE): `mrp`, `pos_mrp`, `pos_restaurant`, `stock_account`, `stock_landed_costs`, `purchase`. Absent (EE): `account_accountant`, `account_budget`, `account_3way_match`, `stock_barcode`, `pos_preparation_display`, `mrp_workorder`, `quality_control`. — [github.com/odoo/odoo 19.0 addons](https://github.com/odoo/odoo/tree/19.0/addons)

### Inferences
- **For this project:** on Odoo Online + Standard plan, the core design (POS + kits + MOs for prep + AVCO perpetual + counts + scrap tags + reordering + PO approval + lock dates) is **fully native**. EE features (Accounting app, 3-way match, Barcode, Kitchen Display, Budgets) are included in the paid Online plans because Online is Enterprise. **Studio, the JSON-2 API (needed for the project's Python check scripts) and any third-party POS-BoM module force the Custom plan.** Third-party modules also require Odoo.sh or on-premise.
- Python "Execute Code" automation runs on Online (sandboxed `safe_eval`). It can therefore add per-order packaging lines or flag variances without a custom module. Studio itself pushes the plan to Custom, though, so plan for that before relying on it. Whether automation rules (base_automation) without Studio are usable on Standard is **[UNVERIFIED]**.
- Scripts must use JSON-2 with API keys rotated at most every 3 months. Store them in `.env` and record the rotation in the runbook.
- Staging: on Online, duplicate the database (database manager) for testing. On Odoo.sh, use staging branches.

### Gaps
- Official 2026 prices in SAR and any regional pricing for Saudi Arabia were not obtained (odoo.com blocked).
- Whether the Standard plan permits Automation Rules with "Execute Code" without Studio is not stated in the 19 docs found.
- Odoo.sh 19 documentation content (the `administration/odoo_sh.rst` stub was only 348 bytes) and its worker/storage pricing were not retrieved.
- Odoo forum known issues for POS + kit deduction in 18/19 could not be read.
