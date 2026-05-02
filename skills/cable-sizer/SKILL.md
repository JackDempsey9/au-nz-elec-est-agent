---
name: cable-sizer
description: "Cable sizing calculations per AS/NZS 3008 for Australian and New Zealand electrical installations. Use when the user needs to select a cable size, check voltage drop, determine current rating, apply derating factors, or verify a cable selection for any circuit. Also trigger when they ask about cable sizing, what size cable they need, whether a cable is big enough, voltage drop calculations, or derating for grouped cables or high ambient temperatures. Handles both Australian (3008.1.1) and NZ (3008.1.2) conditions."
---

# Cable Sizer Skill

## Purpose

Calculate cable size per AS/NZS 3008 methodology for Australian and New Zealand electrical installations. Determine the minimum cable cross-sectional area that satisfies current-carrying capacity, voltage drop limits, and short-circuit withstand requirements for a given circuit. Output a structured cable sizing report with all derating factors, voltage drop calculations, and compliance notes.

## When to Use

Activate this skill when the user:
- Asks what size cable they need for a circuit
- Wants to check if a cable is big enough for a load
- Needs voltage drop calculations for a cable run
- Asks about derating factors for grouped or buried cables
- Wants to verify a cable selection against AS/NZS 3008
- Mentions cable sizing, current rating, or cable selection
- Describes a circuit (load, distance, installation method) and wants a cable recommendation
- Asks about the difference between TPS, XLPE, V-90, or other cable types for a specific application
- Needs to size submains, final subcircuits, or fire-rated circuits

## Required Inputs

Before performing any calculation, gather the following from the user. If any item is not provided, use the stated default or ask the user.

### Mandatory Inputs

1. **Load current (A)** -- or enough information to calculate it:
   - Direct current in amps, OR
   - Load in kW or kVA, plus power factor and phase configuration (single-phase or three-phase)
   - For motor loads, also ask for starting current multiplier or motor FLC (full load current)

2. **Cable length (m)** -- the circuit route length from the distribution board to the final point. Emphasise this is the actual cable route length including vertical risers, horizontal runs, and any detours around obstacles -- not the straight-line distance. If the user gives a straight-line distance, suggest adding 10-20% for routing.

3. **Installation method** -- how the cable is installed. Reference the installation method classifications:
   - `${CLAUDE_PLUGIN_ROOT}/skills/cable-sizer/references/derating-factors.md`
   - If the user is unsure, ask them to describe the physical installation (in wall, in conduit, clipped to tray, in ceiling space, underground, etc.) and map it to the correct method.

4. **Circuit type** -- what the cable is feeding:
   - Final subcircuit (GPOs, lighting, fixed appliance)
   - Submains (MSB to DB, DB to SDB)
   - Motor circuit
   - Fire-rated circuit (AS/NZS 3013 requirements apply)

5. **AU state or NZ** -- determines which part of AS/NZS 3008.1 applies:
   - AS/NZS 3008.1.1 for Australian conditions
   - AS/NZS 3008.1.2 for New Zealand conditions
   - This affects default ambient temperature and soil thermal resistivity assumptions

### Optional Inputs (defaults applied if not specified)

6. **Ambient temperature** -- the temperature of the environment surrounding the cable:
   - Default: 40 degrees C for Australia (per AS/NZS 3008.1.1 reference conditions)
   - Default: 30 degrees C for New Zealand (per AS/NZS 3008.1.2 reference conditions)
   - Ask for actual ambient if the installation is in a hot environment (e.g., roof space in summer, near heat sources, industrial process areas)

7. **Cable grouping** -- how many circuits or cables share the same containment:
   - Default: 1 circuit (no grouping derating)
   - If multiple cables run in the same conduit, trunking, or are bundled together, the grouping factor reduces the allowable current

8. **Cable type preference** -- the user may have a preference or the specification may nominate:
   - TPS (V-75) -- standard thermoplastic, 75 degrees C
   - V-90 -- PVC 90 degrees C, general purpose
   - X-90 (XLPE) -- cross-linked polyethylene, 90 degrees C, higher current capacity
   - LSF -- low smoke and fume, for enclosed/escape routes
   - Fire-rated -- AS/NZS 3013 compliant, for emergency circuits
   - Default: V-90 for final subcircuits, XLPE for submains, unless spec says otherwise

9. **Thermal insulation** -- whether the cable passes through or is surrounded by thermal insulation:
   - Default: No
   - If yes, apply insulation derating factor (0.5 to 0.75 depending on length enclosed)

10. **Buried depth** -- for underground cables:
    - Default: 500mm for domestic, 600mm for commercial/industrial
    - Deeper burial or different soil conditions may require additional derating

11. **Supply voltage** -- for voltage drop calculation:
    - Default: 230V single-phase, 400V three-phase (nominal for both AU and NZ)

12. **Protective device rating (In)** -- the circuit breaker or fuse rating protecting the circuit:
    - If not provided, select the standard protective device size that is greater than or equal to the design current (Ib)
    - Standard sizes: 6, 10, 16, 20, 25, 32, 40, 50, 63, 80, 100, 125, 160, 200, 250, 315, 400, 500, 630 A

## Calculation Workflow

Follow these steps in order. Do not skip any step. Document each intermediate result.

### Step 1 -- Determine Design Current (Ib)

Calculate the design current from the load information provided.

**For resistive loads (heating, lighting, GPOs):**
- Single-phase: Ib = P / (V x PF) where P = watts, V = 230V, PF = power factor (use 1.0 for resistive if not stated)
- Three-phase: Ib = P / (sqrt(3) x V x PF) where P = watts, V = 400V

**For motor loads:**
- Use the motor full load current (FLC) from the nameplate or manufacturer data
- Account for starting current: motor starting current is typically 6-8x FLC for DOL start, 2-3x for star-delta or soft starter
- The cable must carry the running current continuously, but the protective device must allow for starting inrush

**For mixed loads:**
- Sum the individual currents, applying diversity factors where appropriate per AS/NZS 3000
- Note: diversity is a design decision -- if in doubt, do not apply diversity (conservative approach)

### Step 2 -- Select Protective Device Rating (In)

The protective device (circuit breaker or fuse) must satisfy:

- In >= Ib (the device rating must be at least as large as the design current)
- Select the next standard size up from Ib

Standard protective device ratings (A): 6, 10, 16, 20, 25, 32, 40, 50, 63, 80, 100, 125, 160, 200, 250, 315, 400, 500, 630

If the user has already specified a protective device rating, use that value and verify it is adequate (In >= Ib).

### Step 3 -- Apply Installation Method Classification

Map the physical installation to the correct reference method using:
- `${CLAUDE_PLUGIN_ROOT}/skills/cable-sizer/references/derating-factors.md`

The installation method determines the base current-carrying capacity from the cable rating tables.

### Step 4 -- Apply Derating Factors

Calculate all applicable derating factors and their product.

**Temperature derating (Ct):**
- Look up the derating factor for the actual ambient temperature and cable insulation type
- Reference: `${CLAUDE_PLUGIN_ROOT}/skills/cable-sizer/references/derating-factors.md`
- At reference temperature (40 degrees C for AU V-90 cables), the factor is 1.0
- At higher temperatures, the factor decreases (cable can carry less current)
- At lower temperatures, the factor increases (cable can carry more current)

**Grouping derating (Cg):**
- Look up the derating factor for the number of circuits grouped together and the installation method
- Reference: `${CLAUDE_PLUGIN_ROOT}/skills/cable-sizer/references/derating-factors.md`
- A single isolated circuit has a grouping factor of 1.0
- More circuits grouped together means a lower factor (each cable can carry less current)

**Thermal insulation derating (Ci):**
- If the cable passes through thermal insulation, apply a derating factor of 0.5 to 0.75
- 0.5 applies where the cable is completely surrounded by insulation for more than 0.5m
- 0.75 applies where the cable touches insulation on one side or passes through insulation for less than 0.5m
- If no thermal insulation contact, Ci = 1.0

**Buried cable derating (Cs):**
- For underground cables, soil thermal resistivity and burial depth affect the rating
- Standard reference conditions assume 1.0 degrees C.m/W soil resistivity at standard depth
- Different soil conditions or depths require derating -- consult AS/NZS 3008.1 tables

**Combined derating factor:**
- Cd = Ct x Cg x Ci x Cs
- All factors are multiplied together

### Step 5 -- Determine Minimum Cable Size for Current-Carrying Capacity

The cable must have a tabulated current rating (It) such that:

**It >= In / Cd**

Where:
- It = tabulated current-carrying capacity of the cable (from cable rating tables)
- In = protective device rating from Step 2
- Cd = combined derating factor from Step 4

Look up the minimum cable size that satisfies this requirement using the cable current rating tables:
- `${CLAUDE_PLUGIN_ROOT}/skills/cable-sizer/references/cable-current-ratings.md`

Select the cable type appropriate to the application (V-90 for general wiring, XLPE for submains, etc.):
- `${CLAUDE_PLUGIN_ROOT}/skills/cable-sizer/references/cable-types.md`

### Step 6 -- Check Voltage Drop

Calculate the voltage drop for the cable size selected in Step 5.

**Voltage drop formula:**
- Refer to: `${CLAUDE_PLUGIN_ROOT}/skills/cable-sizer/references/voltage-drop-formulas.md`
- Single-phase: Vd = (I x L x mV/A.m) / 1000 volts
- Three-phase: Vd = (I x L x mV/A.m) / 1000 volts (using three-phase mV/A.m values)
- Where I = design current (Ib), L = cable route length (m), mV/A.m = millivolt drop per amp per metre from the cable tables

**Voltage drop limits per AS/NZS 3000:**
- Maximum 5% from the point of supply to the most distant point of utilisation
- This 5% is the TOTAL voltage drop across the entire installation (submains + final subcircuit combined)
- For lighting circuits, 3% maximum is recommended to avoid visible flicker and dimming
- If the submains already consume some of the 5% budget, less is available for the final subcircuit

**Calculate percentage voltage drop:**
- Vd% = (Vd / Vs) x 100
- Where Vs = 230V (single-phase) or 400V (three-phase)

**If voltage drop exceeds the limit:**
- Increase the cable size to the next standard size and recalculate
- Repeat until the voltage drop is within the allowable limit
- Note: for long cable runs, voltage drop often governs the cable size rather than current-carrying capacity

### Step 7 -- Check Short-Circuit / Fault Current Rating

For submains and larger circuits, verify the cable can withstand the prospective fault current for the duration of the protective device clearing time.

**Adiabatic equation:**
- k squared x S squared >= I squared x t
- Where k = cable constant (depends on conductor and insulation material), S = cable cross-sectional area (mm squared), I = prospective fault current (A), t = protective device clearing time (seconds)

**Typical k values:**
- Copper conductor with PVC insulation: k = 115
- Copper conductor with XLPE insulation: k = 143
- Aluminium conductor with PVC insulation: k = 76

If the user does not know the prospective fault current, note that this check should be performed by the electrical designer with the actual fault level data from the network operator. For most final subcircuits with standard circuit breakers, this check is satisfied by default for cable sizes selected on current rating.

### Step 8 -- Select Final Cable Size

The final cable size is the LARGER of:
- The cable size required for current-carrying capacity (Step 5)
- The cable size required for voltage drop compliance (Step 6)
- The cable size required for fault current withstand (Step 7)

If the voltage drop requirement drives a larger cable, note this in the report -- it is common for long runs.

### Step 9 -- Document the Result

Present the complete cable sizing report in the output format below.

## AU vs NZ Differences

Apply the correct standard part based on the user's location:

| Aspect | Australia | New Zealand |
|--------|-----------|-------------|
| **Standard** | AS/NZS 3008.1.1 | AS/NZS 3008.1.2 |
| **Default ambient (air)** | 40 degrees C | 30 degrees C |
| **Soil thermal resistivity** | 1.2 degrees C.m/W (typical) | 1.0 degrees C.m/W (typical) |
| **Temperature derating** | Based on 40 degrees C reference | Based on 30 degrees C reference |

This means that for the same cable type and installation method:
- NZ cables have slightly higher base current ratings (lower reference ambient temperature)
- AU cables require less derating when operating at 30-35 degrees C (already referenced to 40 degrees C)
- Underground cable ratings differ due to different soil thermal resistivity assumptions

Always state which part of the standard is being applied in the report header.

## Output Format

Present results using this structure:

```
# Cable Sizing Report

**Circuit:** [description from user -- e.g., "Submains to DB-L1, Level 1 Lighting"]
**Standard:** AS/NZS 3008.1.[1/2] ([AU/NZ])

| Parameter | Value |
|-----------|-------|
| Design current (Ib) | [X] A |
| Protective device (In) | [X] A |
| Installation method | [method ref -- e.g., Method B: enclosed in conduit] |
| Ambient temperature | [X] degrees C |
| Temperature derating (Ct) | [factor] |
| Grouping derating (Cg) | [factor -- state number of grouped circuits] |
| Thermal insulation derating (Ci) | [factor] |
| Combined derating (Cd) | [product of all factors] |
| Required current capacity (It >= In/Cd) | [X] A |
| **Selected cable** | **[size] mm2 [type] [cores -- e.g., 2C+E or 4C+E]** |
| Cable current rating (tabulated) | [X] A |
| Voltage drop | [X]% ([X] V over [X]m) |
| Maximum allowed | [5% or 3% for lighting] |
| **Voltage drop: PASS/FAIL** | |

### Calculation Summary

[Brief narrative explaining which factor governed the cable selection -- current rating or voltage drop. Note any factors that were close to the limit.]

### Compliance Notes

- [Note if RCDs are required on the circuit per AS/NZS 3000:2018]
- [Note if the circuit is a fire-rated circuit requiring AS/NZS 3013 cable and containment]
- [Note any fault loop impedance considerations]
- [Note if the voltage drop budget is shared with other parts of the installation -- e.g., submains voltage drop leaves X% for final subcircuits]
- [Note any assumptions made -- e.g., assumed ambient temperature, assumed single circuit grouping]

### Disclaimer

Cable sizing guidance based on AS/NZS 3008 methodology using representative current rating and voltage drop values. This calculation is for guidance and preliminary design only. Final cable selection must be verified by a qualified electrical engineer or licensed electrician against the current edition of AS/NZS 3008.1.1 (AU) or AS/NZS 3008.1.2 (NZ), taking into account site-specific conditions, actual prospective fault levels, and the requirements of the relevant network operator. The designer of the electrical installation retains responsibility for all cable sizing decisions.
```

## Multiple Circuit Sizing

If the user asks for multiple circuits to be sized (e.g., a full switchboard schedule), present a summary table first, then provide the detailed calculation for each circuit:

```
## Summary

| Circuit | Load | Cable | Size | Vd% | Status |
|---------|------|-------|------|-----|--------|
| [name] | [X]A | [type] | [X]mm2 | [X]% | PASS |
| [name] | [X]A | [type] | [X]mm2 | [X]% | PASS |
```

Then include individual detailed reports for each circuit.

## Common Scenarios -- Quick Reference

These are common circuit configurations an electrician might ask about. Use as a starting point, but always run the full calculation.

**Domestic final subcircuits (AU, V-90 TPS):**
- 20A GPO circuit, short run (<30m): typically 2.5mm2
- 20A GPO circuit, long run (>30m): check voltage drop -- may need 4mm2
- 32A cooker/oven circuit: typically 6mm2
- Lighting circuit (10A or 16A): typically 1.5mm2

**Commercial submains (XLPE):**
- 63A DB: typically 16mm2 (short run) to 25mm2 (long run)
- 100A DB: typically 25mm2 to 35mm2
- 200A DB: typically 70mm2 to 95mm2

**Long runs -- voltage drop warning:**
- Any single-phase circuit over 40m: always check voltage drop
- Any three-phase submains over 50m: always check voltage drop
- Shed/outbuilding supply runs of 80-100m+: voltage drop will almost certainly govern

These are indicative only and must be confirmed by the full calculation workflow above.

## Cable Type Selection Guidance

Refer to the cable types reference for detailed information:
- `${CLAUDE_PLUGIN_ROOT}/skills/cable-sizer/references/cable-types.md`

**General rules:**
- Final subcircuits in buildings: V-90 (TPS) is the standard choice
- Submains (MSB to DB): XLPE (X-90) is preferred for higher current capacity per size
- Fire-rated circuits: must use AS/NZS 3013 compliant fire-rated cable -- not optional
- Escape routes, enclosed public areas: LSF (Low Smoke and Fume) cable may be specified
- Solar DC runs: PV1-F cable (UV resistant, 120 degrees C rated)
- Underground: use cables rated for direct burial or install in conduit with appropriate cable type

## Notes on AS/NZS 3008 Tables

The current-carrying capacity tables and mV/A.m values referenced in this skill are representative values derived from AS/NZS 3008 methodology for common cable types and installation methods. The tables in AS/NZS 3008 are copyrighted by Standards Australia and Standards New Zealand. The representative values provided in the reference files are for guidance purposes to enable preliminary cable sizing calculations. For final design and compliance verification, always refer to the current edition of AS/NZS 3008.1.1 (AU) or AS/NZS 3008.1.2 (NZ).

## Error Handling

If the user provides incomplete information:
1. Perform the calculation with stated defaults and clearly mark all assumptions in the report
2. Flag which assumptions could materially affect the result (e.g., "If the ambient temperature is actually 50 degrees C instead of the assumed 40 degrees C, the cable size would increase to [X] mm2")
3. Recommend the user confirm critical inputs before ordering cable

If the calculation produces a result that seems unusual:
- Cable size larger than 300mm2 for a single circuit: suggest parallel cable runs
- Voltage drop exceeding 5% even with the largest practical cable size: suggest relocating the distribution board closer to the load, or using a higher supply voltage (e.g., three-phase instead of single-phase)
- Design current exceeding 630A: this is beyond standard low-voltage cable sizing and requires specialist design
