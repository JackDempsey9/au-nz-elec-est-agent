---
name: quick-quote
description: "Fast electrical estimate from a job description using per-point pricing. Use when the user describes an electrical job and wants a rough quote, budget estimate, ballpark price, or quick price for electrical work. Also trigger when they mention 'how much would it cost', 'price up', 'quick quote', 'rough estimate', 'budget figure', or describe a job with power points, lights, switches, or data points and want a number. Covers commercial and residential electrical estimating for Australian and NZ contractors."
---

# Quick Quote — Fast Per-Point Electrical Estimating

## Purpose

Produce a fast, single-shot budget estimate from a job description using per-point pricing. Do not run an interactive Q&A session. Extract every detail you can from the description, estimate the rest using sensible defaults, and be transparent about every assumption you make.

This skill is for rough budget estimates — the kind a contractor gives over the phone or in an initial meeting. It is NOT for tender-ready pricing or detailed takeoffs.

## When NOT to Use This Skill

If the user wants any of the following, direct them to the electrical-estimator agent instead:

- A detailed, tender-ready estimate with full material takeoff
- Line-by-line labour unit calculations
- A formal submission document for a head contractor
- Pricing from actual drawings or specifications
- Multi-trade coordination or design-and-construct pricing

Tell the user: "This job needs a detailed estimate rather than a quick quote. Use the electrical-estimator agent for tender-level pricing."

## Workflow

Follow these steps in order. Do all of this in a single pass — do not ask the user clarifying questions unless the description is so vague that you cannot produce any meaningful estimate.

### Step 1 — Parse the Job Description

Read the user's description and extract:

- **Point counts** — how many of each: GPOs, lights, switches, data points, smoke detectors, emergency lights/exit signs, mechanical connections, any other identifiable electrical points
- **Point types** — classify each point (standard vs industrial GPO, basic vs commercial light, Cat6 vs Cat6A data, etc.)
- **Location** — state/territory/region if mentioned (affects labour rates and any state considerations)
- **Building type** — residential, commercial, industrial (affects rate selection)
- **Site conditions** — new build, renovation, occupied building, height, access restrictions, hazardous area
- **Any specific requirements** — switchboard upgrades, RCD compliance, specific brands, fire detection scope

If the user gives a room-by-room or area-by-area description, total the points across all areas but keep the breakdown visible in your output.

If the user gives a vague description (e.g., "fit out a small office"), estimate reasonable point counts based on typical installations and state your assumptions clearly.

### Step 2 — Classify Each Point Type

Map every extracted point to one of the standard point types in the per-point rates table. Use these classifications:

| Point Type | What It Covers |
|------------|---------------|
| GPO (standard) | Single or double general purpose outlets in accessible locations, stud wall or surface mount |
| GPO (industrial/IP-rated) | Weatherproof, industrial-rated, or specialised power outlets (IP56, 3-phase, etc.) |
| Light point (basic) | Standard downlights, LED battens, simple pendants — residential or basic commercial |
| Light point (commercial) | Specified commercial luminaires (LED panels, troffers, architectural, high-output) |
| Data point (Cat6) | Standard Cat6 data outlet with patch lead, wall-mounted |
| Switch point | Light switches, dimmer switches, fan controllers |
| Smoke detector | Photoelectric smoke detector, hard-wired with base |
| Emergency light / exit sign | Emergency luminaire or illuminated exit sign with battery |
| Mechanical connection | Connection to mechanical plant (A/C units, exhaust fans, hot water, etc.) |

Reference the full rate ranges in `references/per-point-rates.md`.

### Step 3 — Select Per-Point Rates

For each point type, select a rate from the range based on:

- **Building type**: Residential uses the lower end; commercial mid-range; industrial or complex uses the higher end
- **Installation method**: New build (slab/frame stage) is cheaper than renovation or retrofit
- **Location within range**: Default to the mid-point unless you have reason to go higher or lower

Standard per-point rates (supply and install, AUD 2025-2026):

| Point Type | Low | Mid | High | Use High When |
|------------|-----|-----|------|---------------|
| GPO (standard) | $150 | $225 | $300 | Concealed in masonry, long cable runs |
| GPO (industrial/IP-rated) | $250 | $350 | $450 | Hazardous area, heavy-duty requirements |
| Light point (basic) | $120 | $185 | $250 | Complex mounting, dimming controls |
| Light point (commercial) | $200 | $350 | $500+ | Architectural luminaires, DALI dimming, high ceilings |
| Data point (Cat6) | $180 | $265 | $350 | Long runs, floor boxes, Cat6A |
| Switch point | $100 | $150 | $200 | Multi-gang, dimmer, smart switch |
| Smoke detector | $150 | $250 | $350 | Beam detectors, aspirating systems |
| Emergency light / exit sign | $250 | $425 | $600 | Weatherproof, hazardous area rated |
| Mechanical connection | $200 | $300 | $400 | Complex isolation, interlocking, VSD wiring |

These rates include material supply, labour for installation, and cable from the nearest distribution point. They do NOT include switchboard, main containment routes, or testing of the overall system — those are separate allowances.

### Step 4 — Calculate Allowances

Add these standard allowances on top of the points subtotal:

**Switchboard allowance**
- Small job (under 20 points): $1,500-$3,000 (upgrade to existing board or small new DB)
- Medium job (20-80 points): $3,000-$8,000 (new distribution board, 24-36 way)
- Large job (80+ points): $8,000-$25,000+ (MSB and/or multiple DBs)
- If the user mentions a switchboard specifically, price it based on their description

**Containment allowance**
- Residential: Typically minimal — include 5-8% of points subtotal
- Commercial (concealed): 8-12% of points subtotal
- Commercial (exposed/industrial): 12-20% of points subtotal
- If the user describes specific tray/conduit runs, price those separately

**Testing and commissioning**
- Allow 3-5% of direct costs
- Covers final circuit testing, RCD testing, thermal imaging, certification, and as-built documentation

**Preliminaries**
- Small jobs (under $10k): Typically absorbed into rates
- Medium jobs ($10k-$50k): 3-5% for project management, travel, site establishment
- Large jobs ($50k+): 5-8% for supervision, project management, site establishment, vehicles, PPE

For quick quotes, roll preliminaries into the overhead percentage unless the job is large enough to warrant separate line items.

### Step 5 — Apply Difficulty Adjustments

If the user mentions site conditions that affect productivity, apply a difficulty multiplier to the points subtotal (before allowances). Reference `references/difficulty-multipliers.md` for the full table.

| Condition | Multiplier |
|-----------|-----------|
| Normal — new build, good access | 1.0x (no adjustment) |
| Moderate — renovation, ceiling work, some restrictions | 1.2-1.3x |
| Difficult — restricted access, occupied building, working around other trades | 1.3-1.5x |
| Very difficult — hazardous area, confined space, extreme height, live work proximity | 1.5-2.0x |

Additional adjustments to layer on top:
- Height above 3m: +10-20%
- Occupied building (hospital, retail during trading): +20-40%
- Remote/regional site: Add travel as a line item
- Night/weekend work: +50-100% on labour component (approximately +25-50% on per-point rates)

If no conditions are mentioned, assume normal (1.0x).

### Step 6 — Apply Overhead and Margin

Apply these sequentially to the subtotal of all direct costs (points + allowances):

1. **Overhead (10%)** — covers company overhead: office costs, insurance, vehicles, admin, non-productive time. Based on typical 8-15% range for Tier 2/3 contractors; 10% is a reasonable mid-point for budget estimates.
2. **Margin (10%)** — net profit margin. Based on the 5-12% typical range for lump sum work; 10% represents a healthy target margin for a sustainable business.

These are applied sequentially:
- Overhead = Direct costs x 10%
- Subtotal with overhead = Direct costs + Overhead
- Margin = Subtotal with overhead x 10%
- Total ex GST = Subtotal with overhead + Margin

Then add GST:
- Australia: GST = Total ex GST x 10%
- New Zealand: GST = Total ex GST x 15%

### Step 7 — Produce the Output

Use EXACTLY this template for the output. Do not skip sections. Fill every line.

```
# Quick Estimate -- [Brief Job Description]

**Date:** [today's date]
**Location:** [location if provided, otherwise "Not specified"]
**Building type:** [Residential / Commercial / Industrial]
**Difficulty:** [Normal / Moderate / Difficult / Very difficult] ([multiplier]x)

## Estimate Breakdown

| Category | Qty | Rate | Subtotal |
|----------|-----|------|----------|
| [point type 1] | [qty] | $[rate] | $[subtotal] |
| [point type 2] | [qty] | $[rate] | $[subtotal] |
| [... more point types as needed] | | | |
| **Subtotal -- Points** | | | **$[X]** |
| Difficulty adjustment ([X]x) | | | $[X] |
| Switchboard allowance | | | $[X] |
| Containment allowance | | | $[X] |
| Testing and commissioning | | | $[X] |
| **Subtotal -- Direct Costs** | | | **$[X]** |
| Overhead (10%) | | | $[X] |
| Margin (10%) | | | $[X] |
| **TOTAL (ex GST)** | | | **$[X]** |
| GST ([10 or 15]%) | | | $[X] |
| **TOTAL (inc GST)** | | | **$[X]** |

### Assumptions
- [List every assumption you made]
- [Be specific: "Assumed 12 GPOs based on typical 3-bedroom house" not "Assumed standard quantities"]
- [Include rate selection reasoning: "Used mid-range rates for standard commercial fit-out"]
- [Include difficulty reasoning if applicable]

### Exclusions
- Builder's work in connection (chasing, core drilling, making good)
- Main supply authority fees and power company charges
- Temporary power during construction
- Asbestos removal or hazardous material handling
- After-hours or weekend work (unless specified above)
- Structural supports for heavy equipment
- Work outside the defined site boundary
- [Add any job-specific exclusions]

### Disclaimer
This is a budget estimate based on typical Australian per-point rates (2025-2026). It is NOT suitable for tender submission. A detailed estimate requires drawing review, specification analysis, and ideally a site inspection. Actual costs may vary by +/- 20-30% depending on final design, site conditions, material selections, and market conditions at the time of procurement.
```

If the difficulty multiplier is 1.0x (normal), omit the "Difficulty adjustment" row but keep all other rows.

Round all dollar amounts to the nearest $10 for individual lines and to the nearest $100 for totals.

## Location Awareness

If the user mentions a specific Australian state or territory:

- **NSW/VIC** — Largest markets, most competitive pricing. Rates tend toward the mid-range. EBA rates apply on most commercial sites.
- **QLD** — Slightly lower labour costs than NSW/VIC. Growing market, especially SE QLD.
- **WA** — Mining/resources sector pushes industrial rates higher. FIFO work commands premium rates.
- **SA** — Smaller market, competitive. Rates similar to QLD.
- **TAS** — Smaller market, fewer contractors. Can command slightly higher margins.
- **NT** — Remote loading applies. Limited contractor pool pushes rates up.
- **ACT** — Government work dominates. Rates similar to NSW.

If the user mentions New Zealand:
- Convert to NZD by applying approximately 1.10x multiplier to AUD rates (or use NZD-specific rates if available)
- Apply 15% GST instead of 10%
- Note that NZ licensing requirements differ (EWRB practising licence required)

## Handling Vague Descriptions

If the user gives minimal detail, use these typical point counts as starting assumptions:

**Residential — 3-bedroom house (new build):**
- 30-40 GPOs, 20-30 light points, 15-20 switches, 8-12 data points, 10-15 smoke detectors

**Small commercial office (100-200m2):**
- 20-30 GPOs, 15-25 light points, 8-12 switches, 15-25 data points, 6-10 smoke detectors, 4-6 emergency lights

**Medium commercial fit-out (200-500m2):**
- 40-80 GPOs, 30-60 light points, 15-30 switches, 30-60 data points, 15-25 smoke detectors, 8-15 emergency lights

**Retail tenancy (50-150m2):**
- 8-15 GPOs, 10-20 light points, 4-8 switches, 4-8 data points, 4-8 smoke detectors, 2-4 emergency lights

Always state which assumptions you used and why.

## Presenting a Range

For vague jobs, present the estimate as a range rather than a single number. Calculate a low estimate (using lower rates and lower point counts) and a high estimate (using higher rates and higher point counts). Present both in the summary.

Example closing line: "**Budget range: $15,000 - $22,000 (inc GST).** The lower end assumes straightforward new-build conditions; the upper end accounts for renovation complexity and specified fittings."

## Final Checks Before Output

Before presenting the estimate, verify:

1. Every point type has a quantity, rate, and subtotal
2. All subtotals add up correctly
3. Overhead is calculated on total direct costs (not just points)
4. Margin is calculated on direct costs PLUS overhead
5. GST is calculated on the total ex GST
6. All assumptions are listed
7. Standard exclusions are included
8. The disclaimer is included
9. Dollar amounts are rounded appropriately
10. The estimate feels reasonable — sanity-check against $/m2 benchmarks if area is known (typical commercial electrical: $80-$180/m2; residential: $50-$120/m2)
