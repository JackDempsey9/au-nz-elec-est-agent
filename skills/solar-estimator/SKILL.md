---
name: solar-estimator
description: "Solar PV installation estimating for Australian and NZ electrical contractors. Use when the user wants to estimate, quote, or price a solar installation, asks about solar system sizing, component selection, or solar costs. Also trigger for questions about rooftop solar, solar panel and inverter selection, CEC requirements, grid connection, AS/NZS 4777, AS/NZS 5033, or DNSP connection applications. Covers system design, material costs, labour estimation, and grid compliance."
---

# Solar Estimator — Solar PV Installation Estimating for AU/NZ

## Purpose

Estimate solar PV installation costs including full system design parameters for Australian and New Zealand electrical contractors. Produce a system design summary and itemized cost estimate covering components, labour, design, paperwork, and grid connection requirements.

This skill covers the complete solar installation scope — from initial site assessment through to grid connection and commissioning. It is designed for CEC-accredited installers and designers pricing residential and commercial rooftop solar, as well as ground-mount systems up to 5MW.

## When NOT to Use This Skill

If the user wants any of the following, direct them to the appropriate skill or agent:

- A general electrical estimate with no solar component — use the quick-quote skill
- Battery storage only (no solar PV) — handle as a general electrical scope
- Off-grid or standalone power systems with complex load management — these require bespoke engineering beyond quick estimating
- Solar farm development above 5MW — requires utility-scale engineering, planning permits, and network studies outside the scope of trade-level estimating

Tell the user: "This job needs [specific alternative]. The solar-estimator skill covers grid-connected PV systems from 5kW residential through to 5MW commercial."

## Workflow

Follow these steps in order. Gather what you can from the user's description in a single pass. Ask clarifying questions only if the description lacks enough detail to determine system size or roof type.

### Step 1 — Gather Project Details

Extract from the user's description:

- **Project type** — residential, small commercial (under 30kW), medium commercial (30-100kW), large commercial (100kW-5MW)
- **Roof type** — metal sheet (tin), tile, flat commercial (concrete/membrane), ground mount
- **Available roof area** — in m2 if provided, or estimate from building description
- **Roof orientation** — north, east, west, east-west split, flat (for southern hemisphere — north-facing is optimal)
- **Roof pitch** — degrees or description (flat, low pitch, standard pitch, steep)
- **Shading** — any obstructions mentioned (trees, neighbouring buildings, roof penetrations, antennas)
- **Storeys** — single, two-storey, three-plus (affects access and labour)
- **Location** — state/territory/city for yield calculations and DNSP identification
- **Phase** — single-phase or three-phase supply
- **Existing switchboard** — age, capacity, whether upgrade is needed

If the user provides a street address or suburb, identify the relevant DNSP (Distribution Network Service Provider) for connection requirements.

### Step 2 — Determine Energy Requirements

Establish the target system size using one or more of these methods:

- **Bill data** — if the user provides daily kWh consumption or quarterly bill amounts, size the system to offset a target percentage (typically 70-100% for residential, 50-80% for commercial daytime load)
- **Direct specification** — if the user states a desired kW size, use that as the starting point
- **Roof-constrained** — if the available roof area limits the system, calculate maximum capacity at approximately 6-7m2 per kW for standard 400-450W panels
- **Budget-constrained** — if the user has a budget, work backwards from typical $/W installed costs to determine achievable system size
- **Typical sizing** — if no data is provided, use typical sizes: 6.6kW residential, 10-20kW small commercial, 30-100kW medium commercial

Reference `${CLAUDE_PLUGIN_ROOT}/skills/solar-estimator/references/solar-system-sizing.md` for sizing tiers, yield data, and orientation impacts.

### Step 3 — Size the System

Determine the system configuration:

- **DC capacity (kWp)** — total panel wattage. Select a panel wattage in the 400-450W range for current-generation panels.
- **Number of panels** — DC capacity divided by individual panel wattage. Round to practical string configurations.
- **String configuration** — determine number of strings and panels per string. Check that:
  - String Voc at lowest expected temperature does not exceed inverter maximum input voltage (typically 600V for residential, 1000V for commercial)
  - String Vmp falls within the inverter's MPPT voltage window
  - String current does not exceed inverter maximum input current per MPPT
- **Array layout** — panels in portrait or landscape orientation on the available roof area. Account for fire setback distances per AS/NZS 5033 (600mm from edges for metal sheet roofs, 900mm for tile roofs).

### Step 4 — Select Inverter

Choose the inverter type and model range:

- **DC:AC ratio** — standard practice in Australia is 1.2:1 to 1.33:1 (i.e., a 6.6kW DC array on a 5kW inverter). This is the maximum oversizing ratio permitted by the CEC guidelines without requiring additional engineering justification.
- **Inverter type**:
  - String inverter — standard for residential and most commercial. Lower cost, simpler design. Fronius, SMA, Sungrow, Huawei are common.
  - Microinverters — use when significant shading, multiple orientations, or complex roof geometry. Enphase is the dominant brand. Higher per-watt cost but better per-panel optimisation.
  - Optimisers + string inverter — SolarEdge model. Panel-level optimisation with centralised inversion. Middle ground on cost and complexity.
- **Phase matching**:
  - Single-phase supply: single-phase inverter, maximum 5kW AC output per phase (DNSP limit in most networks)
  - Three-phase supply: three-phase inverter for systems above 5kW, or multiple single-phase inverters balanced across phases
- **CEC approval** — the inverter must be listed on the CEC Approved Inverters list. Only recommend CEC-approved models.

Reference `${CLAUDE_PLUGIN_ROOT}/skills/solar-estimator/references/solar-components.md` for inverter brands and indicative pricing.

### Step 5 — Determine Mounting System

Select mounting based on roof type:

| Roof Type | Mounting System | Notes |
|-----------|----------------|-------|
| Metal sheet (tin) | Rail + tin feet (klip-lok or trimdek clips) | Most common residential. Fastest install. |
| Tile | Rail + tile hooks (tile replacement or hook under tile) | Slower install, care needed not to break tiles. 1.2x labour multiplier. |
| Flat commercial | Tilt frames at ~10 degrees | Ballasted or mechanically fixed. Requires structural assessment for ballast weight. Row spacing needed to avoid inter-row shading. |
| Ground mount | Post/pile driven or concrete footings with aluminium framing | Requires development approval in most jurisdictions. Higher mounting cost but easier maintenance access. |

Reference `${CLAUDE_PLUGIN_ROOT}/skills/solar-estimator/references/solar-components.md` for mounting cost ranges.

### Step 6 — DC Cabling per AS/NZS 5033

Include DC-side cabling and components:

- **PV1-F cable** — solar-rated DC cable from panels to inverter. Typically 4mm2 or 6mm2 TUV-rated PV1-F cable. Size based on string current and cable run length.
- **String cable runs** — measure from furthest panel in each string to the inverter location. Allow for vertical drops down the roof and horizontal runs under the eaves or through the ceiling space.
- **MC4 connectors** — one pair per panel-to-panel connection plus string terminations. Use genuine MC4 or compatible connectors — mixing brands is a code violation under AS/NZS 5033.
- **DC isolator at array** — mandatory under AS/NZS 5033. Must be located adjacent to the PV array on the roof (within 2m of the array for residential). Must be rated for DC voltage and current of the string.
- **DC isolator at inverter** — mandatory. Located adjacent to the inverter input. Many inverters have an integrated DC isolator, but a separate external isolator is still required in most jurisdictions.
- **Cable labelling** — all DC cables must be labelled as "SOLAR DC" with warning labels at every entry point to the building, at the inverter, and at the main switchboard. Required under AS/NZS 5033.

### Step 7 — AC Connection per AS/NZS 4777

Include AC-side connection requirements:

- **AC isolator** — lockable AC isolator between the inverter and the switchboard. Must be labelled and accessible to the DNSP. Required under AS/NZS 4777.2.
- **AC cabling** — from inverter to switchboard. Size per AS/NZS 3008.1 based on inverter maximum output current. Typically 4mm2 or 6mm2 TPS for residential.
- **Switchboard connection** — dedicated circuit breaker for the solar supply. Must be installed at the supply end of the switchboard (closest to the main switch) to comply with AS/NZS 4777.2 requirements for solar connections.
- **Metering** — gross metering or net metering depending on state and DNSP:
  - SA: Net metering standard. SA Power Networks requires a reconfigured meter or new smart meter.
  - NSW: Gross metering for some legacy systems, net metering for new installs.
  - VIC: Net metering with smart meter (already deployed to most premises).
  - QLD: Net metering standard.
  - NZ: Net metering standard. ICP (Installation Control Point) update required.
- **Export limiting** — some DNSPs require export limiting (zero export or limited export) for larger systems or in constrained network areas. This requires additional CT (current transformer) metering hardware and inverter configuration.
- **Demand Response Modes (DRM)** — AS/NZS 4777.2:2020 requires DRM capability in all new inverters. DRM 0 (disconnect) is mandatory. Other modes (DRM 1-8) may be required by the DNSP. A DRM relay/receiver is required at the switchboard.

### Step 8 — Protection Devices

Include all required protection:

- **DC isolator at array** — priced in Step 6 above
- **DC isolator at inverter** — priced in Step 6 above
- **AC isolator** — priced in Step 7 above
- **DC surge protection device (SPD)** — recommended for all installations, mandatory for exposed or elevated arrays. Type 2 SPD on the DC side. Typically integrated into some inverters (check model).
- **AC surge protection device (SPD)** — recommended, particularly where the inverter is remote from the switchboard. Type 2 SPD on the AC side.
- **RCD protection** — the solar supply circuit must be protected by an appropriate RCD at the switchboard per AS/NZS 3000. Type A RCD minimum for single-phase inverters; Type B RCD may be required for some three-phase inverters (check inverter manual).
- **Earthing** — PV array frame earthing is mandatory. All frames, rails, and mounting structures must be bonded and connected to the installation earth per AS/NZS 5033. Equipment earthing conductor from the array to the main earth bar.

### Step 9 — Metering and DNSP Connection

Estimate the metering and connection application scope:

- **Smart meter** — if not already installed, a new smart meter or meter reconfiguration is required. Cost varies by DNSP: $0 (DNSP-funded) to $600 (customer-funded, particularly in regional areas).
- **CT metering** — for commercial systems above 30kW, or where export limiting is required, current transformer metering is needed. Typically $200-$600 for the CT set and configuration.
- **DNSP connection application** — mandatory for all grid-connected solar:
  - Systems under 5kW single-phase / 10kW three-phase: typically fast-tracked, no network study required
  - Systems 10-30kW: may require basic network assessment
  - Systems above 30kW: usually require a detailed network study, which may take 4-12 weeks and cost $500-$5,000+
  - SA Power Networks default export limits: 5kW per phase for single-phase, 10kW total for three-phase. Flexible exports (dynamic export limiting) available as an alternative to fixed limits.
  - Note connection application fees and timelines in the estimate.

Reference `${CLAUDE_PLUGIN_ROOT}/skills/solar-estimator/references/solar-standards.md` for DNSP-specific requirements.

### Step 10 — Estimate Costs

Build the cost estimate from these categories:

**A. Components**
Reference `${CLAUDE_PLUGIN_ROOT}/skills/solar-estimator/references/solar-components.md` for indicative pricing.

| Component | Pricing Method |
|-----------|---------------|
| Panels | $/W x DC capacity. Select brand tier based on project requirements. |
| Inverter | $/W x AC capacity (or per-unit for microinverters). |
| Mounting | $/W x DC capacity, adjusted for roof type. |
| DC cabling and connectors | $/m cable run + connectors per junction |
| DC isolators (2x) | Per unit |
| AC isolator | Per unit |
| Surge protection (DC + AC) | Per unit or per system |
| Earthing | Per system allowance |
| Metering / CT equipment | Per system |
| Labelling and signage | Per system allowance |

**B. Labour**
Reference `${CLAUDE_PLUGIN_ROOT}/skills/solar-estimator/references/solar-labour.md` for hours by system size.

| Labour Category | Estimation Method |
|-----------------|-------------------|
| Panel installation (roof work) | Hours based on system size x crew rate |
| Electrical (DC and AC wiring) | Hours based on system size x electrician rate |
| Commissioning | Hours based on system size x electrician rate |
| Design and paperwork | Hours for CEC design, connection application, as-built documentation |

Apply roof type multipliers and height multipliers from the labour reference.

Labour rates: reference `${CLAUDE_PLUGIN_ROOT}/shared/labour-rates.md` for current AU/NZ rates. Use fully loaded rates (base + on-costs) for estimating:
- Electrician (loaded): $80-$90/hr (AU)
- Solar installer (loaded): $65-$80/hr (AU)
- Apprentice (loaded): $45-$55/hr (AU)
- Typical crew: 2 installers + 1 electrician for residential; scale up for commercial

**C. Design and Paperwork**
- CEC design documentation (system design report, single-line diagram, string sizing calculations)
- DNSP connection application preparation and submission
- STC (Small-scale Technology Certificate) paperwork — the installer typically handles STC assignment for the customer
- As-built documentation package
- Commissioning report and testing records
- eCoC / Certificate of Compliance (state-dependent)

### Step 11 — Output the Estimate

Use this template for the output. Fill every section.

```
# Solar PV Estimate — [Brief Description]

**Date:** [today's date]
**Location:** [location if provided]
**Project type:** [Residential / Small Commercial / Medium Commercial / Large Commercial]
**Phase:** [Single-phase / Three-phase]
**DNSP:** [identified network provider]

## System Design Summary

| Parameter | Value |
|-----------|-------|
| DC capacity | [X.X] kWp |
| Panel | [Brand Model] [X]W x [quantity] |
| Inverter | [Brand Model] [X]kW |
| DC:AC ratio | [X.XX]:1 |
| Mounting | [type] on [roof type] |
| Orientation | [direction], [pitch] degrees |
| Estimated annual yield | [X,XXX] kWh ([X.X] kWh/kWp/day) |
| Strings | [X] strings of [X] panels |
| Export limit | [X]kW / unlimited / zero export |

## Cost Estimate

| Category | Detail | Cost |
|----------|--------|------|
| **Panels** | [qty] x [Brand Model] [X]W @ $[X.XX]/W | $[X,XXX] |
| **Inverter** | [Brand Model] [X]kW | $[X,XXX] |
| **Mounting** | [type] for [X]kW @ $[X.XX]/W | $[X,XXX] |
| **BOS — DC** | DC cable, MC4 connectors, DC isolators x2 | $[XXX] |
| **BOS — AC** | AC isolator, AC cable, SPD, RCD | $[XXX] |
| **BOS — Earthing** | Array earthing, bonding, earth bar connection | $[XXX] |
| **Metering** | Smart meter / CT metering | $[XXX] |
| **Subtotal — Components** | | **$[X,XXX]** |
| | | |
| **Labour — Panel install** | [X]hr @ $[XX]/hr ([X]-person crew) | $[X,XXX] |
| **Labour — Electrical (DC/AC)** | [X]hr @ $[XX]/hr | $[X,XXX] |
| **Labour — Commissioning** | [X]hr @ $[XX]/hr | $[XXX] |
| **Labour — Design & paperwork** | [X]hr @ $[XX]/hr | $[XXX] |
| **Subtotal — Labour** | | **$[X,XXX]** |
| | | |
| **DNSP connection application** | [DNSP name] | $[XXX] |
| **Subtotal — Direct Costs** | | **$[X,XXX]** |
| Overhead (10%) | | $[X,XXX] |
| Margin (10%) | | $[X,XXX] |
| **TOTAL (ex GST)** | | **$[X,XXX]** |
| GST ([10 or 15]%) | | $[X,XXX] |
| **TOTAL (inc GST)** | | **$[XX,XXX]** |

### STC Rebate Estimate
- STCs generated: [X] certificates (based on [X.X]kW in zone [X], [X] year deeming period)
- Indicative STC value: $[XX] per certificate x [X] = **$[X,XXX]**
- Net cost after STC rebate: **$[XX,XXX] (inc GST)**

Note: STC value fluctuates with the market. Current spot price is approximately $36-$40 per certificate.

### Assumptions
- [List every assumption made]
- [Panel brand tier selection and reasoning]
- [Inverter selection reasoning]
- [Yield estimate basis]
- [Roof area and orientation assumptions if not specified]
- [Labour crew composition and hours basis]

### Exclusions
- Switchboard upgrade (unless specified above)
- Roof repairs, structural reinforcement, or asbestos removal
- Tree removal or vegetation management for shading
- Trenching for ground mount cable runs (unless specified)
- Network upgrade contributions (if DNSP requires network augmentation)
- Battery storage
- After-hours or weekend work
- Scaffolding or EWP hire (unless specified in labour)
- Development or planning approval fees (ground mount)
- [Add any job-specific exclusions]

### Compliance Notes
- Installation must comply with AS/NZS 5033 (PV arrays) and AS/NZS 4777.2:2020 (grid connection)
- Installer must hold current CEC accreditation (grid-connect designer and/or installer)
- DNSP connection application must be approved before grid connection
- [State-specific CoC requirement]
- [NZ: High-risk PEW — independent inspection required for grid-connected solar per ESR 2010]

### Disclaimer
This is a budget estimate based on typical Australian solar installation costs (2025-2026). It is NOT suitable for tender submission. Final costs depend on site inspection, structural assessment, DNSP connection requirements, and component availability at the time of procurement. Actual costs may vary by +/- 15-25%.
```

## CEC Accreditation Requirements

All grid-connected solar PV installations in Australia must be designed and installed by CEC-accredited persons:

- **CEC Accredited Installer** — required to physically install the system. Must complete CEC-approved training and maintain accreditation through ongoing professional development.
- **CEC Accredited Designer** — required to design systems above 100kW, or any system that requires engineering sign-off. Recommended for all commercial systems.
- STC eligibility is tied to CEC accreditation — only systems installed by a CEC-accredited installer using CEC-approved components are eligible for STCs.
- The CEC maintains approved product lists for panels and inverters. Only products on these lists should be recommended.

When estimating, include the cost of CEC compliance documentation in the design and paperwork labour allocation.

## DNSP Connection Process

The DNSP connection application is a critical path item. Outline the process in every estimate:

1. **Pre-approval check** — verify the premises can accept the proposed system size under the DNSP's standard connection agreement
2. **Application submission** — submit the connection application through the DNSP's online portal (e.g., SA Power Networks portal, Ausgrid connection portal, Energex solar connect)
3. **Assessment** — DNSP assesses the application against network capacity. Turnaround: 10 business days for standard, 4-12 weeks for non-standard
4. **Approval** — DNSP issues conditional approval with any conditions (export limiting, protection settings, etc.)
5. **Installation** — complete the installation per the approved design
6. **Connection notification** — submit the connection notice and commissioning data to the DNSP
7. **Meter reconfiguration** — DNSP arranges meter change or reconfiguration (may take 2-4 weeks after notification)

**SA Power Networks** (primary example for SA-based users):
- Default export limits: 5kW per phase (single-phase), 10kW total (three-phase)
- Flexible exports: available as an alternative — allows higher peak export with dynamic curtailment during network constraints. Requires compatible inverter with remote management capability.
- Application portal: online through the SA Power Networks website
- Turnaround: 10 business days for standard applications

**Other major DNSPs:**
- Ausgrid (Sydney, Central Coast, Hunter): 5kW single-phase default, online portal
- Endeavour Energy (Western Sydney, Blue Mountains, Southern Highlands, Illawarra, South Coast): 5kW single-phase default
- Essential Energy (Regional NSW): 5kW single-phase default
- Energex (SE QLD): 5kW single-phase default, online portal
- Ergon Energy (Regional QLD): varying limits by feeder
- CitiPower / Powercor / United Energy (VIC): 5kW single-phase default, online portals
- Western Power (WA): 5kW single-phase default, varying by feeder

## Standards Reference

Reference `${CLAUDE_PLUGIN_ROOT}/skills/solar-estimator/references/solar-standards.md` for detailed standards requirements.

Key standards:
- **AS/NZS 5033** — Installation and Safety Requirements for Photovoltaic (PV) Arrays. Covers all DC-side requirements: isolators, cabling, earthing, labelling, fire setback distances.
- **AS/NZS 4777.2:2020** — Grid Connection of Energy Systems via Inverters. Covers all inverter and AC-side requirements: anti-islanding, power quality, voltage rise, demand response modes, export limiting.
- **AS/NZS 3000:2018** — Wiring Rules. The AC connection from the inverter to the switchboard must comply with the Wiring Rules as for any other electrical installation.
- **AS/NZS 3008.1** — Cable Selection. AC cable sizing from inverter to switchboard.

## STC (Small-scale Technology Certificate) Calculations

STCs provide a significant upfront rebate for residential and small commercial solar (systems under 100kW). Include an STC estimate in every quote:

- **Eligibility** — systems up to 100kW installed by a CEC-accredited installer using CEC-approved components
- **Calculation** — STCs = system capacity (kW) x zone rating x deeming period (years remaining to 2030)
- **Zone ratings** — Zone 1 (far north QLD): 1.622, Zone 2 (northern AU): 1.536, Zone 3 (most capital cities): 1.382, Zone 4 (southern AU, TAS, NZ): 1.185
- **Deeming period** — years remaining from installation date to 1 January 2030. Reduces each year.
- **Value** — STC spot price fluctuates. Use approximately $37-$40 per certificate for current estimates. The Clean Energy Regulator sets the clearing house price at $40.
- **Assignment** — most installers offer a "point of sale" discount by assigning the STCs, effectively reducing the upfront cost to the customer

For systems above 100kW, LGCs (Large-scale Generation Certificates) apply instead, created annually based on actual generation. LGC revenue is not typically discounted upfront.

## Location-Based Yield Adjustments

Adjust the estimated annual yield based on location. Typical daily yields per kWp:

| City | Daily Yield (kWh/kWp/day) | Annual Yield (kWh/kWp) |
|------|--------------------------|----------------------|
| Adelaide | 4.8 | 1,752 |
| Brisbane | 4.6 | 1,679 |
| Sydney | 4.4 | 1,606 |
| Melbourne | 4.2 | 1,533 |
| Perth | 5.0 | 1,825 |
| Darwin | 5.2 | 1,898 |
| Hobart | 3.9 | 1,424 |
| Auckland | 3.8 | 1,387 |
| Christchurch | 3.6 | 1,314 |
| Cairns | 5.0 | 1,825 |
| Alice Springs | 5.5 | 2,008 |

These are north-facing optimal values. Apply orientation derating:
- North-facing: 100% (base — optimal in southern hemisphere)
- North-east / North-west: 95%
- East / West: 80-85%
- East-west split (flat roof): 85-90% (but generates more evenly through the day)
- South-facing: 60-70% (generally not recommended)

## Handling Vague Descriptions

If the user gives minimal detail, use these starting assumptions:

**Residential (typical):**
- 6.6kW DC on 5kW inverter (single-phase) or 10kW DC on 8kW inverter (three-phase)
- Metal sheet roof, north-facing, single storey
- Standard string inverter (Fronius Primo or Sungrow equivalent)
- 15-16 x 440W panels
- Budget: $6,000-$10,000 installed (before STC rebate)

**Small commercial (10-30kW):**
- Flat commercial roof with tilt frames
- Three-phase Fronius Symo / Sungrow equivalent
- 25-70 x 440W panels
- Budget: $12,000-$35,000 installed

**Medium commercial (30-100kW):**
- Flat commercial roof with tilt frames, possibly multiple inverters
- Three-phase, multiple MPPT strings
- Budget: $30,000-$100,000 installed

Always state which assumptions were used and why. Present a range where the description is vague.

## Final Checks Before Output

Before presenting the estimate, verify:

1. DC:AC ratio is between 1.0:1 and 1.33:1 (flag if outside this range)
2. String Voc does not exceed inverter maximum input voltage
3. Number of panels fits within the stated roof area (at ~6-7m2 per kW)
4. Labour hours are reasonable for the system size (cross-reference with the labour table)
5. Component costs are within expected $/W ranges
6. STC calculation is correct (capacity x zone x deeming period)
7. DNSP and export limits are correctly identified for the location
8. All assumptions are listed
9. Standard exclusions are included
10. Compliance notes reference the correct standards and state requirements
11. The total installed $/W is within expected ranges: $0.80-$1.20/W for residential, $0.70-$1.10/W for commercial (ex GST, before STC)
12. The estimate feels reasonable — sanity-check the total against market benchmarks
