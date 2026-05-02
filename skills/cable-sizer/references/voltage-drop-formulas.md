# Voltage Drop Formulas and Reference Values

> Reference data for the cable-sizer skill. Formulas and representative mV/A.m values based on AS/NZS 3008 methodology. Always verify against the current edition for final design.

---

## Formulas

### Single-Phase Voltage Drop

```
Vd = (I x L x mV/A.m) / 1000  volts
```

Where:
- Vd = voltage drop in volts
- I = design current in amperes (Ib)
- L = cable route length in metres (one way -- the formula accounts for the return conductor)
- mV/A.m = millivolt drop per ampere per metre (from the table below, single-phase column)

### Three-Phase Voltage Drop

```
Vd = (I x L x mV/A.m) / 1000  volts
```

Where:
- mV/A.m = millivolt drop per ampere per metre (from the table below, three-phase column)
- The three-phase mV/A.m values already account for the sqrt(3) factor

### Voltage Drop as Percentage

```
Vd% = (Vd / Vs) x 100
```

Where:
- Vs = nominal supply voltage: 230V (single-phase) or 400V (three-phase)

---

## AS/NZS 3000 Voltage Drop Limits

| Limit | Value | Application |
|-------|-------|-------------|
| **Maximum total** | 5% | From point of supply to the most distant point of utilisation (entire installation) |
| **Recommended for lighting** | 3% | To avoid visible dimming and flicker -- not mandatory but strongly recommended |
| **Submains allowance** | Typically 2-3% | The portion of the 5% budget consumed by the submains cable |
| **Final subcircuit allowance** | Remaining of 5% | Whatever remains after the submains voltage drop |

**Example budget allocation:**
- 230V single-phase supply: 5% = 11.5V total
- If submains drop is 4.6V (2%), then final subcircuit is limited to 6.9V (3%)
- For lighting: aim for 3% total = 6.9V (or less)

---

## Representative mV/A.m Values -- Copper Conductors

Values for copper conductors at maximum operating temperature. These are composite impedance values (resistance + reactance) applicable to typical power factor conditions.

### V-90 (PVC 90 degrees C) Multicore Cables

| Size (mm2) | Single-phase mV/A.m | Three-phase mV/A.m |
|------------|---------------------|---------------------|
| 1.5 | 29.0 | 25.1 |
| 2.5 | 17.5 | 15.2 |
| 4 | 11.0 | 9.5 |
| 6 | 7.3 | 6.4 |
| 10 | 4.4 | 3.8 |
| 16 | 2.8 | 2.4 |
| 25 | 1.8 | 1.55 |
| 35 | 1.3 | 1.12 |
| 50 | 0.95 | 0.83 |
| 70 | 0.68 | 0.59 |
| 95 | 0.50 | 0.44 |
| 120 | 0.40 | 0.35 |

### X-90 (XLPE 90 degrees C) Multicore Cables

| Size (mm2) | Single-phase mV/A.m | Three-phase mV/A.m |
|------------|---------------------|---------------------|
| 1.5 | 28.5 | 24.7 |
| 2.5 | 17.2 | 14.9 |
| 4 | 10.8 | 9.3 |
| 6 | 7.1 | 6.2 |
| 10 | 4.3 | 3.7 |
| 16 | 2.7 | 2.35 |
| 25 | 1.75 | 1.52 |
| 35 | 1.25 | 1.09 |
| 50 | 0.93 | 0.81 |
| 70 | 0.66 | 0.57 |
| 95 | 0.49 | 0.43 |
| 120 | 0.39 | 0.34 |

---

## Worked Example

**Scenario:** 32A single-phase load, 25m cable run, 6mm2 V-90 TPS cable, Australian conditions.

**Step 1 -- Look up mV/A.m:**
- 6mm2 V-90, single-phase: 7.3 mV/A.m

**Step 2 -- Calculate voltage drop:**
- Vd = (32 x 25 x 7.3) / 1000
- Vd = 5840 / 1000
- Vd = 5.84 V

**Step 3 -- Calculate percentage:**
- Vd% = (5.84 / 230) x 100
- Vd% = 2.54%

**Step 4 -- Check against limit:**
- 2.54% < 5% maximum --> PASS
- 2.54% < 3% lighting recommendation --> PASS (if this is a lighting circuit)

**Conclusion:** 6mm2 V-90 TPS is adequate for voltage drop on this circuit.

**What if the run was 50m?**
- Vd = (32 x 50 x 7.3) / 1000 = 11.68V
- Vd% = (11.68 / 230) x 100 = 5.08% --> FAIL (exceeds 5%)
- Solution: increase to 10mm2 (mV/A.m = 4.4)
- Vd = (32 x 50 x 4.4) / 1000 = 7.04V = 3.06% --> PASS

---

*Representative values for guidance. Verify against AS/NZS 3008.1.1 (AU) or AS/NZS 3008.1.2 (NZ), current edition, for final design.*
