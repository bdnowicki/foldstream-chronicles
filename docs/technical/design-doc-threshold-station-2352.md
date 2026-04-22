---
title: "Threshold Station: Deep Space Staging Facility Design Brief"
type: technical
universe: "The Foldstream Epoch"
era: "Reclamation Era"
date_in_universe: "22 September 2352 STC"
author_in_universe: "Joint TFA-Compact-ORS Engineering Division, Station Architecture Branch"
word_count_target: 2500
classification: "RESTRICTED"
cross_references:
  - technical/engineering-specifications-helix-station.md
  - technical/mark-iii-technical-brief.md
  - technical/power-systems-fusion-reactors.md
  - technical/exotic-matter-handling.md
  - technical/qec-operations-manual.md
---

# Threshold Station: Deep Space Staging Facility Design Brief

**Publication Reference:** JED-SAB-0352
**Distribution:** RESTRICTED — Joint Engineering Division and Exploration Command Personnel
**Prepared by:** Joint TFA-Compact-ORS Engineering Division, Station Architecture Branch
**Date:** 22 September 2352 STC

---

## 1. Mission Statement

1.1 This design brief defines the requirements, architecture, and construction plan for Threshold Station — a permanent deep space staging facility to be positioned approximately 200 lightyears from Sol in the direction of the galactic core. Threshold Station will serve as the primary forward base for deep galactic exploration missions operating Mark-III Foldstream Engines.

1.2 The Nova Brasilia Accords (2305) established Joint Exploration Command and authorized the construction of forward staging infrastructure beyond 100 lightyears from Sol. Threshold Station is the first facility built under this mandate and represents the deepest permanent human installation ever constructed.

1.3 The Mark-III engine's 200-lightyear fold range and 12-hour cooldown period make Threshold Station reachable from Sol in approximately 2 days. From Threshold, exploration vessels can reach targets up to 400 lightyears from Sol in a single additional fold sequence — opening vast regions of the galaxy to systematic survey.

---

## 2. Site Selection

### 2.1 Location

| Parameter | Value |
|---|---|
| **Position** | 200 lightyears from Sol, galactic coordinates (l=0.8, b=-2.1) |
| **Nearest star** | HIP 24601 (K3V main-sequence), 1.2 ly |
| **Nearest colony** | Avalon (82 Eridani b), 181 ly |
| **Nearest Crucible station** | Crucible-III (PSR J1012+5307), 640 ly |
| **Gravity well clearance** | Station positioned in deep intergalactic void, >2 AU from any significant mass |

### 2.2 Selection Rationale

2.2.1 The site was selected based on four criteria:

1. **Fold geometry:** The position is within a single Mark-III fold sequence (200 ly) from Sol. This is the maximum useful staging distance — any further and the station itself becomes a multi-fold destination, defeating its purpose as a single-hop waypoint.

2. **Galactic direction:** The galactic core direction maximizes coverage of unexplored space, including 5 of the 7 Builder Coordinate systems. The BC-1 through BC-5 targets are all accessible from Threshold within 1–3 additional fold sequences.

3. **Gravity well clearance:** The deep void location ensures that vessels can initiate fold sequences immediately upon departure, without needing to transit to a safe distance from local gravity wells. This eliminates the hours-long subluminal transit that gravity well proximity would require.

4. **Fold corridor confluence:** Gravitational modeling indicates this position sits at a natural convergence point for optimal fold corridors toward multiple targets of interest. Departures from Threshold experience 8–12% better fold efficiency than equivalent-distance departures from inner human space.

---

## 3. Station Architecture

### 3.1 Configuration

3.1.1 Threshold Station is designed as a single-ring toroidal station with an expanded central hub — a simpler architecture than Helix Station's multi-ring design, reflecting Threshold's focused operational mission.

| Component | Dimensions | Function |
|---|---|---|
| **Main ring** | 1,800 meters diameter, 120 meters cross-section | Crew habitation, command, recreation, life support, medical |
| **Central hub** | 280 meters diameter | Docking (12 berths), cargo transfer, exotic matter storage, QEC terminal |
| **Spoke connectors** | 6 spokes, 760 meters each | Transit between hub and ring; utility conduits; emergency shelter |
| **External docking pylons** | 4 pylons, 400 meters each | Large vessel berths (Farthest Shore-class and above) |

### 3.2 Artificial Gravity

3.2.1 The main ring rotates at 0.67 RPM, providing 0.9g artificial gravity at the outer deck. This is higher than Helix Station's 0.8g — a deliberate decision based on medical data showing that crews preparing for extended deep galactic missions benefit from near-Earth gravity conditioning.

3.2.2 The central hub operates in microgravity. All docking, cargo transfer, and exotic matter handling operations are conducted in microgravity to simplify vessel approach and eliminate gravity-induced loading on docking clamps.

### 3.3 Population Capacity

| Category | Number |
|---|---|
| Permanent crew | 4,200 |
| Transient (expedition crews, supply personnel) | Up to 2,000 |
| Maximum surge capacity (emergency) | 8,000 |

---

## 4. Operational Systems

### 4.1 Exotic Matter Storage

4.1.1 Threshold Station maintains the largest single exotic matter reserve outside the Crucible stations: approximately 200 grams. This reserve is stored in 40 SMLC-III containment units (5 grams capacity each), distributed across four independent storage vaults in the central hub.

4.1.2 Each vault is blast-isolated from the others. Containment units are spaced at minimum 10-meter intervals within each vault (reflecting the post-2215 safety standards). [See: technical/exotic-matter-handling.md]

4.1.3 The reserve supports:
- Refueling of exploration vessels (a Mark-III vessel carrying maximum reserves requires approximately 420 grams for a 200 ly fold; partial refueling is more typical)
- Station emergency fold capability (the station itself does not fold, but the reserve ensures that any vessel at Threshold can depart under emergency conditions)
- Contingency allocation for unforeseen operational requirements

### 4.2 Communications

4.2.1 Threshold Station maintains two QEC pairs:

| QEC Pair | Partner Station | Purpose |
|---|---|---|
| QEC-T1 | Luna Fleet Command, Sol | Primary operational and administrative communications |
| QEC-T2 | Helix Station | Secondary communications; relay to Compact and ORS command |

4.2.2 At 1,200 bits per second, QEC bandwidth is the station's most constrained resource. A strict prioritization protocol governs message queuing:

1. Emergency/distress communications
2. Operational orders and mission data
3. Administrative communications
4. Personal messages (allocated 15% of daily bandwidth)

4.2.3 Conventional laser relay communications to the nearest star system (HIP 24601) require 1.2 years. Threshold Station is operationally dependent on QEC for all meaningful communication. [See: technical/qec-operations-manual.md]

### 4.3 Power Systems

4.3.1 Threshold Station is powered by 4 Baltic Energy Group CR-600 fusion reactors, each producing 1.1 GW electrical. Total station power: 4.4 GW.

4.3.2 Power allocation:

| System | Power Draw | Percentage |
|---|---|---|
| Life support and environmental | 800 MW | 18% |
| Ring rotation drives | 200 MW | 5% |
| Docking and cargo operations | 400 MW | 9% |
| Exotic matter containment (SMLC-III units) | 600 MW | 14% |
| Sensors and communications | 300 MW | 7% |
| Station-keeping thrusters | 100 MW | 2% |
| Vessel support services (shore power) | 1,200 MW | 27% |
| Reserve and peak demand | 800 MW | 18% |

4.3.3 The CR-600 reactors represent the latest generation of shipyard fusion systems, adapted for station installation. [See: technical/power-systems-fusion-reactors.md]

---

## 5. Defense Systems

### 5.1 Threat Assessment

5.1.1 Threshold Station's position, 200 lightyears from the nearest inhabited system, renders conventional military threats unlikely. However, the station's exotic matter reserve (200 grams) represents a significant strategic asset that must be protected.

5.1.2 The primary threat scenarios are:
- Unauthorized vessel approach (piracy, rogue elements)
- Internal security incidents
- Natural hazards (micro-meteorite, debris)

### 5.2 Defensive Systems

| System | Specification |
|---|---|
| **Point defense arrays** | 24 automated laser turrets (360-degree coverage) |
| **Medium railguns** | 4 turreted installations (anti-ship capability) |
| **Sensor array** | Long-range gravitational wave sensors (fold wake detection at 5 ly) |
| **Foldstream interdiction** | 1 Mark-II interdiction generator (2 AU radius) |
| **Security complement** | 120 Joint Security Force personnel |

5.2.1 The interdiction generator is the station's primary strategic defense. Any hostile vessel approaching within 2 AU is unable to initiate a fold sequence for escape. The generator consumes 0.5 grams of exotic matter per hour of operation — a significant expense that limits its use to confirmed threat situations only.

---

## 6. Key Facilities

### 6.1 The Departure Lounge

6.1.1 A large observation deck on the central hub's galactic-facing surface. Expedition crews gather here before departure to watch their ships being prepared for launch. The Departure Lounge has become a symbolic space — the last place crews stand before crossing into the unknown.

6.1.2 The Departure Lounge includes a memorial wall listing every exploration vessel that has departed Threshold, with the date of departure and status (returned / in transit / lost).

### 6.2 The Map Room

6.2.1 A dedicated holographic display facility showing all known star systems within 5,000 lightyears. The display is updated in real time as expeditions report discoveries via QEC. The Map Room serves both as an operational planning center and a public viewing space — any station resident can visit and see the boundaries of human knowledge expanding.

### 6.3 Medical Center

6.3.1 A full hospital facility with 200 beds, 4 surgical suites, and specialized treatment capabilities for:
- Fold sickness management (Lindqvist Protocol administration and post-transit monitoring)
- Radiation exposure treatment (for crews returning from Crucible resupply missions)
- Deep space psychological support (extended isolation counseling)
- Emergency trauma care

### 6.4 Supply and Logistics

6.4.1 Threshold Station maintains a 180-day supply reserve for the full permanent crew — sufficient to survive 6 months without resupply. Resupply vessels from inner human space arrive approximately every 30 days.

6.4.2 The supply chain is Threshold's greatest vulnerability. A disruption in fold transit (exotic matter shortage, Crucible accident, political crisis) would leave the station isolated. Contingency plans include rationing protocols and emergency recall of all deployed expedition vessels.

---

## 7. Construction Plan

### 7.1 Modular Construction

7.1.1 Threshold Station is constructed using modular sections fabricated at Caledonia's Foundry orbital yards and transported to the assembly site by Mark-III transport vessels. Each module is self-contained (pressure hull, basic life support, power coupling) and designed for zero-gravity assembly.

### 7.2 Timeline

| Phase | Duration | Activity |
|---|---|---|
| Module fabrication (Caledonia) | 24 months | Construct 48 ring modules, 6 spoke modules, hub section |
| Phase 1 transport | 6 months | Transport hub and first ring quarter to site |
| Phase 1 assembly | 4 months | Assemble hub and first ring quarter; activate life support |
| Phase 2 transport and assembly | 12 months | Transport and assemble remaining ring sections |
| Phase 3 fitting out | 8 months | Install operational systems, QEC arrays, defense systems |
| Commissioning | 4 months | System testing, crew embarkation, operational certification |

7.2.1 Total construction timeline: approximately 58 months from first module fabrication to operational status.

7.2.2 Estimated completion: mid-2358 STC.

### 7.3 Cost

7.3.1 Total estimated cost: 85 billion credits.

| Contributor | Share | Amount |
|---|---|---|
| TFA | 40% | 34 billion credits |
| Colonial Compact | 35% | 29.75 billion credits |
| ORS | 25% | 21.25 billion credits |

7.3.2 The cost-sharing formula reflects the Nova Brasilia Accords' principle of proportional contribution based on economic capacity and strategic benefit.

---

## 8. Operational Doctrine

### 8.1 Mission Support

8.1.1 Threshold Station's primary mission is to support deep galactic exploration. All station operations are subordinate to this goal. The station commander has authority to prioritize expedition support over routine operations.

8.1.2 Standard expedition support cycle:
1. Expedition vessel arrives at Threshold (Mark-III fold from inner space, ~2 days)
2. Crew rotation, resupply, exotic matter refueling (3–7 days)
3. Mission planning and final briefing in the Map Room
4. Departure from external pylon berth
5. QEC reporting at designated intervals during expedition
6. Return to Threshold for debrief and crew recovery

### 8.2 Command Structure

8.2.1 Threshold Station is commanded by a rotating Joint Command team — one flag officer from each of the three factions (TFA, Compact, ORS) serving concurrent 2-year tours. The station commander rotates between factions every 8 months.

8.2.2 This shared command structure reflects the Nova Brasilia Accords' insistence that deep galactic exploration is a joint human enterprise, not the province of any single faction.

---

## 9. Risks and Mitigations

| Risk | Severity | Mitigation |
|---|---|---|
| Supply chain disruption | Critical | 180-day reserve; emergency rationing protocol; multiple resupply routes |
| QEC failure | High | Dual QEC pairs; emergency fold-courier protocol (crewed vessel carries physical message) |
| Exotic matter containment failure | Catastrophic | 4 independent storage vaults; post-2215 spacing standards; blast isolation |
| Political disruption of joint command | High | Nova Brasilia Accords mandate; 3-faction veto structure; mediation protocol |
| Unknown deep space hazard | Unknown | Comprehensive sensor array; interdiction capability; evacuation protocol |

---

## 10. Strategic Significance

10.1 Threshold Station transforms deep galactic exploration from an intermittent, expedition-based activity into a sustained operational capability. Without Threshold, every deep galactic mission would stage from inner human space — adding days to transit times and consuming additional exotic matter on the approach leg.

10.2 The station's position, 200 lightyears toward the galactic core, places it within reach of 5 of the 7 Builder Coordinate systems. As the investigation of the Erebus-7 artifacts and the Horizon Signal intensifies, Threshold Station will become the most strategically important installation in human space.

10.3 Threshold Station is more than infrastructure. It is a statement of intent: humanity is not retreating from the unknown. We are building a door.

---

*End of Document JED-SAB-0352*
