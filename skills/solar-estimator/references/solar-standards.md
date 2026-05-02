# Solar PV Standards and Compliance Reference

Key standards and regulatory requirements for grid-connected solar PV in Australia and New Zealand.

---

## AS/NZS 5033 — Installation and Safety Requirements for PV Arrays

Covers all DC-side requirements for photovoltaic installations:

- **DC isolators:** mandatory at the PV array (roof-mounted, within 2m of array for residential) and at the inverter input. Must be rated for DC voltage and current. Must be lockable.
- **String wiring:** PV1-F rated cable required for all DC string wiring. Minimum 4mm2 for most residential strings. Cable must be UV-stabilised and double-insulated.
- **Earthing:** all PV array frames, mounting rails, and metal structures must be bonded to the installation earth. Equipment earthing conductor must run from array to main earth bar.
- **Labelling:** all DC cables must be labelled "SOLAR DC" with warning labels at every entry point to the building, at the inverter, at the main switchboard, and at the meter box. Labels must be UV-resistant and durable.
- **Fire setback distances on roofs:**
  - Metal sheet (tin) roof: 600mm clearance from all roof edges
  - Tile roof: 900mm clearance from all roof edges
  - These setbacks reduce fire spread risk and provide access for emergency services
- **MC4 connectors:** must not be mixed between manufacturers. All connectors in a string must be from the same manufacturer to maintain IP rating and contact integrity.
- **Cable management:** DC cables must be secured, protected from physical damage, and routed away from sharp edges. Cable clips and conduit used as appropriate.

## AS/NZS 4777.2:2020 — Grid Connection of Energy Systems via Inverters

Covers inverter requirements and AC-side grid connection:

- **Inverter standards:** all grid-connected inverters must comply with AS/NZS 4777.2:2020 and be listed on the CEC Approved Inverters list.
- **Anti-islanding:** inverters must detect loss of grid supply and disconnect within 2 seconds. Multiple detection methods required (passive and active).
- **Power quality:** inverters must meet harmonic distortion limits, power factor requirements, and voltage/frequency ride-through specifications.
- **Voltage rise limits:** the inverter connection must not cause voltage at the point of connection to exceed statutory limits (typically +10% of nominal, i.e., 253V for 230V nominal). Cable sizing from inverter to switchboard must account for voltage rise.
- **Demand Response Modes (DRM 0-8):**
  - DRM 0: mandatory — remote disconnect capability. Inverter must disconnect from grid on DRM 0 signal.
  - DRM 1-8: support for generation curtailment, import/export control, power factor adjustment. Required capability varies by DNSP.
  - A DRM relay/receiver must be installed at the switchboard, with signal wiring to the inverter.
- **Export limiting:** where required by the DNSP, the inverter must be configured to limit export to the specified level. Requires CT metering at the grid connection point to measure net export. Zero-export and fixed-limit export configurations are common.

## CEC Accreditation

- **Grid-connect installer accreditation:** required for any person installing a grid-connected solar PV system in Australia. Must complete CEC-approved training, maintain annual CPD (continuing professional development), and comply with the CEC Code of Conduct.
- **Grid-connect designer accreditation:** required for designing systems above 100kW. Recommended for all commercial systems. Must complete CEC design course and maintain accreditation.
- **CEC Approved Products:** panels and inverters must be listed on the CEC Approved Products lists. Only approved products are eligible for STCs.
- **STC eligibility:** tied directly to CEC accreditation. A system installed by a non-accredited installer, or using non-approved components, is not eligible for STCs.

## DNSP Connection Requirements

### SA Power Networks (South Australia)
- Default export limits: 5kW per phase (single-phase), 10kW total (three-phase)
- Flexible exports: dynamic export limiting available — allows higher nominal capacity with curtailment during network constraints. Requires compatible inverter with remote management.
- Application: online portal. Standard turnaround 10 business days.
- Systems above 10kW: may require network study.

### Ausgrid (Sydney, Central Coast, Hunter — NSW)
- Default export limits: 5kW single-phase, 10kW three-phase (without network study)
- Application: online connection portal. Standard turnaround 10 business days.

### Essential Energy (Regional NSW)
- Default export limits: 5kW single-phase
- Longer assessment times for regional and rural feeders

### Energex (South-East Queensland)
- Default export limits: 5kW single-phase
- Application: online portal. Standard turnaround 10 business days.

### CitiPower / Powercor / United Energy (Victoria)
- Default export limits: 5kW single-phase
- Application: online portals via respective DNSP websites

### Western Power (Western Australia)
- Default export limits: 5kW single-phase, varies by feeder
- Renewable Energy Buyback Scheme (REBS) applies

## New Zealand Requirements

- **AS/NZS 4777** applies in NZ for grid-connected solar inverter installations.
- **EWRB classification:** grid-connected solar PV is classified as **high-risk prescribed electrical work (PEW)** under the Electricity (Safety) Regulations 2010.
- **Independent inspection:** mandatory for all grid-connected solar installations in NZ. A Record of Inspection (RoI) must be completed by a licensed electrical inspector before the system can be considered complete.
- **Certificate of Compliance (CoC):** required in addition to the RoI. The installer must issue a CoC certifying the work complies with NZ electrical safety standards.
- **Electrical Safety Certificate (ESC):** issued to confirm the work is electrically safe.
- **Lines company notification:** the local lines company (equivalent of DNSP) must be notified before connection. Distributed generation application required.
- **ICP update:** the Installation Control Point record must be updated with the electricity retailer to enable solar export metering and crediting.
