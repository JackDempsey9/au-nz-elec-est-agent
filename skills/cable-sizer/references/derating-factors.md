# Derating Factors -- Representative Values

> Reference data for the cable-sizer skill. Values are representative of AS/NZS 3008 methodology. Always verify against the current edition of AS/NZS 3008.1.1 (AU) or AS/NZS 3008.1.2 (NZ) for final design.

---

## Installation Methods

AS/NZS 3008 classifies cable installations into reference methods that determine the base current-carrying capacity. Map the user's physical description to the correct method.

| Method | Description | Examples |
|--------|-------------|----------|
| **A** | Enclosed in thermally insulating wall | Cable in conduit embedded in insulated wall; cable directly in insulated wall |
| **B** | Enclosed in conduit or trunking | Cable in conduit on wall or in ceiling; cable in trunking; cable in enclosed cable channel |
| **C** | Clipped direct to a surface | Cable clipped to wall, ceiling, or beam; cable on non-perforated cable tray with cover |
| **D** | Direct buried in ground | Cable buried directly in soil (with or without protective covering) |
| **E** | On perforated cable tray | Cable on open cable tray, cable ladder, or cable basket (touching tray surface) |
| **F** | In free air (spaced) | Cable suspended, with spacing between cables; cable on tray with spacing maintained |
| **G** | Single-core cables, spaced, in free air | Individual single-core cables with clear spacing in open air (large submains) |

**Mapping common descriptions:**
- "In the wall" or "in conduit in the wall" --> Method A (if insulated wall) or Method B (if non-insulated)
- "In conduit on the surface" --> Method B
- "Clipped to the beam" or "clipped to the ceiling" --> Method C
- "On cable tray" --> Method E (perforated) or Method C (solid/covered)
- "Underground" or "buried" --> Method D
- "In the ceiling space hanging" --> Method C or F depending on spacing

---

## Temperature Derating Factors (Ct)

### Australian Conditions (AS/NZS 3008.1.1) -- Reference Ambient 40 degrees C

| Ambient Temp (degrees C) | V-75 (75 degrees C cable) | V-90 (90 degrees C cable) | X-90 (XLPE 90 degrees C cable) |
|--------------------------|---------------------------|---------------------------|-------------------------------|
| 25 | 1.20 | 1.14 | 1.14 |
| 30 | 1.13 | 1.10 | 1.10 |
| 35 | 1.07 | 1.05 | 1.05 |
| 40 | 1.00 | 1.00 | 1.00 |
| 45 | 0.93 | 0.95 | 0.95 |
| 50 | 0.85 | 0.89 | 0.89 |
| 55 | 0.76 | 0.84 | 0.84 |
| 60 | 0.65 | 0.77 | 0.77 |

### New Zealand Conditions (AS/NZS 3008.1.2) -- Reference Ambient 30 degrees C

| Ambient Temp (degrees C) | V-75 (75 degrees C cable) | V-90 (90 degrees C cable) | X-90 (XLPE 90 degrees C cable) |
|--------------------------|---------------------------|---------------------------|-------------------------------|
| 25 | 1.05 | 1.04 | 1.04 |
| 30 | 1.00 | 1.00 | 1.00 |
| 35 | 0.94 | 0.96 | 0.96 |
| 40 | 0.87 | 0.91 | 0.91 |
| 45 | 0.79 | 0.87 | 0.87 |
| 50 | 0.71 | 0.82 | 0.82 |
| 55 | 0.61 | 0.76 | 0.76 |
| 60 | 0.50 | 0.71 | 0.71 |

---

## Grouping Derating Factors (Cg)

When multiple circuits are installed together, each cable heats its neighbours. The grouping factor reduces the allowable current to prevent overheating.

### Cables on Tray (Methods C and E) -- Single Layer

| Number of Circuits | Derating Factor |
|-------------------|-----------------|
| 1 | 1.00 |
| 2 | 0.87 |
| 3 | 0.82 |
| 4 | 0.77 |
| 6 | 0.73 |
| 9 | 0.69 |
| 12 | 0.66 |
| 16 | 0.63 |
| 20 | 0.61 |

### Cables Enclosed in Conduit or Trunking (Method B)

| Number of Circuits | Derating Factor |
|-------------------|-----------------|
| 1 | 1.00 |
| 2 | 0.80 |
| 3 | 0.70 |
| 4 | 0.65 |
| 6 | 0.57 |
| 9 | 0.50 |
| 12 | 0.45 |
| 16 | 0.41 |
| 20 | 0.38 |

**Notes on grouping:**
- A "circuit" for grouping purposes is typically one multicore cable or one set of single-core cables forming a circuit
- If cables on a tray are spaced by at least one cable diameter, grouping derating may be reduced or eliminated
- Cables of different sizes grouped together: apply the derating factor for the total number of circuits to each cable individually
- Spare circuits (unused cables) in a conduit do not generate heat and are generally excluded from the grouping count

---

## Thermal Insulation Derating (Ci)

When cables pass through or are in contact with thermal insulation, their ability to dissipate heat is reduced.

| Condition | Derating Factor (Ci) |
|-----------|---------------------|
| Cable clipped to surface and covered by thermal insulation on one side only | 0.75 |
| Cable completely surrounded by thermal insulation for up to 0.5m | 0.75 |
| Cable completely surrounded by thermal insulation for more than 0.5m | 0.50 |
| Cable in conduit in thermally insulated wall (Method A) | Already accounted for in Method A ratings -- do not double-derate |

**Practical guidance:**
- Cables penetrating through insulated walls via a short sleeve: use 0.75 if the penetration length is under 0.5m
- Cables run along the top of ceiling insulation (touching insulation): use 0.75
- Cables run under ceiling insulation (completely covered): use 0.50 for runs over 0.5m
- If the cable is elevated above insulation on clips or supports with an air gap, no insulation derating is needed

---

## Buried Cable Derating (Cs)

For cables installed underground (Method D), the current rating depends on soil thermal resistivity and burial depth.

### Soil Thermal Resistivity Correction

| Soil Thermal Resistivity (degrees C.m/W) | Correction Factor |
|-------------------------------------------|-------------------|
| 0.5 (wet soil, clay) | 1.28 |
| 0.7 (damp soil) | 1.16 |
| 1.0 (standard NZ reference) | 1.00 |
| 1.2 (standard AU reference) | 0.94 |
| 1.5 (dry soil) | 0.86 |
| 2.0 (very dry soil, sand) | 0.76 |
| 2.5 (extremely dry) | 0.70 |

### Burial Depth Correction

| Burial Depth | Correction Factor |
|-------------|-------------------|
| 0.5m (standard domestic) | 1.00 |
| 0.6m (standard commercial) | 0.98 |
| 0.8m (under roads) | 0.95 |
| 1.0m (deep burial) | 0.92 |
| 1.25m | 0.89 |

---

*Representative values for guidance. Verify against AS/NZS 3008.1.1 (AU) or AS/NZS 3008.1.2 (NZ), current edition, for final design.*
