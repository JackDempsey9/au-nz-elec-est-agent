# Solar System Sizing Reference

Quick reference for PV system sizing parameters in Australian and New Zealand installations.

---

## System Size Tiers

| Tier | DC Capacity | Typical Application | Inverter Phase | DNSP Process |
|------|-------------|--------------------|--------------------|--------------|
| Residential | 5-10 kW | Houses, townhouses, units | Single or three-phase | Fast-track approval |
| Small commercial | 10-30 kW | Small offices, retail, cafes, workshops | Three-phase | Standard application |
| Medium commercial | 30-100 kW | Warehouses, shopping centres, schools, factories | Three-phase | Network study may be required |
| Large commercial / ground mount | 100 kW - 5 MW | Industrial sites, farms, solar farms, car parks | Three-phase (HV for >1MW) | Detailed network study required |

## Panel-to-Inverter Ratio (DC:AC Ratio)

- **Standard range:** 1.2:1 to 1.33:1
- This means a 5kW inverter can accept 6.0-6.65kW of DC panel capacity
- CEC guidelines permit oversizing up to 1.33:1 without additional engineering justification
- Rationale: panels rarely produce nameplate output; oversizing fills the inverter capacity curve and increases total energy harvest, particularly in morning, evening, and overcast conditions
- Systems below 1.0:1 are undersized and waste inverter capacity
- Systems above 1.33:1 require engineering justification and may void warranties

## Roof Area Required

- **Standard 400-450W panels:** approximately 6-7 m2 per kW of DC capacity
- Individual panel dimensions (typical): 1.7m x 1.1m (~1.87 m2 per panel)
- A 440W panel produces approximately 0.235 kW per m2 of panel area
- Allow additional area for fire setbacks (600mm for metal roofs, 900mm for tile roofs per AS/NZS 5033), ridge clearance, and access walkways
- Flat roofs with tilt frames require approximately 8-10 m2 per kW due to inter-row spacing to prevent shading

## Orientation Impact (Southern Hemisphere)

| Orientation | Yield Factor | Notes |
|-------------|-------------|-------|
| North | 100% | Optimal in southern hemisphere |
| North-east / North-west | 95% | Minimal loss, good for morning/afternoon peak |
| East | 80-85% | Favours morning generation |
| West | 80-85% | Favours afternoon generation, aligns with afternoon peak pricing |
| East-west split (flat roof) | 85-90% | Lower peak but flatter generation curve through the day, better self-consumption |
| South | 60-70% | Generally not recommended; only viable on flat roofs with tilt frames angled north |

- Flat roofs: use tilt frames at approximately 10 degrees north-facing. Low tilt angle is a compromise between yield optimisation and wind loading / inter-row shading.

## Typical Yield by Location

| City | Zone | Daily Yield (kWh/kWp/day) | Annual Yield (kWh/kWp) |
|------|------|--------------------------|----------------------|
| Darwin | 1 | 5.2 | 1,898 |
| Cairns | 1 | 5.0 | 1,825 |
| Alice Springs | 2 | 5.5 | 2,008 |
| Perth | 3 | 5.0 | 1,825 |
| Brisbane | 3 | 4.6 | 1,679 |
| Adelaide | 3 | 4.8 | 1,752 |
| Sydney | 3 | 4.4 | 1,606 |
| Canberra | 3 | 4.5 | 1,643 |
| Melbourne | 4 | 4.2 | 1,533 |
| Hobart | 4 | 3.9 | 1,424 |
| Auckland | 4 | 3.8 | 1,387 |
| Wellington | 4 | 3.6 | 1,314 |
| Christchurch | 4 | 3.6 | 1,314 |

Yields assume north-facing, unshaded, optimal tilt angle. Adjust for orientation, shading, soiling, and system losses (typically 10-15% total deration from ideal).

## String Sizing Considerations

- **Voc at lowest temperature:** calculate string open-circuit voltage at the lowest expected ambient temperature (typically 0 to -5 degrees C in southern AU/NZ). Use temperature coefficient from the panel datasheet (typically -0.27 to -0.35%/degree C for Voc).
- **Vmp range:** ensure the string operating voltage (Vmp) at operating temperatures falls within the inverter's MPPT voltage window across all expected conditions (hot summer to cold winter).
- **Maximum input voltage:** residential inverters are typically 600V max; commercial inverters 1000V max. String Voc at lowest temperature must not exceed this.
- **Maximum input current per MPPT:** each MPPT tracker has a maximum current rating. Total string current connected to one MPPT must not exceed this.
- **Minimum MPPT voltage:** at highest expected temperatures (~70 degrees C cell temperature), the string Vmp must remain above the inverter's minimum MPPT voltage, otherwise the inverter will shut down.
