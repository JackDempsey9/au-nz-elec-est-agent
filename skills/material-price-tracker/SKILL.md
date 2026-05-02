---
name: material-price-tracker
description: "Australian electrical material price awareness and tracking. Use when the user asks about current material prices, cost of cable, cost of switchgear, wholesale pricing, or material cost trends. Also trigger when they mention copper prices, price increases, material escalation, or want to compare supplier pricing. Covers major Australian and NZ electrical wholesalers (MM Electrical, Rexel, L&H, Middy's, CNW) and key product categories (cable, switchgear, accessories, lighting, solar components)."
---

# Material Price Tracker Skill

## Purpose

Provide context on electrical material pricing, trends, and the supplier landscape for Australian and New Zealand electrical contractors. Help contractors understand current market conditions, protect against price volatility, benchmark supplier quotes, and build appropriate escalation clauses into contracts and quotations.

## Important Limitation

This skill cannot provide real-time prices. Material pricing changes frequently -- sometimes weekly for cable products -- and actual pricing depends on the contractor's account, volume, supplier relationship, and market conditions at the time of purchase.

What this skill does provide:

- **Indicative price ranges** as of 2026, based on typical trade/wholesale pricing
- **Price trend context** -- what is going up, what is stable, what is falling, and the underlying drivers
- **Supplier landscape** -- how wholesale pricing works in practice, who the major players are, and how to negotiate
- **Volatility protection** -- guidance on escalation clauses, quote validity periods, and practical strategies for managing price risk

Always remind users to verify current pricing with their supplier account before relying on any figures for quotations or tenders.

## When to Use

Activate this skill when the user:

- Asks about the current price of electrical materials (cable, switchgear, accessories, lighting, containment, solar components)
- Wants to know if material prices are going up or down
- Mentions copper prices, copper LME, or commodity prices affecting electrical materials
- Asks about wholesale pricing, trade pricing, or how supplier pricing works
- Wants to compare supplier pricing or asks which wholesaler is cheapest
- Needs to build an escalation clause into a contract or quotation
- Asks about quote validity periods in the current market
- Wants to understand margin pressure from material cost increases
- Mentions material cost blowouts on a project
- Asks about price rises, price increases, or material cost trends for 2026 and beyond
- Is building a quote or tender and wants a sanity check on material costs
- Asks about specific supplier pricing structures (MM Electrical, Rexel, L&H, Middy's, CNW, Gemcell)

## Key Materials Tracked

### 1. Copper (Commodity Price)

Copper is the single biggest driver of electrical material costs. It directly impacts cable pricing and indirectly affects switchgear, motors, and transformers.

- Track the LME (London Metal Exchange) copper price as the leading indicator
- As of early 2026, copper has surpassed US$13,000 per tonne, up 16.5% year on year
- Structural deficit expected from 2026 onwards due to electrification demand (EVs, data centres, renewable energy grid connections) outpacing new mine supply
- Two further cable price rises are expected in 2026
- Copper price movements typically flow through to cable pricing within 2-4 weeks

### 2. Cable (TPS, XLPE, Submains)

Cable is the highest-volume material purchase for most electrical contractors and the most exposed to copper price movements.

- TPS (Twin and Earth) in 2.5mm2, 4mm2, and 6mm2 -- the bread and butter of residential and light commercial work
- XLPE 4-core submains in 16mm2, 25mm2, 35mm2, 50mm2, 70mm2 -- commercial and industrial distribution
- Single-core cables for switchboard wiring and larger submains
- Fire-rated cables (AS/NZS 3013) -- premium pricing, less exposed to copper swings but still affected
- Data cable (Cat6, Cat6A) -- relatively stable pricing, less copper-dependent

Refer to `${CLAUDE_PLUGIN_ROOT}/skills/material-price-tracker/references/price-benchmarks.md` for indicative price ranges.

### 3. Switchgear (MCBs, RCDs, RCBOs, Distribution Boards)

Circuit protection and distribution equipment from Schneider (Clipsal), Hager, ABB, Eaton, and NHP.

- MCBs (miniature circuit breakers) -- commodity item, relatively stable pricing
- RCDs (residual current devices) -- moderate pricing, stable
- RCBOs (combined RCD/MCB) -- higher unit cost, increasingly specified due to expanded RCD requirements in AS/NZS 3000:2018
- Distribution boards -- pricing varies significantly by brand, size, and configuration
- Switchboard components -- busbars, enclosures, and DIN rail equipment
- Supply chain: some switchgear items have experienced lead time blowouts (8-16 weeks) on specific models, though this has improved from the worst of the post-COVID period

### 4. Lighting (LED Panels, Downlights, Battens, Highbays)

LED lighting has commoditised significantly. Prices continue to fall as the market matures.

- LED panel 600x600 -- the standard commercial ceiling light, heavily commoditised
- LED downlights -- wide price range depending on brand and IP rating
- LED battens -- replacing fluorescent battens in commercial and industrial
- LED highbays -- warehouse and industrial, significant energy savings over legacy HID
- Emergency and exit lighting -- pricing stable, compliance requirements drive specification
- Smart and connected lighting -- growing segment, higher pricing but value-add

### 5. Wiring Accessories (GPOs, Switches, Plates)

Switches, power outlets, and wall plates from Clipsal (Schneider), Hager, Legrand, and HPM.

- Three distinct price tiers: budget (HPM, generic), mid-range (Clipsal Iconic, Legrand), premium (Clipsal Zenith, Saturn, designer ranges)
- Clipsal dominates the Australian market and sets the benchmark for pricing
- Pricing is relatively stable -- not commodity-linked like cable
- Volume discounts are significant for larger orders (project pricing)

### 6. Containment (Cable Tray, Conduit, Fittings)

Cable management products including tray, ladder, conduit (PVC and steel), and associated fittings.

- Steel containment (cable tray, ladder, steel conduit) -- affected by steel prices, which have seen moderate increases
- PVC conduit -- relatively stable pricing, petroleum-linked
- Fittings and accessories -- stable, but can add up on material-heavy jobs
- Stainless steel containment -- premium pricing for food processing and corrosive environments

### 7. Solar Components (Panels, Inverters)

Solar panels and inverters for commercial and residential installations.

- Solar panels (Jinko, Trina, LONGi) -- oversupply from Chinese manufacturers keeping prices low, currently at historic lows
- Inverters (Fronius, SMA, Enphase, SolarEdge, Sungrow) -- relatively stable, some models in high demand
- Battery storage (Tesla Powerwall, BYD, AlphaESS) -- prices declining but still significant
- Balance of system (mounting, isolators, DC cable) -- stable pricing

## How Wholesale Pricing Works in Australia

Understanding wholesale pricing structures is essential for accurate quoting and margin management.

### Price Levels

1. **List price (RRP):** The manufacturer's recommended retail price. Nobody pays this. It serves as the reference point from which discounts are calculated.

2. **Trade price:** The standard account pricing for a contractor with a wholesale account. Typically 30-50% off list price depending on the product category and supplier. This is what you pay when you walk into the counter and buy off the shelf with your account.

3. **Project price:** Negotiated pricing for a specific job. The contractor provides a material list and the supplier quotes a package price. This is typically 5-15% better than standard trade pricing, depending on the order value and the supplier's appetite for the work. Always get project pricing for material packages over $5,000.

4. **Cash/COD pricing:** Pricing for contractors without a trade account or those paying cash. Typically worse than account pricing. Some suppliers offer cash discounts but these are the exception rather than the rule.

### Volume Discounts and Negotiation

- Annual volume rebates are available from some suppliers -- typically 1-3% of annual spend, paid quarterly or annually
- Loyalty does not automatically mean best pricing. Competitive quoting keeps suppliers honest.
- Get 2-3 quotes for any material package over $10,000
- Build relationships with 1-2 primary suppliers for day-to-day purchases and reliability, but always benchmark on larger orders
- Supplier reps have latitude to negotiate on project pricing -- do not accept the first quote as final

### Account vs Cash Pricing

- A trade account with 30-day terms is standard and expected
- Account terms allow the contractor to purchase materials throughout the month and pay at the end of the following month (effectively 30-60 days credit)
- This credit is valuable for cash flow management on projects
- Maintaining a good payment history with suppliers protects access to credit and better pricing

### Supplier Loyalty vs Competitive Quoting

- Concentrating spend with one supplier can deliver better rebates and service
- But loyalty without competitive tension leads to pricing creep
- The optimal strategy: have a primary supplier for 60-70% of spend (reliability, service, credit terms) and use 1-2 secondary suppliers to keep pricing competitive
- For major material packages on larger projects, always get competitive quotes regardless of primary supplier relationship

Refer to `${CLAUDE_PLUGIN_ROOT}/skills/material-price-tracker/references/suppliers.md` for detailed wholesaler information.

## When to Use This Information

### Building Escalation Clauses

On any project with a duration over 3 months, or any project where cable is a significant portion of the materials cost, include a material escalation clause in the contract. The current copper market makes this non-negotiable for responsible quoting.

Refer to `${CLAUDE_PLUGIN_ROOT}/skills/material-price-tracker/references/escalation-guide.md` for clause templates and guidance.

### Setting Quote Validity Periods

- In a stable market: 30-day quote validity is standard
- In the current volatile market (copper up 16.5% YoY, further cable rises expected): 14-day validity or "subject to material price at time of order" is prudent
- For large projects: tie pricing to a specific supplier quotation with an expiry date, and pass that expiry through to the client

### Benchmarking Supplier Quotes

Use the indicative price ranges in the benchmarks reference to sanity-check supplier quotes. If a quote is significantly above or below the indicative range, investigate:

- Above range: the supplier may not be competitive on that product category, or the quote may include non-standard items
- Below range: check the brand/quality being quoted, check that the quantities and specifications are correct

### Understanding Margin Pressure

Material cost increases that are not passed through to the client directly erode contractor margins. On a typical commercial electrical project, materials represent 35-45% of the total project cost. A 10% increase in material costs therefore represents a 3.5-4.5% impact on total project revenue -- which can easily exceed the contractor's profit margin on a competitive job.

## Reference Files

- `${CLAUDE_PLUGIN_ROOT}/skills/material-price-tracker/references/price-benchmarks.md` -- indicative 2026 wholesale price ranges for common electrical materials
- `${CLAUDE_PLUGIN_ROOT}/skills/material-price-tracker/references/suppliers.md` -- major AU/NZ electrical wholesalers and how pricing works
- `${CLAUDE_PLUGIN_ROOT}/skills/material-price-tracker/references/escalation-guide.md` -- how to protect against material price volatility
- `${CLAUDE_PLUGIN_ROOT}/shared/suppliers-and-brands.md` -- comprehensive supplier and brand reference

## Disclaimer

All pricing information provided by this skill is indicative only, based on typical Australian wholesale/trade pricing as of 2026. Actual pricing varies by supplier, account status, volume, location, and market conditions at the time of purchase. Always verify current pricing with your supplier account before using any figures in quotations, tenders, or contracts. This skill does not have access to live pricing data from any wholesaler or supplier system.
