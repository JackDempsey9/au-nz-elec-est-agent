---
name: ev-charger-estimator
description: "EV charging infrastructure estimating for Australian and NZ electrical contractors. Use when the user wants to estimate, quote, or price an EV charger installation, asks about EV charging infrastructure costs, or needs help specifying EV charging equipment. Also trigger for questions about Level 2 chargers, DC fast chargers, EVDB design, EV load management, charger brands, or EV-related electrical design. Covers residential, commercial, and fleet EV charging installations."
---

# EV Charger Estimator — EV Charging Infrastructure Pricing for AU/NZ

## Purpose

Produce itemized cost estimates for EV charger installations across residential, commercial, and fleet applications in Australia and New Zealand. Cover the full scope from site assessment through to commissioning, including supply upgrades, civil works, and load management systems where required.

This skill handles everything from a single 7kW wall charger in a home garage through to multi-charger commercial car parks and fleet depot charging installations. Estimates follow the same overhead/margin/GST structure as the quick-quote skill but use EV-specific rate tables and design considerations.

## When NOT to Use This Skill

If the user wants general electrical estimating that does not involve EV charging, direct them to the quick-quote skill or the electrical-estimator agent instead.

If the user wants solar panel installation pricing, direct them to the solar-estimator skill — but note that solar + EV charger combinations are common, and you may need to reference both skills for a combined job.

## Workflow

Follow these steps in order. Extract every detail you can from the user's description, estimate the rest using sensible defaults, and be transparent about every assumption.

### Step 1 — Assess the Site

Determine the existing electrical infrastructure at the site. Extract or assume the following:

**Existing supply:**
- Single-phase or three-phase supply
- Main switch rating (typical residential: 63A single-phase or 63A three-phase; commercial: varies widely)
- Available spare capacity on the existing supply — this is the single biggest cost driver; if the existing supply cannot support the EV load, a supply upgrade is required

**Main Switchboard (MSB) condition:**
- Age and condition — boards older than 20 years may need replacement for compliance
- Number of spare ways available
- Physical space to add circuits or a submain to an EVDB
- RCD protection status (pre-2018 boards may lack mandatory RCDs)

**Physical site conditions:**
- Distance from MSB to charger location(s) — this determines cable length and is a major cost driver
- Cable route — internal (wall/ceiling cavity), external (surface-mounted), or underground (trenching required)
- Ground conditions if trenching is needed — concrete, bitumen, pavers, grass (each has different reinstatement costs)
- Parking layout — which bays receive chargers, proximity to electrical infrastructure, bollard protection requirements

**Site type:**
- Residential house — simplest scenario, usually single charger
- Residential apartment / multi-dwelling — strata/body corporate approval required, shared infrastructure
- Commercial car park — multiple chargers, load management, sub-metering for cost recovery
- Fleet depot — high utilisation, scheduling, demand management, potentially large supply requirements
- Public / destination charging — different business model, may include payment systems

Use `${CLAUDE_PLUGIN_ROOT}/skills/ev-charger-estimator/references/ev-site-assessment.md` for the full site survey checklist.

If the user provides limited site information, assume a typical scenario for the site type and state all assumptions clearly.

### Step 2 — Determine Charger Type and Quantity

Select the appropriate charger type based on the use case:

**AC Chargers (Level 2) — the standard choice for most installations:**
- 7kW single-phase — suitable for residential, overnight commercial parking, and destination charging. Adds approximately 40km of range per hour of charging.
- 22kW three-phase — faster charging for commercial sites where vehicles park for 2-4 hours. Adds approximately 120km of range per hour. Requires three-phase supply.
- Most EVs sold in Australia have 7kW or 11kW onboard AC chargers, so a 22kW charger will only charge at the vehicle's maximum rate.

**DC Fast Chargers — for high-turnover or en-route charging:**
- 25-50kW — suitable for workplace, retail, or fleet top-up charging. 20-80% charge in approximately 40-60 minutes.
- 100-180kW — highway rest stops, high-turnover retail, fleet rapid charging.
- 300-350kW — ultra-fast highway charging. Expensive infrastructure, typically grant-funded.

Reference `${CLAUDE_PLUGIN_ROOT}/skills/ev-charger-estimator/references/ev-charger-types.md` for brand options and indicative costs.

If the user does not specify a charger, recommend based on the use case:
- Residential: 7kW single-phase AC charger (or 22kW three-phase if three-phase supply exists)
- Commercial workplace: 7kW or 22kW AC chargers with load management
- Commercial retail/destination: 22kW AC or 50kW DC depending on dwell time
- Fleet depot: Mix of 7kW/22kW AC for overnight, with optional DC fast for daytime top-up
- Public en-route: 50kW+ DC fast chargers

### Step 3 — Design the Electrical Supply

Design the electrical infrastructure to support the charger installation. This is where the main cost sits.

**Cable sizing — continuous load:**
EV chargers are treated as continuous loads for cable sizing purposes. Under AS/NZS 3008, apply 100% duty cycle to the maximum demand when selecting cable sizes. Do not apply diversity to cable sizing — diversity may be applied to upstream protection and supply assessment but not to the cable feeding each individual charger.

Typical circuit requirements:
- 7kW single-phase: 32A circuit, minimum 6mm2 TPS (verify for cable run length and installation method via voltage drop calculation)
- 22kW three-phase: 32A per phase circuit, minimum 6mm2 four-core + earth (verify for length)
- 50kW DC: approximately 80A three-phase, typically 25-35mm2 depending on cable length
- 150kW+ DC: requires detailed design — typically 150-250A three-phase supply

**Protection:**
- Type A RCD minimum for each EV circuit — detects AC and pulsating DC fault currents as required by AS/NZS 3000:2018 Section 4.7
- Type B RCD required if the charger does not have built-in DC 6mA fault current detection (most quality chargers include this, but verify with the manufacturer datasheet)
- MCB rated to match the charger circuit (typically 32A Type C for AC chargers)
- Isolator at the charger location for maintenance access

**EV Distribution Board (EVDB):**
- For installations with 3 or more chargers, install a dedicated EVDB rather than running individual circuits from the MSB
- Size the EVDB for the total connected load with appropriate diversity
- Include spare ways for future charger additions (allow 20-50% spare capacity)
- EVDB location should minimise cable runs to the charger locations

**Supply assessment:**
- Calculate the total EV demand and compare against available supply capacity
- If insufficient capacity: either upgrade the supply (expensive) or implement dynamic load management (cheaper upfront, reduces charging speeds at peak)
- DNSP notification or application is required for installations above certain thresholds — typically >5kW single-phase or >15kW three-phase addition, but check with the local DNSP

Reference `${CLAUDE_PLUGIN_ROOT}/skills/ev-charger-estimator/references/ev-electrical-design.md` for detailed design guidance.

### Step 4 — Load Management (Multiple Chargers)

For installations with multiple chargers, load management is almost always required to avoid excessive supply upgrade costs.

**Static load management:**
- Fixed current allocation per charger — simple to implement, no communication needed
- Example: 4 x 22kW chargers on a 63A three-phase supply — each charger limited to approximately 15A per phase (approximately 10kW each)
- Lower cost, but inefficient — all chargers are limited even when only one vehicle is charging
- Suitable for small installations (2-4 chargers) where simplicity is valued

**Dynamic load management:**
- Real-time monitoring of supply capacity via CT clamp on the main incomer
- Chargers adjust their charging rate based on available capacity via OCPP protocol
- When only one vehicle is charging, it gets the full available capacity; when multiple vehicles charge, capacity is shared
- Requires smart chargers with OCPP support and a load management controller
- Higher upfront cost but much more efficient use of available supply
- Essential for larger installations (5+ chargers) or where supply capacity is constrained
- Common systems: charger manufacturer's own platform (ABB, Schneider, Kempower), or third-party OCPP backends

**Phase balancing:**
- Mixed installations with single-phase and three-phase chargers need phase balancing
- Distribute single-phase chargers evenly across phases to prevent neutral overload
- Dynamic load management systems can handle phase balancing automatically

### Step 5 — Civil Works Assessment

Civil works are often the most underestimated cost in EV charger installations.

**Trenching (from MSB/EVDB to charger locations):**

| Ground Type | Cost per Lineal Metre | Notes |
|-------------|----------------------|-------|
| Grass/soft ground | $80-$150/m | Cheapest; includes reinstatement |
| Pavers | $120-$200/m | Removal and relaying required |
| Bitumen | $150-$250/m | Cut, excavate, reinstate with asphalt |
| Concrete | $200-$350/m | Saw-cutting, excavation, reinstatement; most expensive |
| Internal (wall/ceiling) | $40-$100/m | Cable tray or conduit; no excavation |

Trench depth: minimum 500mm for power cables in trafficable areas (AS/NZS 3000).

**Bollard protection:**
- Steel bollards at each charger location to protect from vehicle impact: $300-$800 per bollard installed
- Typically 2 bollards per charger in car park environments

**Signage and line marking:**
- EV charging bay signage: $100-$300 per bay
- Line marking for dedicated EV bays: $50-$150 per bay
- Regulatory signage (if required by local council): varies

**Concrete pad / mounting:**
- Pedestal-mounted chargers may require a concrete footing: $500-$1,500 per pad
- Wall-mounted chargers need a suitable wall structure — verify structural adequacy

### Step 6 — Metering

**Residential:**
- Sub-metering is generally not required for residential — the charger's built-in energy meter is sufficient for tracking personal consumption
- Some chargers offer app-based energy tracking and reporting

**Commercial — cost recovery:**
- Sub-metering is essential for commercial installations where charging costs are recovered from users or allocated to tenants
- CT metering on the EVDB submain: $500-$1,500 installed
- Revenue-grade metering for billing accuracy: $1,000-$3,000 installed
- OCPP-based metering through smart chargers can replace physical sub-meters for user billing

**Fleet:**
- Vehicle-level energy tracking through the load management platform
- Integration with fleet management software may be required
- CT metering on EVDB for total energy monitoring and demand analysis

### Step 7 — Estimate Costs

Build the estimate from these cost components:

**1. Charger supply (equipment only):**
Reference `${CLAUDE_PLUGIN_ROOT}/skills/ev-charger-estimator/references/ev-charger-types.md` for indicative charger costs by brand and model. These are supply-only costs — installation is separate.

**2. Electrical installation:**
- Submain from MSB to EVDB (if required): cable cost + installation labour
- EVDB supply and install: $2,000-$8,000 depending on size
- Individual charger circuits (cable, protection, installation): $800-$3,000 per charger depending on cable length and installation method
- RCD protection: $200-$600 per circuit (Type A); $400-$1,200 per circuit (Type B)
- Load management controller (if dynamic): $1,500-$5,000
- CT metering: $500-$1,500
- Earthing and bonding: $500-$2,000

**3. Civil works:**
- Trenching: use rates from Step 5, multiply by total trench length
- Bollards: $300-$800 each
- Signage and line marking: $150-$450 per bay
- Concrete pads: $500-$1,500 each (if pedestal-mounted)

**4. Supply upgrade (if required):**
- MSB upgrade: $3,000-$15,000 depending on scope
- Supply upgrade (DNSP-side — new service line, transformer): $5,000-$50,000+ (highly variable, DNSP-quoted)
- Three-phase conversion (residential): $3,000-$8,000

**5. Commissioning and documentation:**
- Charger commissioning and network setup: $300-$800 per charger
- Electrical testing and certification: $500-$2,000 for the installation
- As-built documentation: $500-$1,500
- DNSP notification paperwork: $200-$500

**6. Preliminaries and project management:**
- Small jobs (1-2 chargers): absorbed into labour rates
- Medium jobs (3-10 chargers): 5-8% of direct costs
- Large jobs (10+ chargers): 8-12% of direct costs — includes project management, design documentation, DNSP liaison

### Step 8 — Apply Overhead and Margin

Apply overhead and margin in the same structure as the quick-quote skill:

1. **Overhead (10%)** — company overhead: office costs, insurance, vehicles, admin, non-productive time
2. **Margin (10%)** — net profit margin

Applied sequentially:
- Overhead = Direct costs x 10%
- Subtotal with overhead = Direct costs + Overhead
- Margin = Subtotal with overhead x 10%
- Total ex GST = Subtotal with overhead + Margin

Then add GST:
- Australia: GST = Total ex GST x 10%
- New Zealand: GST = Total ex GST x 15%

### Step 9 — Produce the Output

Use this template for the output:

```
# EV Charger Installation Estimate — [Brief Description]

**Date:** [today's date]
**Location:** [location if provided, otherwise "Not specified"]
**Site type:** [Residential / Commercial / Fleet depot / Multi-dwelling]
**Supply:** [Single-phase / Three-phase] — [main switch rating if known]

## System Design Summary

- **Chargers:** [quantity] x [brand/type] [power rating]
- **Supply:** [new submain / existing capacity adequate / supply upgrade required]
- **Load management:** [none / static / dynamic (OCPP)]
- **EVDB:** [yes — X ways / no — direct from MSB]
- **Civil works:** [brief summary — e.g., "15m concrete trench from MSB to car park"]
- **Metering:** [built-in / CT sub-metering / revenue-grade]

## Estimate Breakdown

| Category | Description | Qty | Rate | Subtotal |
|----------|-------------|-----|------|----------|
| **EV Charger Equipment** | | | | |
| [Charger brand/model] | [power, connector type] | [qty] | $[rate] | $[subtotal] |
| **Electrical Installation** | | | | |
| Submain cable and installation | [size, length] | 1 | $[rate] | $[subtotal] |
| EVDB supply and install | [size/ways] | 1 | $[rate] | $[subtotal] |
| Charger circuits (cable, MCB, RCD) | [per charger] | [qty] | $[rate] | $[subtotal] |
| Load management controller | [if applicable] | [qty] | $[rate] | $[subtotal] |
| CT metering | [if applicable] | [qty] | $[rate] | $[subtotal] |
| Earthing and bonding | | 1 | $[rate] | $[subtotal] |
| **Civil Works** | | | | |
| Trenching | [type, length] | [m] | $[rate/m] | $[subtotal] |
| Bollards | | [qty] | $[rate] | $[subtotal] |
| Signage and line marking | | [qty] | $[rate] | $[subtotal] |
| **Supply Upgrade** | [if required] | | | |
| [description] | | | | $[subtotal] |
| **Commissioning** | | | | |
| Charger commissioning and setup | | [qty] | $[rate] | $[subtotal] |
| Testing and certification | | 1 | $[rate] | $[subtotal] |
| As-built documentation | | 1 | $[rate] | $[subtotal] |
| | | | | |
| **Subtotal — Direct Costs** | | | | **$[X]** |
| Preliminaries and PM ([X]%) | | | | $[X] |
| Overhead (10%) | | | | $[X] |
| Margin (10%) | | | | $[X] |
| **TOTAL (ex GST)** | | | | **$[X]** |
| GST ([10 or 15]%) | | | | $[X] |
| **TOTAL (inc GST)** | | | | **$[X]** |

### Design Notes
- [Key design decisions and reasoning]
- [Supply capacity assessment summary]
- [Load management approach and why it was selected]
- [Future-proofing provisions]

### Assumptions
- [List every assumption made]
- [Be specific: "Assumed 15m cable run from MSB to garage wall" not "Assumed standard cable run"]
- [Include charger selection reasoning]
- [Include supply capacity assumptions]

### Exclusions
- Builder's work in connection (chasing, core drilling, making good)
- DNSP supply upgrade fees (quoted separately by the network operator)
- Network/data cabling for charger connectivity (assumed WiFi available)
- Payment system integration and ongoing software subscriptions
- Council or body corporate approval fees
- Asbestos removal or hazardous material handling
- Structural engineering for charger mounting (if required)
- Landscaping reinstatement beyond immediate trench area
- [Add any job-specific exclusions]

### Regulatory Notes
- DNSP notification [is / may be] required for this installation
- Installation must comply with AS/NZS 3000:2018 Section 4.7 and IEC 61851
- [Body corporate approval required — if multi-dwelling]
- [State-specific incentive programs if applicable]

### Disclaimer
This is a budget estimate based on typical Australian EV charger installation costs (2025-2026). It is NOT suitable for tender submission. A detailed estimate requires a site inspection, DNSP capacity confirmation, and final charger specification. Actual costs may vary by +/- 20-30% depending on final design, site conditions, DNSP requirements, and market conditions at the time of procurement.
```

Round all dollar amounts to the nearest $10 for individual lines and to the nearest $100 for totals.

## Key Considerations

### Supply Upgrade Requirements

Supply upgrades are the most common source of cost blowouts in EV charger installations. A typical residential single-phase 63A supply has approximately 10-15kW of spare capacity — enough for one 7kW charger but marginal for anything more. Three-phase residential supplies have more headroom but still need assessment for multiple chargers.

Commercial sites vary enormously. Always ask about existing supply capacity or assume a conservative spare capacity figure and flag the assumption prominently.

### DNSP Notification

All Australian DNSPs require notification for new embedded generation and significant load additions. For EV chargers:
- Single charger under 5kW single-phase: typically no notification required
- Any three-phase installation or >5kW single-phase: notification required
- Multiple chargers or DC fast chargers: formal application and possibly network study required
- Lead times for DNSP approval: 2-12 weeks depending on complexity

### Body Corporate / Strata (Multi-Dwelling)

EV charger installation in apartments and multi-dwelling complexes requires:
- Body corporate approval (may require special resolution)
- Agreement on cost allocation — individual lot owner vs body corporate
- Metering and billing arrangements
- Assessment of common property electrical supply capacity
- Future-proofing for additional lot owners who will want chargers

This is a growing and complex area. Flag it clearly when the site is multi-dwelling.

### Fleet Depot Charging

Fleet charging has unique requirements:
- High utilisation — vehicles charge overnight and must be ready by morning
- Scheduling — stagger charging to manage peak demand
- Demand management — avoid exceeding supply capacity or incurring demand charges
- Integration with fleet management systems
- Potentially large supply requirements — a depot with 20 vehicles charging at 7kW each is 140kW of load

### State Incentive Programs

Some Australian states have offered EV charging incentive programs. These change frequently. Mention that the client should check current state and federal incentive programs, but do not guarantee specific rebate amounts as they may have expired or changed.

## Standards and Compliance

All EV charger installations must comply with:

- **AS/NZS 3000:2018 Section 4.7** — specific requirements for EV supply equipment installations
- **IEC 61851** — EV conductive charging system, defines charging modes
- **IEC 62196** — EV connector types (Type 2 for AC, CCS2 for DC in AU/NZ)
- **AS/NZS 3008** — cable sizing, with continuous load (100% duty cycle) applied for EV circuits

Reference `${CLAUDE_PLUGIN_ROOT}/skills/ev-charger-estimator/references/ev-standards.md` for the full standards summary.

## Labour Rates

Reference `${CLAUDE_PLUGIN_ROOT}/shared/labour-rates.md` for current AU/NZ labour rates. EV charger installation is standard electrical work — use A-grade electrician rates for the installation and commission work. Allow for a licensed electrician for the full duration; apprentice labour is suitable for cable pulling and civil works assistance only.

## Location Awareness

Apply the same location adjustments as the quick-quote skill:

- **NSW/VIC** — Largest markets, most competitive. Strong EV uptake driving installer experience.
- **QLD** — Growing EV market, especially SE QLD. Slightly lower labour costs.
- **WA** — Mining sector less relevant for EV charging; metro rates similar to QLD.
- **SA** — Has historically had strong EV incentive programs. Check current status.
- **TAS/NT/ACT** — Smaller markets. NT has remote loading considerations.

For **New Zealand**:
- Convert AUD rates to NZD at approximately 1.10x
- Apply 15% GST instead of 10%
- EWRB practising licence required for installation
- Same standards broadly apply (AS/NZS 3000 is a joint standard)

## Typical Installed Cost Ranges (Sanity Check)

Use these benchmarks to sanity-check your estimates:

| Installation Type | Typical Total (inc GST, AUD) |
|-------------------|------------------------------|
| Single residential 7kW wall charger (simple) | $2,000-$4,000 |
| Single residential 7kW with switchboard upgrade | $4,000-$7,000 |
| Single residential 22kW (three-phase existing) | $4,000-$6,500 |
| Commercial 2-4 x 7kW chargers with EVDB | $15,000-$35,000 |
| Commercial 4-8 x 22kW chargers with load management | $40,000-$80,000 |
| DC fast charger 50kW (single unit, turnkey) | $55,000-$85,000 |
| DC fast charger 150kW+ (single unit, turnkey) | $100,000-$180,000 |
| Fleet depot 10-20 x 7kW AC with EVDB and load management | $60,000-$120,000 |

If your estimate falls significantly outside these ranges, review your assumptions and explain the variance.

## Final Checks Before Output

Before presenting the estimate, verify:

1. Charger selection matches the use case
2. Cable sizing accounts for continuous load (100% duty cycle)
3. RCD type is appropriate (Type A minimum, Type B if charger lacks DC fault detection)
4. Load management approach is appropriate for the number of chargers and available supply
5. Civil works are included (trenching is frequently missed)
6. Supply upgrade costs are included or explicitly excluded with explanation
7. Metering requirements are addressed
8. All subtotals add up correctly
9. Overhead and margin are applied sequentially
10. GST rate is correct for the country
11. All assumptions are listed
12. Standard exclusions are included
13. DNSP notification requirements are flagged
14. The estimate falls within the sanity-check ranges (or variance is explained)
