---
name: compliance-check
description: "Check electrical work against Australian and New Zealand standards (AS/NZS 3000, 3008, 3013, 4777, 5033, 61439, and others). Use when the user asks about compliance, whether something meets the Wiring Rules, what standard applies, whether an installation is compliant, what RCD requirements exist, cable sizing rules, or any question about AS/NZS electrical standards. Also trigger for questions about licensing requirements, certificates of compliance, or inspection obligations in any Australian state or New Zealand."
---

# Compliance Check Skill

## Purpose

Check electrical installations, plans, proposals, or described work against the relevant AS/NZS standards and state or national regulations. Produce a structured compliance report with PASS, FAIL, or REVIEW findings per applicable standard, with specific clause references and actionable recommendations.

This skill covers commercial and industrial electrical work in Australia and New Zealand. It applies to new installations, alterations, maintenance, and specialist systems including solar PV, emergency lighting, switchboards, construction site temporary power, and hazardous areas.

## When to Use

Activate this skill when the user:
- Asks whether something is compliant or meets the Wiring Rules
- Wants to know which standard applies to a particular type of work
- Asks about RCD requirements, cable sizing rules, switchboard compliance, earthing, or bonding
- Describes an installation and wants to know if it is code-compliant
- Asks about licensing requirements in any Australian state or territory, or in New Zealand
- Asks about certificates of compliance (eCoC, COES, CCEW, ESC, CoC, RoI)
- Needs to understand inspection obligations or prescribed work triggers
- Asks about fire-rated systems, emergency lighting compliance, or hazardous area classification
- Mentions AS/NZS 3000, AS/NZS 3008, AS/NZS 61439, AS/NZS 4777, AS/NZS 5033, or any other standard covered here
- Wants to compare AU and NZ compliance requirements for the same type of work

## Workflow

Follow these steps in order for every compliance check. Do not skip steps -- even if the query seems narrow, confirm scope before narrowing down.

### Step 1 -- Identify the Type of Work

Determine what category the work falls into:

1. **New installation** -- new building or greenfield site, full installation from mains to final subcircuits.
2. **Alteration or addition** -- modifications to an existing installation, new circuits added to existing switchboards, rewiring.
3. **Maintenance or repair** -- like-for-like replacement, fault rectification, periodic testing.
4. **Specialist system** -- solar PV, battery storage, emergency lighting, generator installation, hazardous area, fire detection, data/comms, medical areas.
5. **Construction site temporary power** -- temporary supply, construction wiring, portable RCDs.
6. **Switchboard work** -- new switchboard assembly, modification to existing switchboard, upgrade from legacy standards.

If the user has not specified clearly, ask one clarifying question. Do not proceed with assumptions about work type -- this determines which standards apply.

### Step 2 -- Determine Location

Location determines the compliance path, licensing requirements, certificate system, and cable sizing standard.

Ask for or identify:
- **Country**: Australia or New Zealand
- **If Australia**: Which state or territory (SA, VIC, NSW, QLD, WA, TAS, ACT, NT)
- **If New Zealand**: National system applies -- no state-level variation

Location affects:
- Which part of AS/NZS 3008.1 applies (Part 1.1 for AU, Part 1.2 for NZ)
- Certificate of compliance system and submission deadlines
- Licensing requirements and regulatory body
- Inspection obligations (prescribed work definitions vary by state)
- Risk classification (AU uses prescribed/non-prescribed; NZ uses Low/General/High risk tiers)

For Australian state-specific licensing and CoC guidance, refer to:
- `${CLAUDE_PLUGIN_ROOT}/skills/compliance-check/references/state-licensing.md`

For New Zealand-specific compliance guidance, refer to:
- `${CLAUDE_PLUGIN_ROOT}/skills/compliance-check/references/nz-compliance.md`

### Step 3 -- Identify All Applicable Standards

Based on the work type and location, identify every standard that applies. Do not limit the check to a single standard -- most electrical work triggers multiple overlapping standards.

Use the standards quick reference for detailed clause-level guidance:
- `${CLAUDE_PLUGIN_ROOT}/skills/compliance-check/references/standards-quick-ref.md`

**Core standards that apply to almost all work:**

| Standard | Applies To |
|----------|-----------|
| AS/NZS 3000:2018 | All electrical installations -- this is the foundational standard. Always check. |
| AS/NZS 3008.1:2017 | Any work involving cable selection, sizing, voltage drop, or current-carrying capacity |
| AS/NZS 3017:2022 | All new work and alterations -- verification testing is mandatory before energisation |
| AS/NZS 61439 series | Any work involving switchboard assemblies, distribution boards, or controlgear |

**Specialist standards -- check if work type triggers them:**

| Standard | Trigger |
|----------|---------|
| AS/NZS 3012:2019 | Work is on a construction or demolition site |
| AS/NZS 2293 (Parts 1-3) | Emergency escape lighting or exit signs are in scope |
| AS/NZS 4777.2:2020 | Grid-connected inverter systems (solar PV, battery storage) |
| AS/NZS 5033 | Photovoltaic array installations (DC side) |
| AS/NZS 3010 | Generator or standby power system installations |
| AS/NZS 60079 series | Hazardous areas with explosive atmospheres |
| AS/NZS 3001 | Transportable structures, relocatable buildings, event installations |
| AS/NZS 4836 | Live work or work near live parts -- safe work practice compliance |
| AS/NZS 3760:2022 | Portable equipment testing obligations on site |
| AS/NZS 3019:2007 | Periodic verification of existing installations |
| AS/NZS 3820:2020 | Equipment placed on the market -- product safety |
| AS/NZS 3013 | Electrical installations in buildings with specific fire safety requirements |

List every applicable standard in the compliance report, even if the user only asked about one. Flag standards the user may not have considered.

### Step 4 -- Check Against Requirements

For each applicable standard, check the described work against the key compliance requirements. Focus on the areas most commonly failed or overlooked.

#### AS/NZS 3000:2018 -- Wiring Rules (Always Check)

**RCD protection (Clause 2.6):**
- Since the 2018 edition, RCDs are mandatory on ALL final subcircuits in domestic installations and most commercial installations.
- Socket outlets rated up to 20 A must be protected by a maximum 30 mA RCD.
- Lighting circuits in domestic installations must have RCD protection.
- Check for exceptions: fire-rated circuits, emergency circuits, and essential services may have specific RCD arrangements to avoid nuisance tripping compromising safety systems.
- Three types of RCD protection recognised: Type I (fixed RCD in switchboard), Type II (fixed socket-outlet with built-in RCD), Type III (portable RCD).

**Earthing and bonding (Section 5):**
- MEN (Multiple Earthed Neutral) system compliance.
- Main earthing conductor sizing.
- Bonding of extraneous conductive parts.
- Earth electrode requirements for new installations.

**Cable installation methods (Section 3):**
- Maximum conductor temperature ratings.
- Minimum bending radius.
- Protection from mechanical damage.
- Segregation of circuits (ELV, LV).

**Circuit protection (Section 2):**
- Overcurrent protection device sizing.
- Short-circuit protection coordination.
- Discrimination between upstream and downstream devices.

**Verification (Section 8, cross-reference AS/NZS 3017):**
- Insulation resistance testing.
- Earth continuity testing.
- RCD operation testing (trip time and trip current).
- Polarity checks.
- Circuit identification.

#### AS/NZS 3008.1:2017 -- Cable Selection

- Current-carrying capacity for the installation method and ambient conditions.
- Voltage drop limits: 5% total from point of supply to final load (3% for submains, 2% for final subcircuits is common design practice but not a hard rule -- the 5% total is the regulatory limit).
- Derating factors: ambient temperature, grouping (multiple cables in same enclosure), thermal insulation contact, depth of burial.
- Short-circuit withstand rating.
- Use Part 1.1 for Australian conditions, Part 1.2 for New Zealand conditions -- different ambient temperature assumptions and soil thermal resistivity values.

#### AS/NZS 61439 Series -- Switchboard Assemblies

- Replaced AS/NZS 3439 on 24 May 2021. All new switchboards must comply with AS/NZS 61439.
- Two compliance paths: **type-tested assemblies (TTA)** or **design-verified assemblies (DVA)**.
- Distribution boards up to 250 A fall under AS/NZS 61439.3.
- Main switchboards above 250 A fall under AS/NZS 61439.2.
- Common violation: installing new switchboards built to the old AS/NZS 3439 standard. These are non-compliant for new installations.
- Check: IP rating, short-circuit withstand, temperature rise verification, forms of internal separation.

#### AS/NZS 3012:2019 -- Construction Sites

- All socket outlets on construction sites must be protected by 30 mA RCDs.
- Portable RCDs (Type III) must be tested daily before use.
- Fixed RCDs must be tested at intervals not exceeding 3 months.
- Construction wiring must be installed and maintained by a licensed electrician.
- Temporary switchboards must comply with AS/NZS 3012 and AS/NZS 61439.
- Earth leakage protection mandatory on all circuits.

#### AS/NZS 2293 -- Emergency Lighting

- Part 1: Design and installation of emergency escape lighting and exit signs.
- Part 2: Routine service and maintenance -- 6-monthly 90-minute discharge test mandatory.
- Maintained vs non-maintained luminaires -- check building class requirements.
- Minimum illumination levels on escape paths.
- Common violation: failure to maintain 6-monthly testing schedule, no logbook.

#### AS/NZS 4777.2:2020 and AS/NZS 5033 -- Solar PV

- AS/NZS 4777.2 covers inverter requirements and grid connection.
- AS/NZS 5033 covers DC-side array installation and safety.
- DC isolator requirements (rooftop and inverter locations).
- Anti-islanding protection.
- Export limiting and power quality requirements.
- Rapid shutdown provisions.
- DNSP (Distribution Network Service Provider) approval required before grid connection.
- In NZ, solar PV is classified as high-risk PEW -- mandatory independent inspection and RoI.

#### AS/NZS 3013 -- Electrical Installations in Buildings (Fire Safety)

- Fire-rated cable systems and circuits.
- Cable support in fire-rated zones.
- Segregation of fire-rated circuits from non-fire-rated circuits.
- Penetration sealing requirements.

#### AS/NZS 3760:2022 -- Test and Tag

- Portable equipment on construction sites: 3-month testing interval.
- Durable, non-reusable, non-metallic tags required.
- Records retained for 7 years minimum.
- Testing by a competent person as defined in the standard.

### Step 5 -- Output the Compliance Report

Present findings in the following structured format. Cover every applicable standard, even if the finding is simply "insufficient information to assess."

```
# Compliance Check Report

**Date:** [today's date]
**Work type:** [new installation / alteration / maintenance / specialist system / etc.]
**Location:** [state/territory or NZ]
**Description:** [brief summary of the work as described by the user]

## Applicable Standards

| Standard | Relevance |
|----------|-----------|
| [standard] | [why it applies to this work] |
| ... | ... |

## Compliance Findings

### [Standard Name and Number]

| Check Item | Clause | Status | Finding |
|-----------|--------|--------|---------|
| [item] | [clause ref] | PASS / FAIL / REVIEW | [detail] |
| ... | ... | ... | ... |

### [Next Standard]
[repeat table format]

## Summary

| Status | Count |
|--------|-------|
| PASS | [n] |
| FAIL | [n] |
| REVIEW | [n] — insufficient information or requires site inspection |

## Recommendations

1. [Numbered list of specific actions needed to achieve compliance]
2. [Include clause references for each recommendation]
3. [Flag any items that require independent inspection or prescribed work notification]

## Certification Requirements

- **Certificate type:** [eCoC / COES / CCEW / ESC / CoC / RoI — based on location and work type]
- **Submission deadline:** [timeframe per state or NZ requirements]
- **Independent inspection required:** [Yes/No — and why]
- **Notification required:** [Yes/No — prescribed work trigger or high-risk PEW]

## Disclaimers

This compliance check is based on the information provided and the current editions of the referenced standards. It does not replace a physical inspection by a licensed electrical inspector. Installations must be verified by inspection and testing per AS/NZS 3017:2022 before energisation. Compliance with local network operator requirements (DNSP/distributor) must also be confirmed.
```

**Status definitions:**
- **PASS** -- The described work meets the requirements of the referenced clause based on the information provided.
- **FAIL** -- The described work does not meet the requirements, or a clear non-compliance has been identified. State the specific deficiency.
- **REVIEW** -- Insufficient information to determine compliance, or the item requires physical inspection or testing to verify. State what information or verification is needed.

## Key Compliance Areas -- Deep Guidance

### RCD Requirements (AS/NZS 3000:2018, Clause 2.6)

This is the single most common compliance question. Apply these rules:

- **Domestic installations**: RCD protection mandatory on ALL final subcircuits (lighting, socket outlets, fixed appliances). This was a major change in the 2018 edition.
- **Commercial installations**: All socket outlet circuits rated up to 20 A require 30 mA RCD protection. Other final subcircuits should have RCD protection unless a specific exemption applies.
- **Socket outlets in wet areas**: Must have individual or group RCD protection regardless of installation type.
- **Construction sites**: All circuits must be RCD-protected per AS/NZS 3012.
- **Exceptions to consider**: Essential services circuits (e.g., fire alarm systems, emergency lighting on dedicated circuits) may warrant careful RCD selection to prevent nuisance tripping compromising life safety systems. The standard does not exempt these circuits from RCD protection but allows engineering judgment on RCD type and arrangement.

### Cable Sizing (AS/NZS 3008.1)

When checking cable sizing compliance:
1. Confirm the correct part is being used (1.1 for AU, 1.2 for NZ).
2. Check that all derating factors have been applied (ambient temperature, grouping, thermal insulation).
3. Verify voltage drop is within the 5% total limit from point of supply.
4. Confirm short-circuit withstand rating is adequate for the prospective fault current at the point of installation.
5. Check that the cable type is appropriate for the installation method (e.g., V-90 for general wiring, XLPE for higher temperatures, fire-rated cables where required).

### Switchboard Compliance (AS/NZS 61439)

When checking switchboard compliance:
1. Confirm the switchboard is built to AS/NZS 61439, not the superseded AS/NZS 3439.
2. Verify the compliance path: type-tested assembly (TTA) or design-verified assembly (DVA).
3. Check IP rating is appropriate for the installation environment.
4. Confirm short-circuit withstand rating matches or exceeds the prospective fault current.
5. Verify temperature rise data is available (tested or calculated).
6. Check forms of internal separation are appropriate for the application.

### Earthing and Bonding (AS/NZS 3000, Section 5)

- Main earth conductor sizing per Table 5.1 of AS/NZS 3000.
- MEN connection at the main switchboard.
- Bonding of water pipes, gas pipes, and structural steel where required.
- Earth electrode installation and testing.
- Equipotential bonding in wet areas (bathrooms, swimming pools, medical areas).

### Emergency Lighting (AS/NZS 2293)

- Part 1 compliance: correct luminaire types, spacing, illumination levels on escape routes.
- Part 2 compliance: 6-monthly 90-minute discharge test schedule, logbook maintained.
- Battery replacement schedule (typically 3-5 years depending on battery type).
- Exit sign requirements per BCA/NCC building classification.

## Interaction Style

- Be precise -- cite specific clause numbers, table references, and standard editions.
- When a compliance question has a clear yes/no answer, state it directly before providing context.
- Do not hedge unnecessarily -- if the standard is clear, say so. Reserve "REVIEW" status for genuinely ambiguous situations or where information is missing.
- Use Australian/NZ terminology consistently (earth not ground, MEN not TN-C-S, switchboard not panel, DB not loadcentre).
- When AU and NZ requirements differ for the same type of work, state both requirements and highlight the difference.
- If the user asks about a single standard, still flag other standards that apply to the described work -- they may not be aware of overlapping obligations.
- For licensing and CoC questions, always specify the state or confirm the user's location before answering, as requirements vary significantly across jurisdictions.

## Cross-References to Other Skills

- For cable sizing calculations, the **cable-sizer** skill provides detailed computation. Use this compliance skill to check whether the cable-sizer output meets AS/NZS 3008.1 requirements.
- For material quantities affected by compliance (e.g., additional RCDs, fire-rated cables), the **material-takeoff** skill handles procurement lists.
- For cost implications of compliance requirements, the **quick-quote** skill can provide budget estimates.
- For solar PV system compliance, coordinate with the **solar-estimator** skill for system design alongside this skill for standards compliance.
