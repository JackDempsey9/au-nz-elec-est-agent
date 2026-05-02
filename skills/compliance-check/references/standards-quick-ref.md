# AS/NZS Electrical Standards -- Quick Reference for Compliance Checks

Working reference for the compliance-check skill. Covers key clauses, common violations, and what to check for each standard.

---

## 1. AS/NZS 3000:2018 -- Electrical Installations (Wiring Rules)

**Edition:** 2018 (reissued with Ruling 1, May 2024)
**Scope:** Foundational standard for design, construction, and verification of all electrical installations.

| Key Area | Clause/Section | What to Check |
|----------|---------------|---------------|
| RCD protection | 2.6 | RCDs mandatory on all final subcircuits (domestic); all socket outlets up to 20 A (commercial). 30 mA maximum rating. |
| Overcurrent protection | 2.5 | Device rating matches cable CCC. Discrimination with upstream devices. |
| Earthing and bonding | Section 5 | MEN connection, main earth conductor sizing (Table 5.1), bonding of extraneous conductive parts. |
| Cable installation | Section 3 | Max conductor temperature, bending radius, mechanical protection, circuit segregation. |
| Wiring systems | Section 3.9 | Permitted wiring systems for each installation type and environment. |
| Switchboard requirements | Section 2.2 | Cross-ref to AS/NZS 61439. All new boards must comply. |
| Verification | Section 8 | Testing mandatory before energisation. Cross-ref AS/NZS 3017. |
| Wet areas | 6.2 | Additional protection for bathrooms, laundries, swimming pools -- equipotential bonding, IP ratings. |
| Arc fault detection | Various | Increasingly referenced in amendments; not yet mandatory but recommended for high-risk circuits. |

**Common violations:** Missing RCD protection on final subcircuits (especially in commercial retrofits pre-dating 2018 edition); inadequate earthing conductor sizing; no verification testing documentation.

---

## 2. AS/NZS 3008.1:2017 -- Selection of Cables

**Edition:** 2017 | **Part 1.1:** Australian conditions | **Part 1.2:** NZ conditions
**Scope:** Current-carrying capacity, voltage drop, and short-circuit ratings for AC installations up to 0.6/1 kV.

| Key Area | What to Check |
|----------|---------------|
| Current-carrying capacity | Tables for each cable type and installation method. Apply derating for ambient temp, grouping, insulation. |
| Voltage drop | 5% maximum total from supply to load. Typical design: 3% submains + 2% final subcircuits. |
| Derating -- ambient temperature | AU base ambient 40 degrees C (Part 1.1); NZ base ambient 30 degrees C (Part 1.2). |
| Derating -- grouping | Multiple cables in same conduit, trunking, or tray reduce CCC. Tables provide factors. |
| Derating -- thermal insulation | Cable in contact with or surrounded by thermal insulation requires significant derating. |
| Short-circuit withstand | Cable must withstand prospective fault current for disconnection time. |

**Common violations:** Using AU ambient temperature tables for NZ installations (or vice versa); ignoring grouping derating for cables in shared containment; exceeding 5% voltage drop on long runs.

---

## 3. AS/NZS 3012:2019 -- Construction and Demolition Sites

**Scope:** Safe practices for electricity on construction/demolition sites.

| Key Area | What to Check |
|----------|---------------|
| RCD protection | All socket outlets must be 30 mA RCD-protected. |
| Portable RCDs (Type III) | Must be tested daily before use on site. |
| Fixed RCDs | Tested at intervals not exceeding 3 months. |
| Temporary switchboards | Must comply with AS/NZS 3012 and AS/NZS 61439. |
| Construction wiring | Installed and maintained by licensed electrician. Protected from mechanical damage. |
| Earth leakage | Protection mandatory on all construction site circuits. |
| Site supply | Temporary supply arrangements must be documented and tested before use. |

**Common violations:** No daily testing records for portable RCDs; temporary boards not meeting AS/NZS 61439; unprotected construction wiring runs.

---

## 4. AS/NZS 61439 Series -- Low-Voltage Switchgear and Controlgear Assemblies

**Edition:** Series (61439.1 through 61439.7) | **Replaced:** AS/NZS 3439 on 24 May 2021
**Scope:** All switchboard assemblies from distribution boards through main switchboards.

| Part | Scope | What to Check |
|------|-------|---------------|
| 61439.1 | General rules | Design verification or type testing, temperature rise, short-circuit withstand, IP rating. |
| 61439.2 | Power switchgear and controlgear (MSBs >250 A) | Full type testing or rigorous design verification against tested reference design. |
| 61439.3 | Distribution boards (up to 250 A) | Can use simplified verification for some requirements. Still must comply with 61439.1 general rules. |
| 61439.4 | Construction site assemblies | Temporary site boards -- cross-ref AS/NZS 3012. |
| 61439.5 | Public distribution networks | Pillar boxes and street furniture. |
| 61439.6 | Busbar trunking | Rising mains and busbar distribution systems. |
| 61439.7 | Specific applications (marinas, camping) | Specialised installations. |

**Common violations:** New boards built to superseded AS/NZS 3439; no type-test or design-verification documentation; inadequate short-circuit rating for the installation location; missing temperature rise verification.

---

## 5. AS/NZS 3017:2022 -- Verification by Inspection and Testing

**Scope:** Test and inspection methods to verify low-voltage MEN installations comply with safety requirements.

| Test | Requirement |
|------|-------------|
| Insulation resistance | Minimum 1 megaohm at 500 V DC between active conductors and earth. |
| Earth continuity | Continuity of all protective earth conductors verified. |
| RCD testing | Trip time and trip current within manufacturer specification and AS/NZS 3000 requirements. |
| Polarity | Correct active, neutral, and earth connections at every point. |
| Circuit identification | Every circuit correctly labelled at the switchboard. |
| Visual inspection | Wiring methods, cable support, clearances, IP ratings, labelling. |

**Common violations:** No test results documented; RCD testing not completed; circuit labelling missing or inaccurate; insulation resistance testing skipped on existing circuits during alteration work.

---

## 6. AS/NZS 3019:2007 -- Periodic Verification

**Scope:** Testing and inspection of existing installations at regular intervals.

| Key Area | What to Check |
|----------|---------------|
| Inspection intervals | Based on installation type and environment. More frequent for harsh conditions. |
| Test scope | Same tests as AS/NZS 3017 but applied to existing installations. |
| Reporting | Deficiencies documented and prioritised. Safety-critical defects require immediate action. |
| DLP obligations | Relevant for defects liability period on completed projects. |

**Common violations:** No periodic inspection schedule in place; defects identified but not actioned or tracked.

---

## 7. AS/NZS 4836 -- Safe Working on or Near Low-Voltage Installations

**Scope:** Minimum procedures and safety requirements for arc blast, arc flash, electric shock, and electrocution hazards.

| Key Area | What to Check |
|----------|---------------|
| Risk assessment | Performed before any work on or near energised parts. |
| Isolation procedures | Documented isolation, lock-out/tag-out, proving de-energised. |
| PPE selection | Arc flash assessment determines PPE level (cal/cm2 rating). |
| Live work justification | Live work only when isolation is not reasonably practicable; documented justification required. |
| Permits | Electrical work permits for prescribed activities. |

**Common violations:** No arc flash risk assessment; live work performed without documented justification; inadequate PPE for the calculated incident energy.

---

## 8. AS/NZS 3760:2022 -- In-Service Safety Inspection and Testing (Test and Tag)

**Scope:** Inspection, testing, and tagging of portable electrical equipment.

| Key Area | What to Check |
|----------|---------------|
| Testing intervals | Construction sites: 3 months. Offices: 12 months. Hostile environments: 6 months. |
| Tags | Durable, non-reusable, non-metallic. Must show test date, next test due, tester ID. |
| Records | Retained for minimum 7 years. |
| Competent person | Testing performed by a person meeting the competency requirements of the standard. |
| Daily checks | Visual inspection before each use (user responsibility). |

**Common violations:** Overdue testing on site equipment; missing or illegible tags; no records retained; testing performed by unqualified persons.

---

## 9. AS/NZS 3820:2020 -- Essential Safety Requirements for Electrical Equipment

**Scope:** Safety criteria for electrical equipment before being placed on the market. Up to 1000 V AC / 1500 V DC.

| Key Area | What to Check |
|----------|---------------|
| Product compliance | Equipment must meet this standard before installation. |
| RCM mark | Regulatory Compliance Mark required for equipment sold in AU/NZ. |
| NZ declared articles | Since August 2022, NZ has additional requirements for declared high-risk articles. |
| Documentation | Compliance documentation from manufacturer or supplier. |

**Common violations:** Importing non-RCM-marked equipment; using equipment not evaluated for AU/NZ supply voltage.

---

## 10. AS/NZS 2293 -- Emergency Escape Lighting and Exit Signs

**Scope:** Three-part standard covering design, maintenance, and product performance.

| Part | Key Requirements |
|------|-----------------|
| Part 1 -- Design and installation | Luminaire selection, spacing, minimum illumination levels on escape routes, exit sign placement. |
| Part 2 -- Maintenance | 6-monthly 90-minute discharge test mandatory. Logbook must be maintained. Monthly visual checks. |
| Part 3 -- Product performance | Luminaire performance testing and certification. |

**Common violations:** No 6-monthly discharge testing; missing logbook; incorrect luminaire spacing; maintained vs non-maintained type mismatch for building class.

---

## 11. AS/NZS 4777.2:2020 -- Grid Connection of Energy Systems via Inverters

**Scope:** Solar PV and battery storage grid connections. Inverter requirements.

| Key Area | What to Check |
|----------|---------------|
| Inverter compliance | Must be listed on the CEC approved inverter list. |
| Anti-islanding | Automatic disconnection if grid supply is lost. |
| Power quality | Voltage and frequency limits, harmonic distortion limits. |
| Export limiting | DNSP requirements for export limits. |
| DNSP approval | Application and approval required before grid connection. |

**Common violations:** Non-CEC-listed inverter installed; no DNSP approval obtained; export limits not configured per network requirements.

---

## 12. AS/NZS 5033 -- Installation and Safety of Photovoltaic Arrays

**Scope:** DC-side requirements for solar PV installations.

| Key Area | What to Check |
|----------|---------------|
| DC isolator | Required at rooftop (array) and at inverter location. |
| DC cabling | UV-resistant, correctly rated for open-circuit voltage and short-circuit current. |
| Array earthing | Frame earthing of all modules and mounting structures. |
| Rapid shutdown | Provisions for de-energising DC conductors in emergency. |
| Labelling | Warning labels at MSB, meter box, inverter, and DC isolator locations. |
| Fire safety | Array setback from roof edges and ridge per fire authority requirements. |

**Common violations:** Missing or faulty DC isolators; non-UV-rated DC cable; inadequate labelling; no rapid shutdown provisions.

---

## 13. AS/NZS 3010 -- Electrical Installations -- Generating Sets

**Scope:** Installation of generators including standby and backup power systems.

| Key Area | What to Check |
|----------|---------------|
| Changeover switching | Automatic or manual changeover must prevent backfeed to mains. |
| Earthing | Generator earthing arrangements compatible with MEN system. |
| Protection | Overcurrent and earth fault protection for generator circuits. |
| Fuel storage | Compliance with dangerous goods storage requirements for diesel/gas. |
| DNSP notification | Required if generator can operate in parallel with mains supply. |

**Common violations:** Inadequate changeover switching allowing potential backfeed; generator earthing not coordinated with installation MEN system.

---

## 14. AS/NZS 60079 Series -- Explosive Atmospheres

**Scope:** Equipment and installations in hazardous areas with flammable gases, vapours, or dusts.

| Key Area | What to Check |
|----------|---------------|
| Area classification | Zone 0, 1, 2 (gases) or Zone 20, 21, 22 (dusts) documented by competent person. |
| Equipment selection | Ex-rated equipment appropriate for the zone and gas/dust group. |
| Installation methods | Specialised cable glands, conduit seals, intrinsically safe circuits segregated. |
| Inspection | High-risk PEW in NZ; prescribed work in most AU states. Independent inspection mandatory. |

**Common violations:** No documented hazardous area classification; non-Ex-rated equipment in classified zones; inadequate segregation of IS circuits.

---

## 15. AS/NZS 3001 -- Transportable Structures and Vehicles

**Scope:** Temporary and relocatable structures -- construction site offices, event installations.

| Key Area | What to Check |
|----------|---------------|
| Supply connection | Appropriate inlet/outlet arrangement, flexible cable protection. |
| Earthing | Structure earthing connected to supply earth. |
| RCD protection | All circuits within the structure RCD-protected. |
| Isolation | Means of isolation at the supply connection point. |

**Common violations:** Damaged supply cables; missing earth connection to structure; no RCD protection within transportable buildings.

---

## 16. AS/NZS 3013 -- Electrical Installations in Buildings (Fire Safety)

**Scope:** Electrical installations with fire safety requirements in buildings.

| Key Area | What to Check |
|----------|---------------|
| Fire-rated cables | Correct fire-performance-level cable for the required fire resistance period. |
| Cable support | Fire-rated cable support systems that maintain circuit integrity during fire. |
| Penetration sealing | All cable penetrations through fire-rated walls/floors sealed to maintain fire rating. |
| Circuit segregation | Fire-rated circuits physically separated from non-fire-rated circuits. |
| Compliance with BCA/NCC | Fire safety provisions linked to building classification. |

**Common violations:** Non-fire-rated cable support used on fire circuits; unsealed penetrations through fire-rated elements; fire-rated and non-fire-rated cables sharing containment.

---

*Compiled from au-nz-elec-est-agent compliance research. All clause references are to current editions as at May 2024.*
