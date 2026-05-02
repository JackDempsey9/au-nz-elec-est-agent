# AU/NZ Electrical Estimator

Free AI tools for Australian and New Zealand electrical contractors. Built by a sparky, for sparkies.

## What this is

A Claude Code plugin with 12 tools covering electrical estimating, compliance checking, cable sizing, quoting, SWMS generation, and more. Everything is built on real AU/NZ standards (AS/NZS 3000, 3008, 61439, etc.), real labour rates (Award and EBA), and real industry practices.

No subscriptions. No signups. Install it and use it.

## Who it's for

Electrical contractors and estimators working on commercial and industrial projects in Australia and New Zealand. Tier 2 and Tier 3 focus, but useful across the board. Also helpful for apprentices studying for their licence.

## What's included

### Agent

| Tool | What it does |
|------|-------------|
| **electrical-estimator** | Interactive estimating agent. Walks through a job step by step — scope, materials, labour, overheads, margin. Produces structured estimates for commercial and industrial work. |

### Skills

| Tool | What it does |
|------|-------------|
| **quick-quote** | Fast ballpark estimate from a job description. Per-point pricing, instant output. |
| **material-takeoff** | Detailed material lists across 10 categories from job descriptions. |
| **cable-sizer** | Cable sizing per AS/NZS 3008. Current rating, derating, voltage drop. |
| **compliance-check** | Check work against AS/NZS 3000 and 15 other standards. State-specific requirements. |
| **swms-generator** | Generate Safe Work Method Statements for electrical tasks. WHS compliant. |
| **client-comms** | Turn rough notes into professional quotes, variation notices, completion certs. |
| **variation-manager** | Track and price scope variations. Variation register, SOPA rights. |
| **solar-estimator** | Solar PV system design and costing. AS/NZS 4777, AS/NZS 5033. |
| **ev-charger-estimator** | EV charging infrastructure estimating. Level 2 and DC fast. |
| **apprentice-study** | Study tool for electrical apprentices. Wiring Rules, exam prep, quiz mode. |
| **material-price-tracker** | Material pricing context, trends, and escalation guidance. |

## Installation

### Claude Code

```bash
claude --plugin-dir /path/to/au-nz-elec-est-agent
```

Or add to your project's `.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "au-nz-elec-est-agent@local": true
  }
}
```

### Other agentic platforms

The skills and agent configs are standard markdown files. Adapt the `skills/` and `agents/` directories to your platform's format.

## Usage

Just ask naturally:

- "Quick quote for a 200m2 office fitout, 60 GPOs, 40 LED panels, 20 data points"
- "Size a cable for a 32A circuit, 45m run, in conduit, 40 degrees ambient"
- "Generate a SWMS for cable tray installation at 4m height"
- "Check if this switchboard setup is compliant with AS/NZS 61439"
- "Write a quote for this job" (paste your rough notes)
- "Quiz me on earthing and bonding"
- "What's happening with cable prices right now?"

## Standards referenced

- AS/NZS 3000:2018 — Wiring Rules
- AS/NZS 3008.1 — Cable Selection
- AS/NZS 3012:2019 — Construction Sites
- AS/NZS 61439 — Switchboard Assemblies
- AS/NZS 3013 — Fire-Resistant Cable Systems
- AS/NZS 3017:2022 — Verification and Testing
- AS/NZS 2293 — Emergency Lighting
- AS/NZS 4777.2:2020 — Grid Connection (Solar)
- AS/NZS 5033 — PV Array Installation
- AS/NZS 4836 — Safe Working on Low-Voltage
- AS/NZS 3760:2022 — Test and Tag

## Important notes

- Labour rates and material prices are based on 2025-2026 data. Verify against current market conditions before using in live estimates.
- Cable sizing provides guidance based on AS/NZS 3008 methodology. Results should be verified by a qualified person for final design.
- Standards references explain application and methodology. They do not reproduce copyrighted standard text.
- Brand references are based on common availability in the AU/NZ market, not endorsements.

## Contributing

Found a gap? Got better rate data? Know a standard reference that's missing? Pull requests welcome. Keep it practical, keep it AU/NZ specific.

## Licence

MIT

## Author

Jack Dempsey
