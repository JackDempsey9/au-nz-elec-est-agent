# Solar PV Installation Labour Reference

Labour hour estimates and multipliers for solar PV installations in Australia and New Zealand.

---

## Installation Hours by System Size

| System Size | Total Hours | Panel Install | Electrical (DC/AC) | Commissioning | Design & Paperwork | Typical Crew |
|-------------|-------------|--------------|--------------------|--------------|--------------------|-------------|
| 5 kW | 8-12 hr | 4-6 hr | 3-4 hr | 1-2 hr | 4-6 hr | 2 installers, 1 day |
| 6.6 kW | 10-14 hr | 5-7 hr | 3-5 hr | 1-2 hr | 4-6 hr | 2 installers, 1 day |
| 10 kW | 16-24 hr | 8-12 hr | 5-8 hr | 2-3 hr | 6-8 hr | 2-3 installers, 1-2 days |
| 20 kW | 24-36 hr | 12-18 hr | 8-12 hr | 3-4 hr | 6-8 hr | 3 installers, 2 days |
| 30 kW | 32-48 hr | 16-24 hr | 10-16 hr | 3-4 hr | 8-12 hr | 3-4 installers, 2-3 days |
| 50 kW | 48-72 hr | 24-36 hr | 16-24 hr | 4-6 hr | 8-12 hr | 4 installers, 3-4 days |
| 100 kW | 80-120 hr | 40-60 hr | 24-36 hr | 6-8 hr | 12-16 hr | 4-6 installers, 5-8 days |

**Notes:**
- Panel install hours cover physical mounting of rails, panels, and DC string wiring on the roof
- Electrical hours cover DC home run cabling, inverter installation, AC wiring to switchboard, isolators, SPDs, earthing, and labelling
- Total hours are for the full crew — divide by crew size for calendar days
- Design and paperwork hours are for a qualified designer/electrician, not the install crew

## Roof Type Multipliers

| Roof Type | Multiplier | Reason |
|-----------|-----------|--------|
| Metal sheet (tin) | 1.0x | Base rate — fastest install, simple clip mounting |
| Tile (concrete/terracotta) | 1.2x | Tile removal and replacement, care not to break tiles, heavier brackets |
| Flat commercial | 1.0x | Easy access but tilt frame assembly adds handling time (offset by easier roof access) |
| Ground mount | 0.9x | Easiest panel handling at ground level, but pile driving / footing time offsets this |

Apply the multiplier to the panel install hours.

## Height Multipliers

| Building Height | Multiplier | Notes |
|----------------|-----------|-------|
| Single storey | 1.0x | Base rate — standard ladder access |
| Two storey | 1.1x | Edge protection required, longer cable runs, more material handling time |
| Three+ storey | 1.2-1.3x | Elevated work platform (EWP) or scaffolding required — add EWP hire as a separate line item ($300-$800/day) |

Apply the multiplier to all on-roof labour hours (panel install + portion of electrical).

## Commissioning Hours

| System Size | Commissioning Hours | Scope |
|-------------|-------------------|-------|
| Residential (up to 10 kW) | 2-4 hr | Inverter commissioning, monitoring setup, AC/DC testing, insulation resistance, earth continuity, RCD test, grid compliance verification |
| Small commercial (10-30 kW) | 4-6 hr | As above plus CT metering verification, export limit testing, DRM verification, multi-string testing |
| Medium commercial (30-100 kW) | 6-8 hr | As above plus power quality verification, protection relay testing, DNSP witness test if required |

## Design and Paperwork Hours

| System Size | Hours | Scope |
|-------------|-------|-------|
| Residential (up to 10 kW) | 4-6 hr | CEC system design report, single-line diagram, string sizing calculations, DNSP connection application, STC paperwork, as-built documentation, eCoC/CoC |
| Small commercial (10-30 kW) | 6-10 hr | As above plus detailed design report, structural assessment coordination, more complex DNSP application |
| Medium commercial (30-100 kW) | 10-16 hr | As above plus engineered design drawings, network study coordination, DRM configuration documentation, O&M manual |
| Large commercial (100 kW+) | 16-24 hr+ | Full engineering package, protection study, DNSP detailed application, commissioning plan, O&M manual, performance modelling report |

## Labour Rates

Reference `${CLAUDE_PLUGIN_ROOT}/shared/labour-rates.md` for current base and loaded rates.

**Typical loaded rates for solar estimating (AUD, 2025-2026):**

| Role | Loaded Rate ($/hr) | Use For |
|------|-------------------|---------|
| Solar installer | $65-80 | Panel mounting, rail installation, DC string wiring on roof |
| Electrician (A-grade) | $80-90 | DC/AC electrical work, inverter installation, switchboard connection, commissioning |
| Apprentice | $45-55 | Assisting installers on roof, material handling |
| Designer / engineer | $90-120 | System design, CEC documentation, DNSP applications |

**NZ rates (NZD):** apply approximately 0.85-0.95x of the AUD rates listed above, reflecting lower NZ base rates. Reference the NZ section of the shared labour rates file.
