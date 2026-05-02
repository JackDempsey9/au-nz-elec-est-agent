# Cable Types -- AU/NZ Electrical Installations

> Reference data for the cable-sizer skill. Covers common cable types used in Australian and New Zealand commercial and industrial electrical installations.

---

## Cable Type Reference

| Cable Type | Full Name | Insulation Material | Max Operating Temp | Typical Use | Notes |
|------------|-----------|--------------------|--------------------|-------------|-------|
| **TPS (V-75)** | Thermoplastic Sheathed | PVC | 75 degrees C | Standard domestic and light commercial wiring -- final subcircuits, GPOs, lighting | Twin and earth (2C+E) or three-phase (4C+E). Being superseded by V-90 in many applications. Lower current rating than V-90. |
| **V-90** | PVC 90 degrees C Insulated | PVC (upgraded compound) | 90 degrees C | General purpose -- final subcircuits, light commercial submains | Higher current rating than V-75 for the same cable size. Now the default for most new installations. Often still referred to as "TPS" colloquially. |
| **X-90 (XLPE)** | Cross-Linked Polyethylene | XLPE | 90 degrees C | Submains, distribution, heavy-duty circuits, industrial feeders | Superior current-carrying capacity. Better resistance to heat, moisture, and chemicals. Preferred for all submains cables. Stiffer to work with than PVC. |
| **LSF** | Low Smoke and Fume | LSF compound (halogen-free) | 90 degrees C | Enclosed public areas, escape routes, tunnels, hospitals, shopping centres | Specified when smoke and toxic fume generation during fire must be minimised. Required by NCC for certain building classifications. Similar current ratings to standard V-90/X-90. |
| **Fire-rated** | AS/NZS 3013 Compliant | Mineral, silicone, or mica-tape based | Maintains circuit integrity during fire | Emergency circuits -- fire alarm, emergency lighting, sprinkler pumps, smoke control, fire lifts | Must maintain circuit integrity for a specified period (typically 120 or 240 minutes) during fire exposure. Significantly more expensive than standard cable. Must be installed with AS/NZS 3013 compliant containment. |
| **SDI** | Single-core Double Insulated | PVC or XLPE with outer sheath | 75-90 degrees C (per insulation type) | Large submains, distribution boards, switchboard tails, solar DC | Single-core cables run individually or in groups. Used where multicore is impractical (large sizes) or where flexible routing is needed. |
| **Flexible** | Flexible Cable | PVC or rubber | 75-90 degrees C | Final connections to equipment, appliance leads, temporary installations | Not used for fixed wiring. Typically circular sheathed. Used for plug-in connections and equipment tails. |
| **PV1-F** | Photovoltaic Cable | Double-insulated XLPE/LSZH | 120 degrees C | Solar DC cable between panels and inverter | UV resistant, rated for outdoor exposure. Typically 4mm2 or 6mm2 for rooftop solar. Must comply with AS/NZS 5033. |

---

## Selection Guide

**Final subcircuits in buildings:**
- Default: V-90 (PVC 90 degrees C)
- If spec nominates V-75/TPS: use V-75 (lower ratings apply)
- Fire-rated areas: fire-rated cable per AS/NZS 3013

**Submains (MSB to DB, DB to SDB):**
- Default: X-90 (XLPE) multicore or SDI singles for large sizes
- XLPE gives higher current capacity per cable size -- often reduces the cable size needed by one step compared to PVC

**Fire and emergency circuits:**
- Mandatory: AS/NZS 3013 compliant fire-rated cable AND fire-rated containment
- No substitution permitted -- standard XLPE or PVC is not acceptable

**Escape routes and enclosed public areas:**
- LSF cable may be specified by the NCC or project specification
- Check the spec before defaulting to standard PVC

**Underground installations:**
- Use cables rated for direct burial (usually XLPE with appropriate sheath)
- Or install standard cable in conduit (PVC duct or heavy-duty conduit)
- PVC-sheathed cables in direct burial require additional mechanical protection

**Solar PV DC wiring:**
- PV1-F cable is the standard -- UV resistant, double insulated, 120 degrees C rated
- Do not use standard TPS or V-90 for DC solar string wiring

---

*Reference guide for common cable types. Consult the project specification and relevant standards for specific cable selection requirements.*
