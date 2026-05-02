# AS/NZS 3000:2018 Wiring Rules -- Plain Language Guide

This reference explains the key sections of AS/NZS 3000:2018 (the Wiring Rules) in plain language for apprentice study. It covers what each section means, why it matters, and what comes up in exams. This is not a reproduction of the standard -- it is a study guide. Always refer to your own copy of AS/NZS 3000 for the exact text.

---

## Part 1 -- Scope and General

**What it covers:** Part 1 sets out what the Wiring Rules apply to and defines key terms. The standard covers the design, construction, and verification of electrical installations in buildings, structures, and premises. It applies from the point of supply (where the network operator's responsibility ends and yours begins) through to the final subcircuits and connected equipment.

**Why it matters:** If you are doing electrical work on any installation in Australia or New Zealand, the Wiring Rules apply. There are very few exceptions (mines, railways, and some utility infrastructure have their own standards). Knowing the scope means you know when this standard is your bible and when you need to look elsewhere.

**Exam tip:** Questions often test whether a particular scenario falls under AS/NZS 3000 or a specialist standard. For example, a temporary construction site still falls under AS/NZS 3000, but you also need AS/NZS 3012 on top of it.

---

## Section 2.3 -- Protection Against Electric Shock

**What it covers:** This section deals with keeping people safe from electric shock. It breaks protection into two layers:

- **Basic protection** (previously called "direct contact protection") -- stopping people from touching live parts in the first place. This means insulation on conductors, enclosures around live components, barriers, and IP-rated covers.
- **Fault protection** (previously called "indirect contact protection") -- protecting people when something goes wrong and a fault puts voltage on parts that should not be live. This is where earthing, bonding, and RCDs come in.

**RCD requirements (the big change in 2018):**
The 2018 edition made RCD protection mandatory on all final subcircuits in domestic installations. That means every lighting circuit, every GPO circuit, every fixed appliance circuit needs RCD protection. In commercial installations, all socket outlets rated up to 20 A must be RCD-protected at 30 mA. This was the single biggest change in the 2018 edition and is heavily tested in exams.

**Why it matters:** Electric shock kills people. The two-layer approach means that even when one layer fails (e.g., insulation breaks down), the second layer (RCDs, earthing) catches the fault before it causes harm. Understanding this layered approach is fundamental to everything else in the standard.

**Exam tip:** Know the difference between basic and fault protection. Know what 30 mA means (the threshold below which a healthy adult's heart is unlikely to fibrillate). Know the RCD trip time requirements (300 ms at rated current, 40 ms at 5x rated current).

---

## Section 2.5 -- Protection Against Overcurrent

**What it covers:** Overcurrent means more current flowing through a conductor than it is rated for. This section covers two types:

- **Overload** -- a sustained current above the cable's rated capacity but below fault levels. Example: too many appliances on one circuit. The cable heats up slowly and can eventually catch fire.
- **Short circuit** -- a direct connection between active and neutral (or active and earth) creating a very high current for a very short time. Example: a nail through a cable. Massive current flows, arcing occurs, and fire or explosion can result if not cleared fast.

MCBs protect against both: the thermal element handles overloads (slow trip) and the magnetic element handles short circuits (fast trip). The MCB rating must be equal to or less than the cable's current-carrying capacity -- this ensures the breaker trips before the cable overheats.

**Why it matters:** Overcurrent protection prevents fires. An undersized cable with an oversized breaker is a fire waiting to happen. This is why cable sizing and protection device selection are always linked.

**Exam tip:** Understand MCB curves. B-curve trips at 3-5 times rated current (for resistive loads like GPOs). C-curve trips at 5-10 times (for inductive loads with moderate inrush like motors). D-curve trips at 10-20 times (for high-inrush loads like large motors or transformers). The exam loves asking which curve to use for a given scenario.

---

## Section 2.6 -- Protection Against Overvoltage

**What it covers:** Surge Protection Devices (SPDs) and protection against transient overvoltages from lightning strikes or switching events on the supply network. The 2018 edition introduced requirements for SPDs in certain installations.

**When SPDs are required:** Installations with equipment sensitive to overvoltage (electronic equipment, data systems) should have SPD protection. The standard provides guidance on when SPDs are recommended or required based on the building's exposure to lightning and the consequences of equipment damage.

**Why it matters:** A lightning strike nearby can send a voltage surge through the supply network that destroys electronic equipment. SPDs divert this surge to earth before it reaches the installation. As buildings become more reliant on electronics (smart systems, data networks, EV chargers), SPD protection becomes more important.

**Exam tip:** This is a lighter exam topic than RCDs or overcurrent, but know what an SPD does and where it is installed (at the main switchboard, with possible secondary SPDs at sub-distribution boards for sensitive equipment).

---

## Section 3.3 -- Wiring Systems

**What it covers:** The physical installation of cables -- what types are allowed, how they must be supported, protected, and installed. This is the hands-on section that covers your day-to-day work.

**Key points:**
- **Cable types allowed:** TPS (thermoplastic sheathed) for general wiring, XLPE for higher temperature ratings, SDI (single double insulated) in conduit, mineral-insulated (MICC) for fire-rated circuits, armoured cable for direct burial or mechanical protection.
- **Support spacing:** Every cable type has a maximum distance between supports. TPS clipped horizontally needs supports at least every 300 mm. In a vertical run, the spacing changes. These numbers are in the tables and examiners love them.
- **Bending radius:** You cannot bend a cable too tightly or you damage the insulation. The minimum bending radius depends on the cable type and size -- generally 6 times the overall cable diameter for most types, but check the tables for the specific cable.
- **Conduit fill:** You cannot pack a conduit full of cables. The standard limits how many cables can occupy a conduit based on the conduit size and cable sizes. Overfilled conduit causes heat buildup, makes pulling cables difficult, and damages insulation.
- **Segregation:** Extra-low voltage (ELV) circuits must be kept separate from low voltage (LV) circuits. Data cables and power cables have specific separation requirements. Fire-rated circuits must be segregated from non-fire-rated circuits.

**Why it matters:** Poor cable installation is the most common defect found during inspections. Cables that are not properly supported sag, get damaged, and fail. Overfilled conduit overheats. Tight bends crack insulation. Getting installation methods right is fundamental.

**Exam tip:** Know your support spacing for TPS and conduit. Know the conduit fill rules. Know which cable types go where -- you cannot use TPS in conduit, for example.

---

## Section 3.9 -- Switchboards

**What it covers:** Requirements for switchboard assemblies, now aligned with AS/NZS 61439 (which replaced AS/NZS 3439 in May 2021). All new switchboards must be either type-tested assemblies (TTA) or design-verified assemblies (DVA).

**Key points:**
- **IP ratings:** The switchboard's Ingress Protection rating must suit the installation environment. A switchboard outdoors needs a higher IP rating than one in a dry plant room. IP56 is common for outdoor, IP41 or IP31 for indoor.
- **Clearances:** Working space in front of switchboards must allow safe operation and maintenance. Minimum clearances are specified based on the switchboard's voltage and current rating.
- **Short-circuit rating:** The switchboard must be rated to withstand the prospective fault current at its point of installation. If the PFC exceeds the switchboard's rating, the board is non-compliant and dangerous.
- **Labelling:** Every circuit must be clearly labelled at the switchboard. Circuit directories must be accurate and up to date.

**Why it matters:** The switchboard is the nerve centre of every installation. A non-compliant switchboard is a serious safety risk -- short-circuit faults can cause arc flash explosions. The transition from AS/NZS 3439 to AS/NZS 61439 is recent and catches some people out.

**Exam tip:** Know that AS/NZS 61439 replaced AS/NZS 3439. Know the two compliance paths (TTA and DVA). Know what IP rating means and how to read the two digits (first digit = solids protection, second digit = water protection).

---

## Section 4 -- Particular Installations

**What it covers:** Special rules for installation types that present additional risks beyond a standard building.

**Bathrooms and wet areas:** Defined zones (Zone 0, 1, 2, and the area outside Zone 2) with specific rules about what equipment can be installed in each zone, IP ratings required, and bonding requirements. Socket outlets are generally not permitted in Zones 0 or 1. Supplementary equipotential bonding is required.

**Outdoor installations:** Equipment must be rated for the environment (UV resistance, IP rating for rain and dust). Cable entries must prevent water ingress. Weatherproof enclosures required.

**Construction sites:** Covered in detail by AS/NZS 3012, but AS/NZS 3000 Section 4 cross-references these requirements. All site power must be RCD-protected. Temporary wiring has specific requirements.

**Caravan parks and marinas:** Supply to caravan sites and marina berths has specific requirements for socket outlets, protection devices, and earthing arrangements due to the increased shock risk from damp environments and the transient nature of connections.

**Medical areas:** Patient safety demands enhanced protection -- cardiac-protected areas require specific earth leakage limits and equipotential bonding to prevent microshock.

**EV charging installations:** Added in recent amendments. EV chargers require dedicated circuits, appropriate RCD types (Type A or Type B depending on the charger type), and compliance with the charger manufacturer's installation requirements.

**Exam tip:** Bathroom zones are a favourite exam topic. Know the zone dimensions, what can go in each zone, and what IP rating is required. Construction site requirements under AS/NZS 3012 are also heavily tested.

---

## Section 5 -- Safety Services

**What it covers:** Electrical installations that support life safety systems -- emergency lighting, fire detection and alarm systems, and essential services that must remain operational during a fire or emergency.

**Emergency lighting (AS/NZS 2293):** Must illuminate escape paths for a minimum duration (90 minutes) when normal supply fails. Requires 6-monthly discharge testing and logbook maintenance. Exit signs must be clearly visible and correctly positioned.

**Fire detection:** Fire indicator panels (FIPs), manual call points (MCPs), smoke detectors, and interconnected alarm systems must be installed and maintained to the relevant standards.

**Essential services:** Circuits feeding safety systems may need fire-rated cable (MICC or equivalent) to maintain circuit integrity during a fire. These circuits have specific segregation, support, and protection requirements.

**Why it matters:** If the building is on fire, the emergency lighting, fire alarms, and smoke ventilation systems are keeping people alive. These systems must work when everything else has failed.

**Exam tip:** Know the 90-minute discharge test requirement for emergency lighting. Know what fire-rated cable is and when it is required. Understand that safety services circuits have different rules for RCD protection to avoid nuisance tripping that could disable life safety systems.

---

## Section 8 -- Verification (Cross-reference AS/NZS 3017)

**What it covers:** The mandatory testing and inspection requirements before any new or altered installation can be energised. This section points to AS/NZS 3017:2022 for the detailed test methods.

**Tests required (in order):**
1. Visual inspection -- check for defects, correct connections, labelling, clearances
2. Earth continuity -- all protective earth conductors continuous and low resistance
3. Insulation resistance -- minimum 1 megaohm between active-earth, neutral-earth, active-neutral (at 500 V DC test voltage)
4. Polarity -- active on the correct terminal everywhere
5. RCD testing -- correct trip time and trip current using a calibrated instrument
6. Earth fault loop impedance -- fault path impedance low enough for protection devices to clear faults within required time
7. Circuit identification and labelling -- every circuit correctly identified at the switchboard

**Why it matters:** Testing is the final safety gate before an installation goes live. A missed fault in testing can mean a live installation with a dangerous defect. Every electrician must be competent in all these tests. Every state exam tests them.

**Exam tip:** This is one of the most heavily examined topics in every state. Know every test, the correct order, the instruments used, the acceptable readings, and what a failed test means. Understand that you test BEFORE energising -- not after.
