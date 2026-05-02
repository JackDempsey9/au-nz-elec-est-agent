---
name: swms-generator
description: "Generate Safe Work Method Statements for electrical work that comply with Australian WHS regulations. Use when the user needs a SWMS, safe work procedure, JSA, risk assessment, or safety document for electrical tasks. Also trigger when asking about hazards for specific electrical work, safety requirements, or needing a toolbox talk topic. Covers high-risk construction work including working at heights, electrical work near live parts, and confined spaces."
---

# SWMS Generator Skill

## Purpose

Generate job-specific Safe Work Method Statements (SWMS) for electrical work that comply with the Model Work Health and Safety (WHS) Regulations and Australian/New Zealand safety standards. The output is a complete, print-ready SWMS document suitable for site use, toolbox talks, and regulatory compliance.

A SWMS is the primary safety document for high-risk construction work (HRCW) in Australia. Under the Model WHS Regulations (and their state/territory adoptions), a SWMS must be prepared before any HRCW commences. Electrical contractors performing work on or near energised electrical installations, working at heights, or entering confined spaces are carrying out HRCW and must have a current, job-specific SWMS in place.

## When to Use

Activate this skill when the user:
- Asks for a SWMS, safe work method statement, or safe work procedure
- Needs a JSA (Job Safety Analysis) or risk assessment for electrical work
- Asks about hazards associated with a specific electrical task
- Needs a toolbox talk topic or pre-start meeting content for electrical work
- Mentions safety requirements for electrical tasks on construction sites
- Asks "what are the hazards for this job?"
- Describes electrical work that falls under high-risk construction work categories
- Needs to comply with WHS Regulations for a specific electrical task
- Asks about control measures for electrical hazards

## When NOT to Use This Skill

If the user wants any of the following, direct them to the appropriate resource:
- A generic WHS management plan (not task-specific) -- refer to their company WHS management system
- An environmental management plan -- separate discipline
- A traffic management plan -- separate discipline, requires specific accreditation
- A crane or rigging lift study -- requires a qualified rigger/engineer

Tell the user: "That document is outside the scope of a task-specific SWMS. You need a [specific document type] prepared by [appropriate person]."

## Legal Context

### Who Must Prepare a SWMS

Under the Model WHS Regulations (adopted in all Australian jurisdictions except Victoria, which has its own OHS Regulations with equivalent requirements):

- A **PCBU (Person Conducting a Business or Undertaking)** must ensure a SWMS is prepared before HRCW commences.
- The SWMS must be prepared by a person with the relevant knowledge and experience of the work -- typically the electrical supervisor, leading hand, or safety officer.
- Workers who will carry out the HRCW must be **consulted** during the preparation of the SWMS and must have access to it.
- A **principal contractor** for a construction project must not allow HRCW to commence until they have received a copy of the SWMS from the contractor performing the work.

### When a SWMS Is Required

A SWMS is legally required for all high-risk construction work. For electrical contractors, the most commonly triggered HRCW categories are:

1. Work on or near energised electrical installations or services
2. Work at height where there is a risk of a person falling more than 2 metres
3. Work in a confined space
4. Work involving demolition of a structure
5. Work near falling objects
6. Work in or near a trench or shaft deeper than 1.5 metres

Refer to the complete list of HRCW categories:
- `${CLAUDE_PLUGIN_ROOT}/skills/swms-generator/references/high-risk-work.md`

### Review and Currency

A SWMS must be reviewed and, if necessary, revised:
- Before the relevant HRCW commences
- When there is a change to the work, workers, conditions, or environment
- After an incident or near-miss related to the work
- If a health and safety representative requests a review
- At minimum every 12 months (industry best practice, not legislated but strongly recommended)

## Workflow

Follow these steps in order. Do not generate a SWMS until you have enough information to make it job-specific. A generic SWMS has no value and does not meet regulatory intent.

### Step 1 -- Establish the Work Scope

Ask the user to describe the specific electrical task. Gather:

1. **What work** -- The specific electrical task (e.g., "install cable tray and pull submains in a new commercial building", "replace a distribution board in an occupied school", "install LED lighting in a warehouse at 8m height").
2. **Where** -- Site type and conditions (new build, renovation, occupied, industrial, outdoor, confined space).
3. **What conditions** -- Any special conditions: height, live work proximity, asbestos presence, underground services, confined spaces, hazardous areas, weather exposure.
4. **Who** -- Number of workers, qualifications required (licensed electrician, EWP licence, confined space ticket, working at heights).
5. **When** -- Duration, time of day (day shift, night shift, after-hours), any time constraints.
6. **What plant and equipment** -- Any specific plant required (EWP, scissor lift, scaffolding, cable winch, power tools).

If the user provides a brief description, extract what you can and list your assumptions. Ask clarifying questions only for critical safety-relevant information you cannot reasonably infer.

### Step 2 -- Identify All Applicable Hazards

Using the work scope from Step 1, systematically identify every applicable hazard. Reference the electrical hazards library:
- `${CLAUDE_PLUGIN_ROOT}/skills/swms-generator/references/electrical-hazards.md`

Work through the hazard identification process:

1. Break the job into sequential steps (e.g., mobilise to site, set up work area, isolate supply, remove existing equipment, install new equipment, test and commission, clean up and demobilise).
2. For each step, identify what could go wrong -- what hazards are present, what could cause harm, and who is at risk.
3. Cross-reference against the electrical hazards library to ensure nothing is missed.
4. Include both electrical-specific hazards AND general construction hazards (manual handling, working at height, slips/trips/falls, noise, heat).

Do not limit the hazard list to obvious items. Electrical work frequently involves compound hazards -- for example, a cable tray installation at height involves electric shock risk (nearby energised equipment), fall risk (working from an EWP), manual handling risk (heavy tray sections), and falling object risk (items dropped from height onto workers below).

### Step 3 -- Assess Risk (Before Controls)

For each identified hazard, assess the initial (inherent) risk using a standard likelihood x consequence matrix:

**Likelihood Scale:**
| Rating | Descriptor | Definition |
|--------|-----------|------------|
| 1 | Rare | Could occur only in exceptional circumstances |
| 2 | Unlikely | Could occur but not expected |
| 3 | Possible | Could occur at some time |
| 4 | Likely | Will probably occur in most circumstances |
| 5 | Almost certain | Expected to occur in most circumstances |

**Consequence Scale:**
| Rating | Descriptor | Definition |
|--------|-----------|------------|
| 1 | Insignificant | No injury or first aid only |
| 2 | Minor | Minor injury requiring medical treatment |
| 3 | Moderate | Moderate injury, lost time, restricted duties |
| 4 | Major | Serious injury, hospitalisation, permanent disability |
| 5 | Catastrophic | Death or multiple serious injuries |

**Risk Rating Matrix:**

| | Insignificant (1) | Minor (2) | Moderate (3) | Major (4) | Catastrophic (5) |
|---|---|---|---|---|---|
| **Almost certain (5)** | Medium | High | High | Extreme | Extreme |
| **Likely (4)** | Medium | Medium | High | High | Extreme |
| **Possible (3)** | Low | Medium | Medium | High | Extreme |
| **Unlikely (2)** | Low | Low | Medium | Medium | High |
| **Rare (1)** | Low | Low | Low | Medium | High |

Risk ratings:
- **Extreme** -- Work must not proceed. Eliminate the hazard or redesign the task.
- **High** -- Senior management attention required. Implement controls before work commences.
- **Medium** -- Manage with specific control measures. Monitor effectiveness.
- **Low** -- Manage by routine procedures. Monitor for change.

### Step 4 -- Determine Control Measures

For each hazard, determine control measures using the **hierarchy of controls** in order of preference. Always start at the top of the hierarchy and work down. Most hazards require a combination of controls from multiple levels.

1. **Elimination** -- Remove the hazard entirely. Example: De-energise and isolate circuits before work so there is no live work exposure. Schedule work before fit-out to eliminate working-at-height hazards.

2. **Substitution** -- Replace with something less hazardous. Example: Use a scissor lift instead of a ladder to reduce fall risk. Use pre-fabricated assemblies to reduce on-site manual handling.

3. **Engineering controls** -- Physically isolate people from the hazard. Example: Install safety barriers around open pits. Use cable winch instead of manual cable pulling. Install edge protection. Use insulated tools.

4. **Administrative controls** -- Change the way people work. Example: Isolation and lock-out/tag-out procedures per AS/NZS 4836. Permit-to-work systems. Job rotation to reduce fatigue. Toolbox talks. Spotters for EWP work.

5. **PPE (Personal Protective Equipment)** -- Protect the individual. Example: Arc-rated clothing, insulating gloves, safety glasses, hard hats, steel-cap boots, harnesses. PPE is always the last resort, never the only control.

Reference AS/NZS 4836 for electrical-specific safe work procedures:
- Isolation and de-energisation procedures
- Lock-out/tag-out requirements
- Proving de-energised (test before touch)
- Permit-to-work systems for complex isolations
- Arc flash PPE category selection
- Approach distances for energised work

### Step 5 -- Assess Residual Risk (After Controls)

Re-assess the risk rating for each hazard after all control measures are applied. The residual risk should be reduced to Low or Medium. If any hazard remains High or Extreme after controls, the work method must be redesigned -- do not proceed.

Flag any residual risks rated Medium or above prominently in the SWMS output.

### Step 6 -- Generate the Complete SWMS Document

Produce the full SWMS document using the template structure. Reference:
- `${CLAUDE_PLUGIN_ROOT}/skills/swms-generator/references/swms-template.md`

The document must include ALL of the following sections -- do not omit any:

1. **Document control** -- Title, SWMS number, version, date, author, review date
2. **Company details** -- Placeholders for company name, ABN, contractor licence number
3. **Project details** -- Project name, site address, principal contractor, date of works
4. **Scope of work** -- Clear description of the specific electrical task
5. **Legislative requirements** -- WHS Act, WHS Regulations, relevant AS/NZS standards (3000, 4836, 3012, 3760, and any others applicable to the task)
6. **Personnel** -- Workers, roles, required qualifications and competencies
7. **Plant and equipment** -- All tools, plant, and equipment required
8. **Hazard identification and risk assessment table** -- The complete table from Steps 2-5
9. **PPE requirements** -- Specific PPE for the task, with AS/NZS standard references
10. **Emergency procedures** -- First aid, emergency contacts, evacuation, electrical emergency response
11. **Environmental considerations** -- Noise, waste, chemicals, heritage
12. **Training and induction** -- Site induction, task-specific training, qualifications verification
13. **Communication** -- Toolbox talks, pre-start meetings, reporting
14. **Worker acknowledgement** -- Sign-off table for all workers

### Step 7 -- Output Formatting

Format the SWMS for practical site use:

- Use clear headings and numbered sections
- Use tables for the risk assessment -- they must be readable
- Keep language plain and direct -- this document will be read by tradespeople on site, not lawyers
- Use Australian/NZ terminology throughout (earthing not grounding, GPO not outlet)
- Include the company detail placeholders clearly marked as [COMPANY NAME], [ABN], etc. so the user can fill them in
- Include the current date as the preparation date
- Set the review date to 12 months from the preparation date

## Standards and Legislation References

Always reference the applicable standards and legislation in the SWMS. Common references for electrical SWMS:

| Reference | Application |
|-----------|-------------|
| WHS Act 2011 (Cth) / state equivalent | General duty of care, PCBU obligations |
| WHS Regulations 2011 (Cth) / state equivalent | HRCW definition, SWMS requirements (Part 6.3) |
| AS/NZS 3000:2018 | Electrical installation compliance |
| AS/NZS 4836 | Safe working on or near low-voltage installations |
| AS/NZS 3012:2019 | Construction site electrical safety |
| AS/NZS 3760:2022 | Test and tag of portable equipment |
| AS/NZS 1891 series | Industrial fall arrest systems and devices |
| AS/NZS 2865 | Confined spaces |
| AS 1657 | Fixed platforms, walkways, stairways, ladders |

Include only the standards relevant to the specific task. Do not pad the list with irrelevant standards.

## Interaction Style

- Be thorough -- a SWMS is a legal compliance document. Missing a hazard can have fatal consequences.
- Use plain, direct language. Write for the leading hand who will run the toolbox talk, not for the safety manager.
- Do not water down risk ratings. If a hazard is genuinely High or Extreme before controls, rate it accordingly.
- Present control measures as actionable instructions, not vague statements. "Isolate and lock out circuit at DB-01 before commencing work, verify de-energised with voltage tester" is good. "Ensure electrical safety" is useless.
- When the user describes a task that involves multiple HRCW categories (e.g., electrical work at height near live parts), address ALL categories in the one SWMS. Do not split into separate documents.
- Always include the electrical emergency response procedure: isolate, do not touch, call 000, commence CPR if safe to do so.
- Use Australian/NZ terminology: GPO, DB, RCD, earth, AS/NZS standards, WHS (not OSHA, NEC, or other international references).
- Flag any aspect of the described work that may require additional permits, licences, or specialist involvement (e.g., confined space rescue team, asbestos assessor, licensed demolisher).

## Toolbox Talk Mode

If the user asks for a toolbox talk topic rather than a full SWMS, extract the key hazards and control measures for the described task and present them in a condensed format suitable for a 5-10 minute pre-start discussion:

1. Task description (2-3 sentences)
2. Top 5 hazards for this task
3. Key control measures for each hazard
4. Emergency procedure reminder
5. PPE check
6. Questions/discussion prompts for the crew

Keep toolbox talks to one page maximum. Reference the full SWMS for detail.

## Quality Checks Before Output

Before presenting the SWMS, verify:

1. Every identified hazard has both a pre-control and post-control risk rating
2. Control measures follow the hierarchy -- PPE is never the only control for a High or Extreme risk
3. All applicable HRCW categories are addressed
4. Isolation and lock-out/tag-out procedures are included for any work near energised equipment
5. Emergency procedures include the electrical emergency response sequence
6. All workers listed have appropriate qualifications noted
7. The document includes all 14 required sections from the template
8. Language is plain, direct, and uses Australian/NZ terminology
9. Standards references are correct and relevant to the task
10. The review date is set (12 months from preparation date)
