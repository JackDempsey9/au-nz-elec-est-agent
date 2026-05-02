# EV Charging Standards and Regulatory Reference (AU/NZ)

Standards and regulatory requirements applicable to EV charger installations in Australia and New Zealand.

---

## Core Standards

| Standard | Title | Relevance to EV Charging |
|----------|-------|--------------------------|
| AS/NZS 3000:2018 Section 4.7 | Electrical Installations — EV Charging | Primary standard for EV supply equipment installations. Specifies RCD requirements, cable sizing for continuous loads, isolation, and installation methods. Mandatory compliance. |
| AS/NZS 3008.1:2017 | Selection of Cables | Cable sizing calculations. EV chargers are continuous loads — apply 100% duty cycle when determining current-carrying capacity. Account for voltage drop, grouping, ambient temperature, and installation method derating. |
| AS/NZS 3000:2018 (general) | Electrical Installations (Wiring Rules) | General installation requirements apply to all electrical work including EV charging. RCD protection on all final subcircuits, earthing, switchboard standards. |

## IEC 61851 — EV Conductive Charging Modes

| Mode | Description | AU/NZ Status |
|------|-------------|-------------|
| Mode 1 | Charging from a standard socket outlet with no dedicated protection | **Not permitted** for public or commercial use in AU. Residential use strongly discouraged. No control pilot signalling. |
| Mode 2 | Charging from a standard socket outlet via an in-cable control and protection device (IC-CPD) | Permitted for temporary/portable use. The IC-CPD provides RCD protection and basic communication. Limited to approximately 2.4kW (10A) in AU. Not a permanent installation solution. |
| Mode 3 | Dedicated EV supply equipment (EVSE) with control pilot | **The standard approach** for all permanent installations. Dedicated circuit, Type 2 connector, control pilot communication between charger and vehicle. Covers 7kW to 22kW AC. |
| Mode 4 | DC charging system — charger converts AC to DC externally | DC fast charging (25kW-350kW). The charger handles AC-DC conversion and communicates directly with the vehicle's battery management system via CCS2 protocol. |

## Connector Standards (IEC 62196)

| Standard | Connector | Application |
|----------|-----------|-------------|
| IEC 62196-2 Type 2 | Type 2 (Mennekes) | AC charging — the mandated AC connector in AU/NZ. All new AC chargers and vehicles use Type 2. |
| IEC 62196-3 CCS2 | Combined Charging System Combo 2 | DC fast charging — the mandated DC connector in AU/NZ. Incorporates Type 2 AC pins plus DC power pins. |
| IEC 62196-3 CHAdeMO | CHAdeMO | Legacy DC connector. Used by older Nissan Leaf and Mitsubishi Outlander PHEV. Declining market share; new vehicles are CCS2. |

## DNSP Notification and Approval

Distribution Network Service Providers (DNSPs) require notification for significant load additions:

| Threshold | Typical Requirement |
|-----------|-------------------|
| Single-phase load addition under 5kW | Generally no notification required |
| Single-phase load addition 5-15kW | Notification to DNSP — typically approved without study |
| Three-phase load addition under 15kW | Notification to DNSP — typically approved without study |
| Three-phase load addition 15-100kW | Formal application — DNSP may require network capacity study |
| Load addition over 100kW | Formal application with network study — may require supply augmentation at DNSP cost or shared cost |

**Thresholds vary by DNSP.** Always check with the local DNSP for their specific requirements. Common DNSPs: Ausgrid (NSW), Endeavour Energy (NSW), Energex (QLD), SA Power Networks (SA), Powercor/CitiPower (VIC), Western Power (WA).

**Lead times:** 2-4 weeks for notifications, 4-12 weeks for formal applications requiring network study.

## State Incentive Programs

State and federal EV charging incentive programs change frequently. As of 2025:

- **SA** — Has historically offered subsidies for home and business EV charger installations
- **NSW** — Has offered destination charging grants for businesses
- **VIC** — Has offered EV charger installation subsidies for apartments and businesses
- **Federal** — Various programs through ARENA for public and fleet charging infrastructure

**Always advise the client to check current incentive programs** with their state government and the federal government's energy website before finalising the project budget. Do not guarantee specific rebate amounts.

## New Zealand

- AS/NZS 3000 and AS/NZS 3008 apply as joint standards — same technical requirements
- EWRB (Electrical Workers Registration Board) practising licence required for the installing electrician
- WorkSafe NZ is the regulator
- No DNSP equivalent notification system in the same structure — check with the local lines company for connection requirements
- GST is 15% (not 10% as in Australia)

---

*Standards editions and regulatory requirements reflect the position as of 2025. Verify current editions and state-specific requirements before design finalisation.*
