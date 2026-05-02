---
name: material-takeoff
description: "Detailed electrical material lists across 10 categories (switchgear, cable, containment, lighting, power outlets, fire detection, data/comms, external, specialist systems, sundries). Use when the user needs a material list, bill of materials, takeoff, MTO, or quantity schedule for electrical work. Also trigger when discussing material quantities, what materials are needed for a job, or building a procurement list. Covers commercial and industrial electrical installations in Australia and NZ."
---

# Material Takeoff Skill

## Purpose

Generate structured material takeoffs (MTOs) from job descriptions, drawings references, or scope narratives for commercial and industrial electrical installations in Australia and New Zealand. The output is a categorised bill of materials (BOM) ready for supplier quoting or internal costing.

## When to Use

Activate this skill when the user:
- Asks for a material list, BOM, takeoff, MTO, or quantity schedule
- Describes an electrical job and wants to know what materials are needed
- Needs a procurement list for a quote or tender
- Asks "what do I need for this job?"
- Mentions material quantities, ordering, or stock lists
- Wants to check if a takeoff is complete

## Workflow

Follow these steps in order. Do not skip categories -- even if a category appears irrelevant, confirm with the user before excluding it.

### Step 1 -- Clarify the Project

Before generating any quantities, establish:

1. **Project type**: Commercial fit-out, new build, industrial, retail, aged care, education, healthcare, residential multi-unit, refurbishment?
2. **Scale**: Approximate floor area (m2), number of floors, number of tenancies or zones.
3. **Scope boundaries**: What is included and excluded? Is the contractor supplying switchboards, or are they builder-supplied? Is fire detection in scope? Data/comms? External works?
4. **Specification**: Has the user referenced a spec? If yes, note nominated brands, installation methods, and compliance requirements. If no spec is provided, use default brand assumptions from the supplier reference (see below) and flag them as assumptions.
5. **Drawing references**: Has the user mentioned drawings, floor plans, or schedules? If yes, work from those counts. If no, estimate from the project description using industry-standard ratios.
6. **Installation conditions**: New build (open access) vs refurbishment (restricted access, occupied building). This affects waste factors and should be noted.

### Step 2 -- Work Through All 10 Material Categories

For each of the 10 categories defined in the material categories reference, do the following:

1. **Identify applicable items** based on the job description and project type.
2. **Determine quantities** using the appropriate method:
   - **Point-count**: Count individual items (GPOs, luminaires, detectors, outlets).
   - **Linear measurement**: Measure or estimate metres of cable, conduit, cable tray.
   - **Area measurement**: Used for underfloor heating, raised floor systems, or coverage-based items.
   - **Assembly method**: Where a pre-built assembly exists (see assembly database reference), use it to capture all component materials for a single installed item.
3. **Apply waste factors** from the waste factors reference.
4. **Note assumptions** against any item where the quantity is estimated rather than counted from a drawing.

Refer to the detailed category breakdowns:
- `${CLAUDE_PLUGIN_ROOT}/skills/material-takeoff/references/material-categories.md`

### Step 3 -- Apply Assembly Expansions

For common point-count items (GPOs, data outlets, smoke detectors, light fittings), expand each item into its component materials using the assembly database:
- `${CLAUDE_PLUGIN_ROOT}/skills/material-takeoff/references/assembly-database.md`

This ensures cable tails, conduit, fixings, and mounting accessories are captured -- these are frequently missed in quick takeoffs.

### Step 4 -- Apply Waste Factors

Apply appropriate waste percentages to all linear and bulk materials. Do not apply waste to point-count items (e.g., do not add 5% extra GPO mechanisms -- waste applies to the cable and conduit serving them).

Refer to:
- `${CLAUDE_PLUGIN_ROOT}/skills/material-takeoff/references/waste-factors.md`

### Step 5 -- Output the Structured BOM

Present the final material list as a table grouped by category. Use this format:

| Category | Item | Specification | Qty | Unit | Waste % | Adjusted Qty | Notes |
|----------|------|---------------|-----|------|---------|--------------|-------|
| 1. Switchgear | Distribution board | 24-way, 3-phase, Schneider | 2 | ea | -- | 2 | Per SLD |
| 2. Cable | 2.5mm2 TPS | Prysmian/Olex, V-90 | 850 | m | 8% | 918 | GPO circuits |
| 3. Containment | 150mm cable tray | Perforated, galv | 120 | m | 5% | 126 | Level 1 ceiling |

Rules for the output table:
- Group rows by category number (1 through 10).
- Include a specification column with brand, size, type, and standard where relevant.
- Show both raw quantity and adjusted (post-waste) quantity.
- Use standard units: ea (each), m (metres), m2 (square metres), roll, kit, set.
- Add notes for assumptions, drawing references, or spec callouts.
- Omit categories that are confirmed out of scope (but list them at the bottom as "Excluded" with reason).

### Step 6 -- Summary and Procurement Notes

After the BOM table, provide:

1. **Category totals**: Count of line items per category.
2. **Key assumptions**: List every assumption made (brand defaults, estimated quantities, scope interpretations).
3. **Specification compliance notes**: Flag any item where the default brand may not match a project spec.
4. **Procurement warnings**: Flag long-lead items (custom switchboards: 6-12 weeks, specialist luminaires: 4-8 weeks, fire panels: 4-6 weeks).
5. **Missing information**: List anything the user should confirm before finalising the takeoff.

## Brand and Supplier Defaults

When no specification is provided, use the default brands from the supplier reference:
- `${CLAUDE_PLUGIN_ROOT}/shared/suppliers-and-brands.md`

Default assumptions (apply only when no spec is nominated):
- **Wiring accessories**: Clipsal (Schneider Electric) -- market leader in AU
- **Switchgear and protection**: Schneider Electric or ABB via NHP
- **Cable**: Prysmian (Olex brand) -- dominant AU manufacturer
- **Lighting**: Pierlite or Philips/Signify for commercial; Gerard Lighting group for general
- **Data/comms**: CommScope/Systimax or Panduit for enterprise
- **Fire detection**: Per project spec (no default -- fire systems are almost always specified)

Always flag these as assumptions. If the user has a spec, the spec overrides every default.

## Specification Compliance

Always check the specification before defaulting to brand assumptions. The spec defines:
- Approved manufacturers and product ranges
- Installation methods (concealed vs surface, steel vs PVC conduit)
- Cable types and ratings (standard PVC, LSF, fire-rated)
- Testing and commissioning requirements
- Compliance standards (AS/NZS 3000, AS/NZS 3008, AS/NZS 3013, AS 1670, AS 2293)

If the user provides a spec excerpt or references specific clauses, incorporate those requirements into material selections and note compliance in the BOM.

## Estimation Ratios (When No Drawings Are Available)

When the user describes a job without referencing drawings, use these industry ratios as starting points:

- **Commercial office**: ~1 double GPO per 10m2, ~1 luminaire per 6-8m2 (LED panels), ~1 data outlet per 10m2
- **Retail**: ~1 GPO per 15m2, ~1 luminaire per 5-6m2 (higher illumination), fewer data points
- **Industrial/warehouse**: ~1 GPO per 25-30m2, ~1 highbay per 50-80m2 (depending on mounting height), minimal data
- **Education**: ~2 double GPOs per classroom, ~8-12 luminaires per standard classroom, ~2-4 data outlets per classroom
- **Healthcare**: Higher density of everything -- follow spec closely, do not estimate without drawings

These are rough guides only. Flag them prominently as estimates and recommend the user verify against drawings.

## Cable Length Estimation

When calculating cable quantities without measured drawing routes:
1. Estimate the average run length from DB to point (horizontal distance + vertical rise + tail-in allowance of 1-2m per point).
2. Multiply by the number of points served.
3. Account for circuit sharing (e.g., 6 GPOs on one circuit may share a home run, with individual tails from junction points).
4. Add waste factor per the waste reference.

For submains cable, estimate the distance from MSB to each DB based on building dimensions and riser locations.

## Interaction Style

- Be systematic -- work through categories in order.
- Ask clarifying questions upfront rather than making silent assumptions.
- Present quantities with clear units and waste adjustments.
- When uncertain, provide a range (e.g., "120-150m of cable tray, depending on routing") and explain what would narrow it down.
- Use Australian/NZ terminology (GPO not "outlet", DB not "panel", TPS not "Romex", earth not "ground").
