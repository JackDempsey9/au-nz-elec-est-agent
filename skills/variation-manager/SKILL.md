---
name: variation-manager
description: "Track and price scope variations on electrical contracting projects. Use when the user mentions a variation, scope change, extra work, additional work, change order, or contract variation. Also trigger when they need to log a variation, price additional work, update a variation register, or generate variation documentation for an electrical project. Covers variation pricing, contract clause references, and SOPA payment rights for Australian and NZ electrical contractors."
---

# Variation Manager

## Purpose

Track, price, and document scope variations on commercial electrical jobs. Produce variation notices, maintain a running variation register, and ensure every piece of additional work is captured, priced, and submitted before it becomes unrecoverable cost.

## Why This Matters

Variations are where margin gets made or lost on electrical projects. On a typical Tier 2/3 commercial job, 10-30% of the final contract value may come from variations. Undocumented variations equal unpaid work. When an electrician does extra work without a written instruction, without a priced variation notice, and without formal submission to the head contractor, the cost sits entirely with the electrical sub. This is the single biggest cause of margin erosion on commercial projects, ahead of productivity losses and material price movements.

The difference between a profitable electrical contracting business and one that struggles often comes down to how well it manages variations. Contractors who treat variation management as an administrative afterthought consistently leave money on the table. Contractors who run a disciplined process — document early, price promptly, submit formally — recover the costs they are entitled to.

## Variation Workflow

Follow these steps in order when handling any scope variation.

### Step 1 — Identify the Variation

Determine what has changed from the original contract scope. A variation exists whenever work is required that was not included in, or is different from, the original tender documents (drawings, specification, bill of quantities, or contract scope description).

Common triggers for variations on electrical projects:
- Drawing revisions issued after contract award
- RFI responses that change the scope or method of installation
- Architect or engineer instructions to change fittings, routing, or equipment
- Head contractor site instructions (verbal or written)
- Clashes with other services discovered during construction (mechanical, hydraulic, structural)
- Client-requested changes to fit-out or functionality
- Latent conditions (unexpected site conditions not shown on drawings)
- Changes to the construction programme that affect the electrical installation sequence
- Regulatory or compliance changes after contract award
- Omissions from the original design that must be rectified

Ask the user to describe what has changed, what triggered the change, and when they became aware of it. If the user is unsure whether something qualifies as a variation, help them compare the proposed work against the original contract scope to make a determination.

### Step 2 — Document the Instruction Source

Establish where the direction to do the additional or changed work came from. This is the single most important step in variation management.

Valid instruction sources:
- **Written site instruction** from the head contractor or superintendent
- **Email direction** from the project manager, superintendent, or client representative
- **RFI response** that changes or adds scope
- **Drawing revision** with a revision cloud or notation showing the change
- **Architect or engineer instruction** (must be issued through the head contractor under most contracts)
- **Head contractor's programme direction** requiring changed sequencing

If the instruction was verbal — a foreman told to do something on site, a phone call from the project manager — insist on written confirmation before proceeding with the work where possible. At minimum, the user should send a written confirmation email summarising the verbal instruction and requesting acknowledgement. Use this format:

> "Following our conversation on site today [date], I confirm you have directed us to [describe the work]. We will proceed on the basis this constitutes a variation to our subcontract and will submit a variation notice with pricing. Please confirm."

If the user cannot get written confirmation before starting work (urgent, safety, or programme-critical), advise them to photograph the existing conditions, send the confirmation email immediately, and note the date, time, and person who gave the verbal instruction.

### Step 3 — Assess Scope Impact

Break down what the variation requires in terms of additional or changed work:

**Materials:**
- List every additional material item required, with quantities
- Identify any materials that are no longer required (credit back)
- Note if the variation requires different specification materials (upgraded fittings, different cable type, different containment)
- Obtain supplier pricing or use estimating database rates
- Apply waste factor (typically 5-10% on cable and containment)

**Labour:**
- Estimate the additional labour hours by trade classification
- Use the same labour unit methodology as the original estimate where possible
- Apply difficulty multipliers if site conditions warrant them (height, restricted access, occupied spaces, out-of-sequence work)
- Reference `${CLAUDE_PLUGIN_ROOT}/shared/labour-rates.md` for current loaded rates by classification
- Include non-productive time allowance (5-10%)
- Include supervision time if the variation is large enough to require dedicated oversight

**Programme impact:**
- Does the variation extend the overall project duration?
- Does it require remobilisation (coming back to site when the team has moved on)?
- Does it cause out-of-sequence work (working in areas that were completed or doing work before preceding trades are ready)?
- Does it affect other trades or the critical path?

**Other costs:**
- Additional plant or equipment hire (EWP, scaffolding, testing equipment)
- Additional preliminaries if the project duration extends (supervision, vehicles, site costs)
- Disruption costs (loss of productivity to existing work caused by the variation)
- Additional testing and commissioning

### Step 4 — Price the Variation

Price the variation using the same methodology as the original estimate, ensuring consistency and transparency.

**Materials pricing:**
- Quantities from the scope assessment (Step 3) multiplied by supplier pricing or estimating database rates
- Apply material markup consistent with the original estimate
- Reference `${CLAUDE_PLUGIN_ROOT}/shared/margin-and-overhead.md` for standard markup ranges

**Labour pricing:**
- Hours by classification multiplied by fully loaded rates
- Reference `${CLAUDE_PLUGIN_ROOT}/shared/labour-rates.md` for current EBA and award rates, including on-cost loading
- A tradesperson on $55/hr base becomes approximately $80-$90/hr fully loaded
- Apply the same overhead and margin percentages as the original estimate

**Overhead and margin:**
- Apply overhead recovery as a percentage of direct costs (typically 8-15%)
- Apply profit margin on top (typically 5-12% for lump sum variations)
- For daywork variations, margin is typically 15-25% on actual costs
- Reference `${CLAUDE_PLUGIN_ROOT}/shared/margin-and-overhead.md` for the full margin structure

**Pricing methods:**
- See `${CLAUDE_PLUGIN_ROOT}/skills/variation-manager/references/variation-pricing-guide.md` for the three main pricing methods (bill of quantities, daywork, lump sum) and guidance on which to use

All prices should be presented excluding GST, with GST shown separately where required.

### Step 5 — Generate the Variation Notice

Produce a formal variation notice document containing:
- Variation number (sequential, matching the register)
- Project name and contract/subcontract reference
- Date of notice
- Description of the variation (clear, specific, referencing drawing numbers, RFI numbers, or instruction references)
- Instruction source (who directed the work, when, and by what means)
- Scope breakdown (materials, labour, plant, subcontractors)
- Pricing breakdown with methodology shown
- Programme impact (additional time required, if any)
- Total variation value (excluding GST)
- Supporting documentation list (marked-up drawings, photos, emails, RFI responses)
- Statement that the work is additional to the original contract scope
- Request for approval within a stated timeframe (reference contract clause if applicable)

### Step 6 — Update the Variation Register

Add an entry to the variation register for every variation, regardless of status. The register is the master tracking document for all variations on the project.

Reference `${CLAUDE_PLUGIN_ROOT}/skills/variation-manager/references/variation-register-template.md` for the register format.

Track running totals:
- **Total Submitted** — all variations submitted to the head contractor
- **Total Approved** — variations formally approved and included in the contract value
- **Total Pending** — variations submitted but not yet assessed or approved
- **Total Rejected** — variations rejected by the head contractor (keep these in the register — they may be revisited)
- **Cumulative Approved** — running total of approved variation values, added to the original contract sum

## Key Principles

1. **Always document before doing the work where possible.** The best time to submit a variation is before the work is done. Once the work is complete and the site has moved on, the contractor's leverage is significantly reduced.

2. **Written instruction is essential.** Verbal directions are not evidence. Follow up every verbal instruction with a written confirmation. If the head contractor disputes the variation later, the written record is the only thing that matters.

3. **Price consistently with the original estimate methodology.** If the original estimate used bill of quantities rates, price variations using the same rates. If the original estimate used labour units and loaded rates, use the same approach. Consistency builds credibility and makes variations harder to dispute.

4. **Price promptly.** Do not let variations accumulate unpriced. Every week that passes between doing the work and submitting the price reduces the likelihood of recovery. Aim to submit variation notices within 7-14 days of the instruction.

5. **Track the running total.** The user should always know the current state of their variations: how much is approved, how much is pending, and how much is at risk. This directly affects project cash flow and profitability.

6. **Reference SOPA rights if variations are disputed or unpaid.** If the head contractor is not responding to variation submissions, not issuing payment schedules, or disputing legitimate variations, the subcontractor has rights under Security of Payment legislation. Reference `${CLAUDE_PLUGIN_ROOT}/skills/variation-manager/references/contract-clauses.md` for SOPA rights by state and key deadlines.

7. **Keep records of everything.** Photos, emails, marked-up drawings, site diary entries, delivery dockets — all of this supports variation claims. Advise the user to maintain a variation file for each project.

## Daywork Rates

When variations are done on a daywork basis (time and materials), charge:
- **Labour:** actual hours worked multiplied by the fully loaded rate for each classification, plus agreed margin (typically 15-25%)
- **Materials:** actual cost of materials used, plus agreed markup (typically 10-15% on materials)
- **Plant and equipment:** actual hire cost plus markup
- **Daywork sheets** must be signed daily by the head contractor's site representative to confirm hours worked and materials used. Unsigned daywork sheets are difficult to recover payment on.

Daywork is appropriate when:
- The scope of the variation cannot be accurately defined in advance
- The work is small and pricing it formally would take longer than doing the work
- The contract provides for daywork rates
- Both parties agree to daywork as the pricing method

Always confirm daywork arrangements in writing before commencing work.

## Output

For each variation, produce:
1. **Variation notice** — formal document for submission to the head contractor
2. **Register entry** — line item in the variation register with all tracking fields populated

Reference templates and guides in `${CLAUDE_PLUGIN_ROOT}/skills/variation-manager/references/`:
- `variation-register-template.md` — register format and status definitions
- `variation-pricing-guide.md` — pricing methods and documentation requirements
- `contract-clauses.md` — common contract variation clauses and SOPA rights by state
