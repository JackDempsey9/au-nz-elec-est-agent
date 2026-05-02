# EV Electrical Design — Technical Reference

Design guidance for EV charging electrical infrastructure. All references to AS/NZS 3000:2018 Section 4.7 and AS/NZS 3008.

---

## EVDB (EV Distribution Board)

Install a dedicated EVDB for installations with 3 or more chargers. Benefits:
- Clean separation of EV load from general building circuits
- Easier load management and monitoring
- Simplified future expansion — add charger circuits without touching the MSB
- Dedicated RCD and MCB protection for EV circuits

EVDB sizing:
- Allow one way per charger circuit plus 20-50% spare ways for future expansion
- Size the submain feeding the EVDB for the total connected load with diversity applied at the board level
- Typical EVDB: 12-36 way three-phase distribution board ($2,000-$8,000 supplied and installed)
- Locate the EVDB as close to the charger cluster as practical to minimise individual circuit cable runs

---

## Cable Sizing — Continuous Load

EV chargers operate at 100% duty cycle for cable sizing under AS/NZS 3008. Do not apply demand diversity to individual charger circuit cables.

| Charger Type | Circuit Rating | Minimum Cable Size | Verify For |
|-------------|---------------|-------------------|------------|
| 7kW single-phase | 32A single-phase | 6mm2 TPS (twin + earth) | Runs over 25m — voltage drop may require 10mm2 |
| 22kW three-phase | 32A per phase | 6mm2 four-core + earth | Runs over 30m — voltage drop may require 10mm2 |
| 50kW DC charger | ~80A three-phase | 25mm2 four-core + earth | Length-dependent — 35mm2 for runs over 20m |
| 150kW DC charger | ~250A three-phase | 70-95mm2 four-core + earth | Always verify — dedicated design required |

**Voltage drop limit:** 5% maximum from the point of supply to the charger (AS/NZS 3000). For long cable runs, calculate voltage drop and upsize cable accordingly. The submain from MSB to EVDB consumes part of this budget — allocate approximately 2-3% for the submain and 2-3% for the final charger circuits.

**Installation methods affecting derating:**
- Direct buried: apply burial derating factors per AS/NZS 3008
- Grouped in conduit or tray: apply grouping derating factors — critical for multiple charger circuits run together
- Thermal insulation contact: apply insulation derating — relevant for cables in insulated walls

---

## Protection

**RCD requirements (AS/NZS 3000:2018 Section 4.7):**

| RCD Type | Detects | When to Use | Indicative Cost |
|----------|---------|-------------|-----------------|
| Type A | AC fault currents and pulsating DC | Minimum requirement for all EV circuits. Use when the charger has built-in DC 6mA fault detection. | $200-$400 per device |
| Type B | AC, pulsating DC, and smooth DC fault currents | Required when the charger does NOT have built-in DC 6mA fault detection. Check charger datasheet. | $400-$1,200 per device |

Most reputable AC charger brands (ABB, Schneider, Wallbox, Ocular) include built-in DC 6mA detection, allowing use of the cheaper Type A RCD. Always verify with the manufacturer datasheet before specifying.

**MCB selection:**
- 32A Type C MCB for 7kW and 22kW AC chargers (Type C handles the inrush current of the charger electronics)
- Higher-rated MCBs or MCCB for DC chargers — match to the charger manufacturer's requirements

**Isolator:**
- Install a lockable isolator at each charger location for maintenance access
- Required by AS/NZS 3000 for fixed appliance installations
- $100-$250 per isolator installed

---

## Load Management

**Static load management:**
- Fixed maximum current per charger set via charger DIP switches or configuration
- No communication between chargers or to a central controller
- Cost: nil additional (configuration only)
- Limitation: all chargers are limited to their static allocation regardless of actual demand

**Dynamic load management:**
- CT clamp on the main incomer or EVDB submain monitors real-time current draw
- Central controller (or cloud-based platform) adjusts each charger's maximum current via OCPP
- Available capacity is shared dynamically across all connected chargers
- Cost: $1,500-$5,000 for the controller and CT setup; chargers must support OCPP 1.6J or later
- Benefit: maximises charging throughput within available supply capacity

**Phase balancing:**
- Distribute single-phase chargers evenly across L1, L2, and L3 phases
- Dynamic load management systems can rebalance in real time
- Unbalanced loading causes neutral current and may trip upstream protection

---

## Supply Assessment

Check existing supply capacity before designing:

1. Obtain the main switch rating and incoming supply cable size
2. Determine existing maximum demand (from energy bills, or measure with a data logger)
3. Calculate available spare capacity: main switch rating minus existing maximum demand
4. Compare spare capacity against proposed EV load
5. If EV load exceeds spare capacity: recommend dynamic load management (limits charging to available capacity) or supply upgrade (expensive but removes the constraint)

**Common scenario:** A commercial building with a 200A three-phase supply and 150A existing peak demand has approximately 50A spare capacity per phase. This supports approximately 35kW of EV charging without supply upgrade — sufficient for 5 x 7kW chargers or a mix with dynamic load management.

---

## Earthing

- Equipotential bonding in car parks with metallic structures (steel columns, barriers, drainage grates)
- Earth electrode at the EVDB if it is a separate structure from the main building
- Verify earth fault loop impedance at each charger location during commissioning
- Bonding conductor sizing per AS/NZS 3000 Table 5.1

---

*All cable sizes are indicative and must be verified by voltage drop and fault current calculations for the specific installation. A licensed electrical designer or engineer should verify designs for installations over 100A or with multiple chargers.*
