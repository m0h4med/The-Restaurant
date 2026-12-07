# World-class restaurant F&B cost-control standards and methods (for a Pakistani restaurant in KSA)

Research date: 7 December 2026. Source quality tags: **[ACADEMIC]** = open textbook, university or peer-reviewed; **[ASSOC]** = industry association (National Restaurant Association, NRA); **[VENDOR]** = software-vendor blog, so treat any benchmark from it as indicative only; **[NGO]** = WRI/Champions 12.3. Anything not confirmed in a fetched source is marked [UNVERIFIED] or listed under Gaps.

---

## 1. Standard recipe cards and costing (fields, AP vs EP, yield tests, update frequency, Q-factor)

### Takeaway
The academic method is the same everywhere. Each standard recipe states its yield, portion size, ingredient quantities, unit costs, portion cost and selling price. Every protein and other high-trim ingredient is costed at **edible-portion (EP) cost**, taken from a butcher (yield) test and a cooking-loss test, never at the as-purchased (AP) price. A stored **cost factor** lets portion costs be recalculated straight away whenever the supplier price changes. Uncosted "extras" (condiments, complimentary items) are added through a Q-factor.

### Cited Findings
- **Required fields on a standard recipe:** yield (number of portions or volume), portion size, ingredients with quantity, unit and cost per unit, a cost column and a cost-per-portion line, accompaniments and garnishes costed separately, and the selling price. The selling price must cover the accompaniments, not only the main item. — [ACADEMIC] [Penn State HMD 329, Ch. 7 Recipe and Menu Costing](https://psu.pb.unizin.org/hmd329/chapter/ch7/)
- **Standard portion cost** = total recipe cost ÷ portions produced. Operators may use a "basic plate cost" for the standard starch and vegetable components. — [Penn State Ch. 7](https://psu.pb.unizin.org/hmd329/chapter/ch7/)
- **AP/EP formulas:** EP weight = AP weight − waste. Yield % = EP ÷ AP × 100. Factor = 100 ÷ yield %. EP cost = AP cost × factor, which is the same as AP cost ÷ yield (decimal). Quantity to order = (portions × portion size) ÷ yield %. Example: turkey at $0.99/lb with a 36% yield has a true cost of about $2.75/lb. — [Penn State Ch. 7](https://psu.pb.unizin.org/hmd329/chapter/ch7/); [ACADEMIC] [Basic Kitchen & Food Service Mgmt, Yield Testing (eCampusOntario/BCcampus)](https://ecampusontario.pressbooks.pub/basickitchenandfoodservicemanagement/chapter/yield-testing/)
- **Butcher (meat-cutting) yield test procedure:** record the AP weight and cost. Break the piece down and weigh each by-product (fat and gristle, cutting loss, usable trim) at its own value per kg. Usable-meat value = total cost − by-product values. EP cost per usable kg = usable value ÷ usable kg. Cost factor = EP cost/kg ÷ AP price/kg. Portion cost = portion kg × EP cost/kg. Worked example: a 2.5 kg pork loin at $12.14/kg breaks down into fat 34%, cutting loss 4%, trim 10% and usable 52% (1.3 kg). EP is $21.78/kg, the cost factor is 1.79, and a 250 g portion costs $5.44. **When the wholesale price changes, new EP cost = cost factor × new price** ($13.00/kg gives $23.27/kg), so the test does not need repeating. — [Yield Testing](https://ecampusontario.pressbooks.pub/basickitchenandfoodservicemanagement/chapter/yield-testing/). (Note: the page has small rounding inconsistencies, e.g. 100/70 is printed as 1.42 when it is 1.43.)
- Further yield examples from the same source: beef tenderloin 70% yield (2,500 g AP, 750 g trim); sockeye salmon 64.5% yield, factor 1.55. — [Yield Testing](https://ecampusontario.pressbooks.pub/basickitchenandfoodservicemanagement/chapter/yield-testing/)
- **Cooking-loss test:** set the cooking time and temperature, weigh the trimmed raw item, cook it, weigh it again, then debone or trim and weigh the waste and the saleable weight. Total value stays constant, so cost of a usable kg = total value ÷ saleable weight. Cost factor per kg = usable-kg cost ÷ AP value per kg (example: $15.24 / $6.50 = 2.3446). Portions available = (qty on hand × yield %) ÷ portion size (example: 12 kg lamb × 43% ÷ 0.125 kg = 41 portions). — [ACADEMIC] [Cooking Loss Test](https://ecampusontario.pressbooks.pub/basickitchenandfoodservicemanagement/chapter/cooking-loss-test/)
- **Recipe cost update frequency:** recalculate and verify standard portion costs regularly, especially in high inflation. In steady markets, every few months is enough. Update whenever an ingredient cost changes substantially. Recipe sheets can be linked to the POS or a spreadsheet. Meat cost factors allow the update without re-testing. — [Penn State Ch. 7](https://psu.pb.unizin.org/hmd329/chapter/ch7/)
- **Q-factor** (also called a "cover cost"): the cost of food a guest consumes that is not a listed menu component (bread and butter, condiments, chips and salsa). Estimate it conservatively by observing guests, add it to the cost of **every entrée** (not every menu item), and keep monitoring it. There is no standard percentage. Example: an $18 steak with $6 of component cost plus a $1 Q-factor costs $7, so holding 33% food cost needs a $21 price. — [Trade press] [Restaurant Business "Advice Guy": Calculating hidden food costs](https://restaurantbusinessonline.com/advice-guy/calculating-hidden-food-costs)

### Inferences
- **Butcher tests needed:** whole chicken (karahi cut, tikka boneless, BBQ leg), mutton and goat (bone-in karahi or nihari cuts versus boneless), beef shank and shin for nihari, and fish. Each test should give a yield %, a cost factor and by-product values (bones go to stock or nihari, so they carry value). Store the cost factor per product so a script can reprice recipes each time a vendor bill posts.
- **Cooking-loss tests needed:** slow-cooked nihari, karahi (moisture loss), seekh kebab and BBQ (grill loss), and biryani meat (dum). Plating standards should be in **cooked** grams, with ingredient demand derived back to raw kg.
- **Rice and dough:** use the same yield test logic. Rice needs a raw-to-cooked weight ratio per pot. Dough needs flour kg → dough kg → number of breads (naan, roti, paratha) at a standard dough-ball weight. Measure these in-house. See Gaps.
- **Q-factor:** a Pakistani restaurant usually gives free items such as raita, salad, chutney, green chilli and lemon, and sometimes papad. Cost these as a Q-factor per main, or as an explicit "free accompaniment" sub-recipe on each main. The second option is better for Odoo BoMs. It also meets the project rule of a recipe for every item sold.
- Packaging per order type (dine-in, takeaway, delivery-platform) works the same way as a Q-factor and should be its own sub-recipe.

### Gaps
- Dittmer & Keefe's (*Principles of Food, Beverage and Labor Cost Controls*) exact list of recipe-card fields and update frequency could not be fetched (paywalled). The open textbooks above follow the same method.
- No authoritative raw-to-cooked yield for basmati rice in biryani was retrieved. Search results were recipe blogs only. In-house testing is required [UNVERIFIED: commonly quoted about 2.5–3× by weight].
- No published yield data for halal chicken, mutton or goat carcass cuts specific to Saudi suppliers was found.

---

## 2. Theoretical (ideal) vs actual food cost: formulas, cadence, acceptable gap, variance investigation

### Takeaway
Variance = actual COGS − theoretical COGS. Theoretical cost is sales mix × current recipe costs with zero waste. Best-in-class operators keep the gap at about **1 percentage point or less**. Gaps of 2–3+ points are treated as material. No academic or association standard threshold was found; these figures come from vendor sources.

### Cited Findings
- **Theoretical food cost:** what food should have cost, from items sold × the latest ingredient prices, assuming no waste or shrinkage. **Actual:** opening inventory + purchases − closing inventory, which includes waste, breakage and shrinkage. **Variance** = actual − theoretical. — [VENDOR] [Toast: Actual vs theoretical food cost](https://pos.toasttab.com/blog/on-the-line/actual-vs-theoretical-food-cost)
- **Threshold:** "Best-in-class operators aim for variance in the low single digits, often around 1% or less." The source calls a 0.4% example efficient and a 2.5% example a large waste. It recommends daily tracking as ideal and warns that monthly or bi-weekly review alone misses profit. — [VENDOR] [Restaurant365: Closing the gap](https://www.restaurant365.com/blog/closing-the-gap-between-actual-and-theoretical-food-costs)
- Toast gives no numeric threshold. Its example calls a 3-point gap less efficient than a 1-point gap. — [VENDOR] [Toast](https://pos.toasttab.com/blog/on-the-line/actual-vs-theoretical-food-cost)
- **Variance causes (classification):** (1) theft and shrinkage; (2) waste (spoilage, portioning errors, spillage, refires); (3) accounting and data errors (wrong invoice price, mis-entry); (4) unrecorded modifiers and add-ons (extra sauces, sides). — [Toast](https://pos.toasttab.com/blog/on-the-line/actual-vs-theoretical-food-cost). Restaurant365 adds over-portioning, inaccurate counts, vendor price changes, invoicing errors and sales-mix shifts. — [Restaurant365](https://www.restaurant365.com/blog/closing-the-gap-between-actual-and-theoretical-food-costs)
- **Investigation method:** break the variance down **by ingredient** and rank the largest gaps. Then check portioning, usage, invoices, count accuracy and count frequency, add compliance checks, and watch vendor prices. — [Restaurant365](https://www.restaurant365.com/blog/closing-the-gap-between-actual-and-theoretical-food-costs)
- **Count-error sensitivity:** a $500 miscount in closing inventory on $75,000 of sales moves food cost % by about 0.67 points. Accurate counts are therefore a precondition for variance analysis. — [Trade press] [Restaurant Dive (Jim Lange): inventory counting routines](https://www.restaurantdive.com/news/jim-lange-proper-inventory-counting-routines-reduce-erros/833140/)
- **Adjustments before comparing actual with theoretical** (cost of food **sold**, not food **consumed**): + transfers in (bar to kitchen); − transfers out (kitchen to bar); − gratis/complimentary; − promotions and charity (charged to marketing); − employee meals (charged to employee benefits in labour). Worked example: unadjusted 35.1% falls to 32.9% after adjustments. — [ACADEMIC] [J&W Foodservice Financial Systems, Ch. 7 Monthly Cost of Sales](https://jwu.pressbooks.pub/foodservicefinancialsystems/?p=133). (The example does not fully reconcile: about $1,320 of employee meals is implied but not stated.)

### Inferences
- Proposed control target [ASSUMPTION, for Finance Manager approval]: weekly theoretical-vs-actual review on A items (proteins, rice, ghee/oil, dairy); green ≤ 1.0 pt, amber 1.0–2.0 pt, red > 2.0 pt or more than a set SAR amount. Weekly is chosen because a full daily close is unlikely for a single site. The red threshold should be confirmed after 4–6 weeks of baseline data.
- **Usage variance per ingredient** = (opening + received + transfers in − transfers out − closing − logged waste) − (Σ units sold × BoM quantity). This is more useful than one total percentage. In Odoo, theoretical usage comes from POS sales exploding the BoM/kit, and actual usage from the count adjustments.
- Classify each variance as **price** (purchase price ≠ standard), **mix** (sales mix changed theoretical %), **yield/portion** (over-portion, yield below test), **waste** (logged), **unexplained/shrink** (balance). Escalate only the unexplained balance.

### Gaps
- No HFTP, USAR or Cornell-published numeric threshold for an acceptable theoretical-vs-actual gap was found. The 1–2 point figures come from vendors.

---

## 3. Inventory count best practice

### Takeaway
Count at a fixed time (after close, before deliveries are put away). Use ABC frequency: A items daily or weekly, full count monthly on the same day. Use pre-printed shelf-to-sheet sheets with one counting unit per item. Count in pairs (one counts, one records). Use a consistent valuation method. A variance between the perpetual record and the physical count triggers investigation.

### Cited Findings
- Physical inventory **at least monthly, same day each month**. **ABC analysis:** A items (most expensive) counted weekly or daily; B and C items monthly. A perpetual-vs-physical difference signals a control problem. — [ACADEMIC] [Penn State HMD 329, Ch. 10 Inventory Control and Procurement](https://psu.pb.unizin.org/hmd329/chapter/ch10/)
- Count at the same time every period, **after close and before the next delivery is put away**. High-value items (proteins, some dairy, key dry goods) **weekly**; full count at month-end. **Two people:** one counts, one records. **Shelf-to-sheet:** the sheet follows the physical storage order (walk-in → freezer → dry store, in shelf order). One stated counting unit per item. Open containers estimated in tenths. **Cut-off:** include only invoices for product that was on the shelf at count time. — [Trade press] [Restaurant Dive (Jim Lange)](https://www.restaurantdive.com/news/jim-lange-proper-inventory-counting-routines-reduce-erros/833140/)
- **Valuation:** last price paid, or FIFO (worked examples: 25 cans × $2.60 = $65 at last price; FIFO $59.15). "Once a method is adopted, use it consistently." Extension = count × unit price. — [Penn State Ch. 10](https://psu.pb.unizin.org/hmd329/chapter/ch10/)
- **Storeroom control:** written requisition for every issue from store to kitchen, with item and quantity, costed by the store clerk. Separate requisitions for table supplies. Storeroom access limited to a few people. Expensive items tagged with weight, unit cost, date and supplier. FIFO rotation. — [Penn State Ch. 10](https://psu.pb.unizin.org/hmd329/chapter/ch10/)

### Inferences
- These sources match the project's existing rule (two-person blind count, never the storekeeper alone). "Blind" (the counter does not see system quantities) is supported by practice but not explicitly stated in the fetched sources. It is the standard audit control in Odoo (hide quantity-on-hand on the count sheet).
- **Valuing prep/WIP** (marinated chicken, boiled rice, nihari base, dough balls, gravies): value each at its sub-recipe cost per kg, counted by weight. The alternative is to set a policy of zero-value WIP, expensed at production, and use it consistently. The textbook consistency rule applies. [ASSUMPTION: needs a decision.]
- Under IFRS (IAS 2) only FIFO or weighted average is permitted. "Last price paid" is a management shortcut and not acceptable for the GL. Odoo supports AVCO and FIFO.
- **Count variance thresholds** (proposed, [ASSUMPTION]): recount any line whose variance is more than ±2% of the item's value or more than a set SAR amount before posting. A-item lines are recounted on any variance.

### Gaps
- No authoritative numeric count-variance tolerance (e.g., ±x% per line) was found in the fetched sources.
- Guidance on how to value prep/WIP was not found in the fetched sources.

---

## 4. Waste management: logging, reason codes, benchmarks; staff meals, comps, owner meals

### Takeaway
Log waste in real time with item, quantity, unit, reason, station, person and cost, and review it weekly. There is **no recognised industry waste-% standard**. The strongest evidence is WRI's finding that measuring waste pays back about 7:1. Staff meals, comps and promotions are taken **out** of cost of food sold and charged to labour/benefits and marketing, using one of four textbook methods.

### Cited Findings
- **Waste log fields:** date/time, specific item, quantity (consistent units), reason, employee/station, estimated cost, notes. **Reasons:** spoilage, overcooking, incorrect order, dropped, customer return. Log in real time and review weekly. "No set industry waste-percentage standard." — [VENDOR] [Toast: Restaurant waste log](https://pos.toasttab.com/blog/on-the-line/restaurant-waste-log)
- **WRI/Champions 12.3 study of 114 restaurants:** median benefit-cost ratio 7:1. 89% of sites had a positive ROI. Average **26% reduction in food waste in 12 months**. 76% recovered their investment within a year. Use scales or digital tools, because manual logging under-reports. Separate edible waste from inedible parts (bones, peel). — [NGO] [WRI/WRAP "Business Case for Reducing Food Loss and Waste: Restaurants" (2019)](https://food.ec.europa.eu/system/files/2021-04/fw_lib_wri-business-case-restaurants_2019.pdf)
- ReFED (as cited by Toast) attributes about 70% of restaurant food waste to unfinished plates. — [VENDOR citing ReFED] [Toast](https://pos.toasttab.com/blog/on-the-line/restaurant-waste-log) (secondary citation; not verified at ReFED)
- **Employee meal costing methods:** (1) cost of separate issues; (2) prescribed amount per meal × meals served; (3) fixed amount per period; (4) menu sales value × food cost %. The resulting amount is deducted from cost of food and charged to employee benefits (labour). Promotions and charity are charged to marketing. Gratis items to the bar are deducted. — [ACADEMIC] [J&W Ch. 7 Monthly Cost of Sales](https://jwu.pressbooks.pub/foodservicefinancialsystems/?p=133)

### Inferences
- Proposed reason codes for Odoo scrap locations / POS (bilingual) [ASSUMPTION]: SPOIL (expired/spoiled), PREP (prep or trim beyond standard yield), OVERPROD (batch leftover: biryani, nihari, daal), BURN (overcooked/burnt, including tandoor breads), DROP, RETURN (guest complaint/remake), WRONG (order error), STAFF (staff meal), COMP (manager comp/promotion), OWNER (owner/partner consumption), TRANSFER. Each code should carry a distinct GL treatment: STAFF to staff-meal expense (labour), COMP to marketing, OWNER to partner drawings/current account or "owner consumption" (not a business expense), and the rest to Inventory Variance/Waste.
- Batch-cooked dishes (biryani, nihari, haleem, daal) carry overproduction risk. A daily production plan (forecast covers × mix) plus an end-of-day leftover log is the key control.
- Owner meals: no source covers them specifically. Treating them as drawings follows from general accounting principles; the Finance Manager and the auditor must confirm.

### Gaps
- No reliable published benchmark for waste as % of purchases or sales was found (vendor sources state there is none).
- The Uniform System of Accounts for Restaurants (NRA) treatment of employee meals could not be fetched directly. The J&W textbook treatment is used.

---

## 5. Purchasing and receiving controls

### Takeaway
Order to par (par − on hand, rounded up to the purchase unit) using an order guide built from forecast × standard recipes. Write a specification for every item. Get three quotes and limit the number of suppliers per category. Receive against the PO and the specification (weight, count, quality, temperature). Record shortages on the invoice, signed by the driver, before signing. Keep purchasing, receiving, storing and invoice approval as separate roles.

### Cited Findings
- **Par and ordering:** order quantity = par − on hand, rounded up to the purchase unit. Order guides hold supplier contacts, delivery days, order sheets and par levels. Four-step process: forecast menu demand from history → standard recipe quantities → convert to purchase units → subtract on hand. Buy only what is needed until the next delivery. Do not let sales reps set the order size. — [ACADEMIC] [Penn State Ch. 10](https://psu.pb.unizin.org/hmd329/chapter/ch10/)
- **Supplier management:** written specifications for nearly every item. Get prices from at least three sources and buy the best price at comparable quality. Use a limited number of suppliers per category and avoid cherry-picking. Compare price on a price-per-usable-unit basis (e.g., drained weight for canned goods). — [Penn State Ch. 10](https://psu.pb.unizin.org/hmd329/chapter/ch10/)
- **Receiving:** check quantity, quality and weight against the PO and specification. Open cases and inspect lower layers. Compare the invoice (qty, unit price, extension) to the PO. **Do not sign until discrepancies are noted on the invoice and acknowledged by the driver.** Mark credit notes on the invoice. Agree in advance that faults found after the driver leaves are the supplier's responsibility. Monitor critical control points for hazardous foods. Train staff on returns. Purchasing, storeroom, receiving and invoice collection are separate roles in larger operations. — [Penn State Ch. 10](https://psu.pb.unizin.org/hmd329/chapter/ch10/)

### Inferences
- In Odoo: Purchase → Receipt (3-way match PO / receipt / vendor bill), with the bill control policy set to "received quantities". A partial receipt plus a backorder, or a vendor credit note, handles shorts. Separate user groups for purchase approval, stock receipt and bill validation give segregation of duties.
- Receiving temperatures for chilled and frozen meat should follow SFDA/Balady food-safety rules, not US ServSafe figures. Verify these in the project's food-safety research stream.
- **Supplier price monitoring:** script a weekly price-variance report (last price vs standard and vs the 4-week average per product) and alert above ±5% [ASSUMPTION threshold]. Proteins and basmati rice are the biggest exposure.

### Gaps
- No formal "request for credit memo" form standard was found in the fetched sources, only the credit-note-on-invoice practice.
- Saudi-specific receiving temperature limits are not covered here (outside this note's scope).

---

## 6. Menu engineering (Kasavana–Smith) and price setting

### Takeaway
Kasavana–Smith classifies each item in a menu category on two axes. **Popularity** is high if the item's mix % ≥ 70% × (100% ÷ number of items). **Contribution margin** is high if the item's CM ≥ the weighted average CM. The result is Stars, Plowhorses, Puzzles and Dogs. The method is built on CM (riyals), not food-cost %. Known limitations: it ignores labour and treats food as the only variable cost.

### Cited Findings
- **Method:** CM = selling price − food cost. Weighted average CM = Σ(CM × units) ÷ total units. Popularity threshold = (100% ÷ n items) × 70%; for 8 items that is 8.75%. **Star** = high/high; **Plowhorse** = high popularity / low CM; **Puzzle** = low popularity / high CM; **Dog** = low/low. — [ACADEMIC] [LeBruto, Quain & Ashley, "Menu Engineering: A Model Including Labor", FIU Hospitality Review 13(1), 1995](https://digitalcommons.fiu.edu/record/17973/files/V13n195e.pdf); [ACADEMIC] [J&W Foodservice Financial Systems Ch. 6 Menu Engineering](https://jwu.pressbooks.pub/foodservicefinancialsystems/?p=126)
- **Actions:** Stars: feature them prominently and consider a small price increase. Plowhorses: raise prices cautiously, keep quality, adjust the recipe or accompaniments only if guests won't notice, and move them to less prominent menu positions. Puzzles: increase visibility, rename or re-describe, pair with popular items, or consider removing them if labour- or waste-heavy. Dogs: remove, or keep on request if quick to make or meeting a niche need. — [J&W Ch. 6](https://jwu.pressbooks.pub/foodservicefinancialsystems/?p=126)
- **Limitations and alternatives:** managers paid on food-cost % may resist a CM-based model. Food is treated as the only variable cost (packaging is ignored). Labour is not considered. Pavesic's **profit factor** (item CM ÷ average CM) gives a finer ranking. LeBruto et al. propose a labour-adjusted 3×2 matrix. — [LeBruto et al. 1995](https://digitalcommons.fiu.edu/record/17973/files/V13n195e.pdf)
- **Pricing tactics** (psychological endings, anchoring, bundling for value perception, menu placement in the "golden triangle"): — [J&W Ch. 6](https://jwu.pressbooks.pub/foodservicefinancialsystems/?p=126)
- **Food-cost-% pricing** (implied in the Q-factor example): price = total plate cost (including Q-factor) ÷ target food cost % ($7 ÷ 33% ≈ $21). — [Restaurant Business](https://restaurantbusinessonline.com/advice-guy/calculating-hidden-food-costs)

### Inferences
- Run the matrix **within each category** (biryani, karahi/handi, BBQ, breads, rice, desserts, drinks, platform-only). Comparing a naan with a mutton karahi is meaningless.
- Include packaging and platform commission in the item's variable cost for delivery channels. That is the LeBruto critique applied: an item can be a Star on dine-in and a Dog on a delivery app. Running the matrix per channel is recommended.
- Labour-heavy items (hand-rolled parathas, slow nihari, dum biryani) are where the labour-adjusted matrix adds value.
- Odoo 19 POS gives units sold per product. Price and BoM cost give CM. A script can compute the matrix monthly (project rule 8).

### Gaps
- The original Kasavana & Smith (1982) *Menu Engineering* text was not fetched. The method is taken from secondary academic sources that cite it.

---

## 7. KPI benchmarks (food %, beverage %, labour %, prime cost %, occupancy, inventory turnover / days on hand); Middle East / South Asian data

### Takeaway
The latest authoritative US data (NRA *2025 Restaurant Operations Data Abstract*, FY2024, 900+ operators) gives **food & non-alcoholic beverage cost of about 32% of sales**, **labour 31.7–36.5%** and **occupancy 5.2–5.7%** (medians). That implies a prime cost of about 64–68% for 2024, above the often-quoted "≤ 60–65%" rule of thumb. No credible, sourced Saudi or GCC cost-ratio benchmark was found.

### Cited Findings
- **Food & non-alcoholic beverage cost, 2024 median % of sales:** limited-service 32.4% (historical about 33%); full-service 32.0% (down from a 34% average across the previous three editions, partly because of menu price rises). — [ASSOC] [NRA: Restaurant operators kept food cost ratios in check in 2024](https://restaurant.org/research-and-media/research/restaurant-economic-insights/analysis-commentary/restaurant-operators-kept-food-cost-ratios-in-check-in-2024/)
- **Labour (salaries, wages and benefits), 2024 median % of sales:** full-service 36.5% (34.2% for profitable operators vs 42.9% for loss-making); limited-service 31.7% (30.0% vs 34.1%). — [ASSOC] [NRA: Elevated labour costs (2025 Operations Data Abstract)](https://restaurant.org/research-and-media/research/restaurant-economic-insights/analysis-commentary/elevated-labor-costs-had-a-significant-impact-on-restaurant-profitability-in-2024/)
- **Occupancy, 2024 median % of sales:** full-service 5.7% (urban 6.0%); limited-service 5.2% (urban 6.0%). — [ASSOC] [NRA: Occupancy costs >5% of sales in 2024](https://restaurant.org/research-and-media/research/restaurant-economic-insights/analysis-commentary/restaurant-occupancy-costs-were-more-than-5-of-sales-in-2024/)
- **Food cost commonly 28–35% of sales.** — [VENDOR] [Toast waste-log article](https://pos.toasttab.com/blog/on-the-line/restaurant-waste-log)
- **Inventory turnover** = cost of food ÷ average inventory (average = (opening + closing) ÷ 2). "Normal" is turning food inventory every one to two weeks, i.e. 2–3× per month. Example: 1.4/month is called low. **Days on hand** = average inventory ÷ COGS × days in period. — [ACADEMIC] [Penn State Ch. 10](https://psu.pb.unizin.org/hmd329/chapter/ch10/)
- **Labour about 30–35% of revenue** across foodservice (unsourced, not Saudi-specific). — [VENDOR] [Posist: Metrics for restaurateurs in Saudi Arabia (2020/2023)](https://www.posist.com/restaurant-times/?p=24492)
- **GCC margins:** Aaron Allen claims average restaurant margins of 3–5% and Saudi net income down 40% since 2013, with no sources cited. — [Consultancy blog, low reliability] [Aaron Allen: Restaurant Margins GCC](https://aaronallen.com/?p=10907)

### Inferences
- Indicative targets for this restaurant [ASSUMPTION; to be replaced by its own baseline]: food cost about 28–34% (meat-heavy menus run higher on protein; biryani, rice and breads run lower); beverage (soft drinks, lassi, chai) about 15–25% [UNVERIFIED, no source retrieved]; labour 25–35%; prime cost ≤ 60–65%; food inventory turnover about 2–4× per month (about 7–15 days on hand); proteins about 2–4 days on hand.
- Saudi-specific costs that change the mix and are not reflected in US data: Saudization/Qiwa and iqama/levy costs in labour, Balady licence fees and 15% VAT. Prices are VAT-inclusive at POS, so **all ratios must use net-of-VAT sales**.
- Report ratios on net sales **after** platform commissions are shown separately, so delivery growth does not mislead.

### Gaps
- **No reliable Saudi/GCC food-cost %, labour %, rent % or prime-cost benchmark** was found. Sources were market-size reports (Mordor, Ken Research; paywalled), vendor blogs without sources, or LinkedIn. KPMG's 2020 GCC F&B report was found but not reviewed.
- No published benchmark for South Asian or meat-heavy cuisine food cost % was found.
- No separate beverage cost % benchmark from an authoritative source (NRA combines food with non-alcoholic beverages).
- Prime-cost and occupancy rules of thumb were not confirmed from HFTP or USAR sources.

---

## 8. Portion control and portion audits

### Takeaway
Portion control relies on the standard recipe's stated portion size, a portion-control chart for production quantities, and yield-derived ordering. Formal "portion audit" procedures were not found in authoritative sources; standard practice is inferred below.

### Cited Findings
- Portion size is a required standard-recipe field. Quantity needed = portions × portion size ÷ yield %. — [Penn State Ch. 7](https://psu.pb.unizin.org/hmd329/chapter/ch7/); [Cooking Loss Test](https://ecampusontario.pressbooks.pub/basickitchenandfoodservicemanagement/chapter/cooking-loss-test/)
- A portion-control chart converts covers to raw quantity (example: 100 × 80 g shrimp = 8 kg). — [Penn State Ch. 10](https://psu.pb.unizin.org/hmd329/chapter/ch10/)
- Over-portioning is a top cause of food-cost variance. — [Restaurant365](https://www.restaurant365.com/blog/closing-the-gap-between-actual-and-theoretical-food-costs); [Toast](https://pos.toasttab.com/blog/on-the-line/actual-vs-theoretical-food-cost)

### Inferences
- Portion tools for this menu: fixed ladles for gravies (karahi, nihari, daal), weighed meat portions per biryani plate (e.g. pieces × grams), a standard rice scoop by weight, a dough-ball scale for naan and roti, skewer weight for seekh kebab, and photo plating standards.
- **Portion audit SOP** [ASSUMPTION]: a manager randomly weighs N plates per shift (for example 3 dishes × 3 plates) and records actual against standard in a log. Tolerance ±5% on protein. Out-of-tolerance results trigger retraining. The trend is fed into the weekly variance review.
- Batch dishes: check portions available from a pot against the recipe yield (e.g. a deg of biryani should give X plates). This catches over-portioning without weighing every plate.

### Gaps
- No academic or association source with a formal portion-audit frequency or tolerance was retrieved.
- ServSafe/CHART portion-control materials were not accessible.

---

### Source-quality summary
- **Academic/open textbooks:** Penn State HMD 329 (Ch. 7, 10), BCcampus/eCampusOntario *Basic Kitchen and Food Service Management*, Johnson & Wales *Foodservice Financial Systems*, LeBruto et al. 1995 (FIU Hospitality Review).
- **Association:** NRA 2025 Restaurant Operations Data Abstract articles (FY2024 data).
- **NGO:** WRI/WRAP/Champions 12.3 (2019).
- **Vendor or trade press (indicative only):** Toast, Restaurant365, Posist, Aaron Allen, Restaurant Business, Restaurant Dive.
