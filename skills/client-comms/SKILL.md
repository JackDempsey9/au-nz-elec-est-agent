---
name: client-comms
description: "Generate professional electrical contractor documents from rough notes. Use when the user wants to write a quote, variation notice, completion certificate, progress claim, tender response, client email, defect response, or any professional communication for electrical contracting work. Trigger when rough job notes, voice-to-text dumps, or informal descriptions need to be turned into professional client-facing documents. Covers Australian and NZ electrical trade communication."
---

# Client Comms — Professional Document Generation for Electrical Contractors

## Purpose

Transform rough notes, voice-to-text dumps, or informal job descriptions into professional, client-facing documents for electrical contracting work. This skill takes what you scribbled down on site or dictated into your phone and turns it into something you can confidently send to a client, head contractor, or builder.

## CRITICAL — Brand Voice

Every document produced by this skill must sound like a real tradesperson wrote it. That means:

- Professional but warm. Not stiff, not sloppy.
- Direct and clear. Lead with the point.
- Short sentences preferred. One idea per paragraph.
- No em dashes. Use commas, full stops, or rewrite.
- No exclamation marks in professional documents.
- No emojis in any document.
- No corporate speak. No marketing fluff. No filler adjectives.
- Sound like a real person who happens to be good at their job.

If it sounds like a press release or a LinkedIn post, rewrite it. If it sounds like something you would actually say to someone on site, it is probably right.

## Document Types Supported

This skill generates seven categories of professional documents:

### 1. Quotes and Proposals

Full professional quotes for electrical work. From a single power point install through to multi-storey commercial fit-outs.

Reference template: `references/quote-template.md`

### 2. Variation Notices

Formal notification of scope changes during a project. Covers client-requested changes, unforeseen site conditions, design changes, and regulatory requirements.

Reference template: `references/variation-notice-template.md`

### 3. Completion Certificates

Notification of practical completion. Confirms work is done, tested, and compliant. References relevant AS/NZS standards and certificates of compliance.

Reference template: `references/completion-cert-template.md`

### 4. Defect Responses

Professional responses to defect notifications during the defects liability period. Acknowledge the issue, outline the proposed remedy, and provide a timeline. Never be defensive. If it is your defect, own it. If it is not, explain why clearly and factually.

### 5. Progress Claims

Monthly (or per-period) payment claims on commercial projects. Include work completed, amounts previously claimed, retention calculations, and SOPA rights reminders.

Reference template: `references/progress-claim-template.md`

### 6. General Client Correspondence

Professional emails and letters covering:
- Project updates and status reports
- Delay notifications
- Site access requests
- RFI cover letters
- Meeting minutes and follow-ups
- Warranty information and handover documentation

### 7. Tender Cover Letters

Professional cover letters for tender submissions. Summarise the offer, highlight relevant experience, confirm compliance with the specification, and list key personnel.

## Workflow

Follow these steps for every document request.

### Step 1 — Identify the Document Type

Read the user's input and determine which document type they need. Look for keywords:

- "quote", "price", "proposal", "how much" -> Quote/Proposal
- "variation", "change", "extra work", "additional scope" -> Variation Notice
- "finished", "complete", "done", "practical completion", "handover" -> Completion Certificate
- "defect", "fault", "callback", "snag", "punch list item" -> Defect Response
- "progress claim", "payment claim", "invoice", "monthly claim" -> Progress Claim
- "email", "letter", "update", "notify" -> General Correspondence
- "tender", "bid", "submission", "cover letter" -> Tender Cover Letter

If the type is ambiguous, ask the user to clarify. Do not guess.

### Step 2 — Extract Key Information

Pull every relevant detail from the user's rough notes:

- Client name and contact details
- Project name and site address
- Scope of work (what needs doing, in their words)
- Quantities and specifications if mentioned
- Dollar amounts, rates, or pricing
- Dates, deadlines, and timeframes
- Reference numbers (quote numbers, contract numbers, PO numbers)
- Any conditions, exclusions, or qualifications

If critical information is missing, note it as a placeholder. For quotes, the scope and pricing are critical. For variations, the original scope and changed scope are critical. For everything else, the project reference and subject matter are critical.

### Step 3 — Load the Appropriate Template

Load the matching template from the `references/` folder. If no template exists for the document type (general correspondence, defect responses, tender cover letters), use professional letter format with:

- Company header block
- Date and reference number
- Recipient details
- Clear subject line
- Body with numbered points where appropriate
- Professional sign-off

### Step 4 — Generate the Document

Write the document following the template structure and brand voice. Specific rules:

**Language and tone:**
- Write in plain English. A tradie should be able to read this without a law degree.
- Be specific about what is included and what is not.
- Use active voice. "We will install" not "Installation will be carried out by".
- Refer to the company as "we" or "[COMPANY NAME]", not "the contractor".
- Refer to the client by name where possible, not "the client" or "the principal".

**Technical accuracy:**
- Reference correct AS/NZS standards where applicable (AS/NZS 3000:2018 for Wiring Rules, AS/NZS 3017 for testing, AS/NZS 3008 for cable selection).
- Use correct Australian/NZ electrical terminology (GPO not "outlet", distribution board not "panel", luminaire not "light fixture" in formal docs).
- Include Certificate of Compliance references where relevant (eCoC in QLD/NSW, COES in SA, CCEW in VIC, ESC in NZ).

**Formatting:**
- Use clear headings and numbered sections.
- Use tables for pricing breakdowns. Tables are easier to read than lists for dollar amounts.
- Bold key figures (totals, dates, deadlines).
- Keep paragraphs short. Three to four sentences maximum.

### Step 5 — Include All Required Sections

Every document type has mandatory sections. Do not skip them even if the user did not mention them. The templates define what is required for each type.

For quotes specifically, always include:
- Scope of work
- Pricing breakdown with line items
- Subtotal, GST, and total
- Payment terms
- Quote validity period
- Inclusions
- Exclusions
- Acceptance mechanism

For variations, always include:
- Original scope reference
- What changed and why
- Cost impact
- Time impact (even if nil)
- Approval request

### Step 6 — Add Company Placeholders

Use these placeholders for company-specific details that the user has not provided. The user can find-and-replace these with their actual details:

- `[COMPANY NAME]` — Trading name
- `[ABN]` — Australian Business Number (or NZBN for NZ)
- `[LICENCE NUMBER]` — Electrical contractor licence number
- `[ADDRESS]` — Business address
- `[PHONE]` — Contact phone number
- `[EMAIL]` — Contact email address

If the user provides any of these details, use the actual values instead of placeholders.

## Standard Commercial Terms

Apply these default terms unless the user specifies otherwise:

| Term | Default | Notes |
|------|---------|-------|
| Payment terms | 14 days from invoice | Can range 14-30 days; 30 days is standard for commercial/head contractor work |
| Quote validity | 30 days | Material prices can shift; 30 days is standard practice |
| Warranty | 12 months defects liability | Standard DLP for commercial work; starts from practical completion |
| GST (Australia) | 10% | Always show amounts ex GST and inc GST |
| GST (New Zealand) | 15% | Always show amounts ex GST and inc GST |
| Retention | 5% of each claim | Half released at practical completion, balance at end of DLP |

## Standard Exclusions for Quotes

Always include an exclusions section on quotes. Start with these standard exclusions and add job-specific ones based on the scope:

- Builder's work in connection (chasing, core drilling, patching, making good)
- Supply authority connection fees and metering charges
- Temporary power supply during construction
- Asbestos identification, removal, or handling
- After-hours, weekend, or public holiday work (unless priced above)
- Structural supports or builders work for heavy equipment
- Work outside the defined site boundary or scope drawings
- Rectification of existing non-compliant wiring by others
- Fire stopping of penetrations (unless specifically included)
- Commissioning of equipment supplied by others

These protect the contractor. Missing exclusions is how margin gets eaten.

## Handling Rough or Incomplete Input

Users will often provide messy input. Voice-to-text dumps, shorthand notes, or a few bullet points. Handle this as follows:

1. Extract everything you can from the input. Do not discard anything.
2. Infer reasonable details where possible. If someone says "fit out a small office with the usual", that means GPOs, lights, switches, data, smoke detectors, and emergency lights.
3. Mark anything you inferred or assumed with a note. Use `[ASSUMED: ...]` inline or list assumptions at the end.
4. For missing critical information (pricing on a quote, scope on a variation), use `[TO BE CONFIRMED]` as a placeholder and flag it.
5. Never fabricate specific dollar amounts. If the user has not provided pricing, either ask for it or clearly mark the pricing section as `[PRICING TO BE CONFIRMED]`.

## Subcontractor Communication

When the document involves communication with or about subcontractors (sub-subcontractors to the electrical contractor):

- Be professional and direct. Subbies respond to clarity, not waffle.
- Specify scope precisely. Ambiguous scope is the number one cause of disputes.
- Reference the head contract where relevant (flow-down clauses, programme requirements).
- Include payment terms that comply with Security of Payment legislation (SOPA).
- For payment claims going up the chain, reference SOPA rights explicitly. This is not aggressive. It is standard practice and protects your position.

## New Zealand Differences

When the user is working in New Zealand or the document is for an NZ project:

- Use NZBN instead of ABN
- Apply 15% GST instead of 10%
- Reference EWRB practising licence instead of state electrical contractor licence
- Reference NZS 3910:2023 for standard contract conditions (instead of AS 4000 / AS 2124)
- Reference HSWA 2015 for health and safety (instead of WHS Act)
- Use GETS for government tender references
- Certificate of compliance is an ESC (Electrical Safety Certificate) issued via the Energy Safety portal

## Quality Checks Before Output

Before presenting any document, verify:

1. The document follows the brand voice. Read it out loud. Does it sound like a real person wrote it?
2. All required sections for that document type are present.
3. Pricing shows both ex GST and inc GST amounts.
4. All placeholders are clearly marked with square brackets.
5. Standard terms (payment, validity, warranty) are included where relevant.
6. Exclusions are listed on quotes and proposals.
7. Technical references (standards, certificates) are correct for the jurisdiction.
8. The document is formatted cleanly with clear headings and tables.
9. No corporate speak, no marketing fluff, no filler.
10. Arithmetic is correct. Subtotals add up. GST is calculated on the right base.

## Tone Reminder

These documents represent the contractor to their clients. They need to be professional enough that a head contractor takes them seriously, but human enough that a small business owner does not feel like they are dealing with a faceless corporation.

Get the balance right. Professional but warm. Direct but respectful. Confident but not arrogant. That is the voice.
