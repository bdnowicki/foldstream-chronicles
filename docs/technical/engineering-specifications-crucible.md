---
title: "The Crucible: Exotic Matter Harvesting Facility Technical Manual"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "01 December 2200 STC"
author_in_universe: "Nexus Corporate Consortium, Engineering Division"
word_count_target: 2000
classification: "RESTRICTED"
cross_references:
  - technical/exotic-matter-handling.md
  - technical/incident-report-crucible-breach-2215.md
  - technical/power-systems-fusion-reactors.md
---

# The Crucible: Exotic Matter Harvesting Facility Technical Manual

**Publication Reference:** NCC-ENG-0200
**Distribution:** RESTRICTED — Crucible Station Personnel and TFA Oversight Officers
**Prepared by:** Nexus Corporate Consortium, Engineering Division
**Effective Date:** 01 December 2200 STC (Revision 3, updated 15 June 2260 STC)

---

## 1. Facility Overview

### 1.1 Purpose

1.1.1 A Crucible station is a purpose-built orbital facility for harvesting exotic matter from millisecond pulsar magnetospheres. The Crucible stations are the sole source of exotic matter for human civilization — the fuel that makes foldstream travel possible. Without them, interstellar civilization ceases.

### 1.2 Operational Stations (as of 2260 STC)

| Station | Pulsar | Distance from Sol | Established | Production (g/year) | Operator |
|---|---|---|---|---|---|
| Crucible-I | PSR J0437-4715 | 509 ly | 2177 | 85 | Nexus/TFA joint |
| Crucible-II | PSR B0943+10 | 630 ly | 2208 | 110 | Nexus/TFA joint |
| Crucible-III | PSR J1012+5307 | 840 ly | 2265 | 95 (projected) | Nexus/TFA joint |
| Crucible-IV | PSR B1937+21 | 11,500 ly | 2290 (planned) | — | Nexus (planned) |

### 1.3 General Specifications (Crucible-I Standard Design)

| Parameter | Value |
|---|---|
| **Configuration** | Dual-ring (inner/outer) with central hub |
| **Outer ring diameter** | 800 meters |
| **Inner ring diameter** | 400 meters |
| **Total mass** | Approximately 280,000 tonnes |
| **Crew complement** | 450 (90-day rotations) |
| **Gravity** | 0.6g (rotational, inner ring) |
| **Orbital distance from pulsar** | 0.8–1.2 AU (varies by pulsar characteristics) |

---

## 2. Station Architecture

### 2.1 Outer Ring

2.1.1 The outer ring houses all harvesting operations — the equipment and facilities that directly interface with the pulsar magnetosphere:

- **Harvesting bays (12):** Each bay contains docking, maintenance, and refueling facilities for 1 collector vessel. Total collector vessel capacity: 12 per station.
- **SMLC primary storage:** Exotic matter collected during harvest runs is stored in SMLC units in the outer ring storage annex. Maximum capacity: 20 grams across 10 SMLC-II units.
- **Collector vessel maintenance:** Repair and overhaul facilities for the heavily stressed collector vessels.
- **External sensor array:** Magnetospheric monitoring instruments that track storm activity and guide harvest run planning.

> **POST-2215 REVISION:** Following the Crucible-I disaster, SMLC units in the outer ring are now stored at minimum 10-meter separation and in individual blast-resistant enclosures. Outer ring shielding has been upgraded to Category 5 storm tolerance.

### 2.2 Inner Ring

2.2.1 The inner ring is the crew living and support area:

- **Crew quarters:** Accommodations for 450 personnel in rotating 90-day shifts.
- **Medical bay:** Full surgical capability plus specialized radiation treatment facilities.
- **Mess and recreation:** Dining facilities, gymnasium, recreation rooms. The quality of crew amenities is a Nexus recruitment tool — Crucible work is dangerous enough that good food and comfortable quarters are considered essential.
- **SMLC secondary storage:** A backup exotic matter storage facility, independently shielded and powered, holding a reserve of up to 5 grams.
- **Command center:** Station operations, communications, and security.

### 2.3 Central Hub

2.3.1 The non-rotating central hub provides:

- **Docking for transport vessels:** 4 berths for Mark-II transport vessels that carry exotic matter back to human space.
- **Zero-g cargo transfer:** Efficient handling of SMLC units between the station and transport vessels.
- **QEC terminal:** Each Crucible station maintains a paired QEC array connected to Luna Fleet Command for real-time operational reporting.

---

## 3. Harvesting Operations

### 3.1 Collector Vessels

3.1.1 Collector vessels are the workhorses of the Crucible operation — small, heavily shielded craft that enter the pulsar magnetosphere to scoop exotic matter.

| Parameter | Value |
|---|---|
| **Length** | 28 meters |
| **Mass** | 1,200 tonnes (loaded) |
| **Crew** | 2 (pilot + scooping operator) |
| **Shielding** | 6-layer radiation shielding (ceramic-metallic composite) |
| **Magnetic scooping array** | 4 extendable magnetic field projectors |
| **Onboard SMLC** | 1x SMLC-II unit (capacity: 0.5 grams) |
| **Maximum magnetosphere endurance** | 8 hours |
| **Operational cycle** | 1 harvest run per 48 hours |

### 3.2 Harvest Run Profile

3.2.1 A standard harvest run follows the procedure detailed in TFA-SM-0180. [See: technical/exotic-matter-handling.md]

3.2.2 Typical yield per run: 0.03–0.05 grams. Yield varies based on magnetospheric conditions, collector operator skill, and the specific region of the magnetosphere being harvested.

3.2.3 Each station operates 8–10 collector vessels simultaneously, with the remaining 2–4 vessels in maintenance. At maximum operational tempo, a station conducts approximately 5 harvest runs per day (staggered across vessels), yielding approximately 0.15–0.25 grams per day.

### 3.3 Storm Management

3.3.1 Magnetospheric storms are the primary operational hazard. The station's external sensor array continuously monitors magnetic field flux density and particle radiation levels, providing storm forecasts with the following capabilities:

| Storm Category | Forecast Lead Time | Station Response |
|---|---|---|
| Category 1–2 | 4–6 hours | Recall collector vessels; secure outer ring |
| Category 3 | 2–4 hours | Full outer ring evacuation; inner ring lockdown |
| Category 4 | 1–2 hours | Full station lockdown; all personnel to inner ring |
| Category 5 | 30–90 minutes | Full station lockdown; prepare for structural damage |

> **POST-2215 REVISION:** Advanced magnetospheric monitoring arrays deployed at Crucible-II and retrofitted to Crucible-I provide 3-hour minimum forecast lead time for Category 4 storms and 90-minute minimum for Category 5. The 30-minute warning that contributed to the 2215 disaster is no longer acceptable.

---

## 4. Shielding Systems

### 4.1 Radiation Shielding

4.1.1 Crucible stations operate in one of the most hostile radiation environments accessible to human technology. The shielding system is multi-layered:

| Layer | Material | Function |
|---|---|---|
| 1 (outer) | Ceramic-metallic composite | Primary radiation absorption |
| 2 | Lead-tungsten alloy | Gamma ray attenuation |
| 3 | Polyethylene-boron composite | Neutron moderation |
| 4 | Magnetic field barrier | Charged particle deflection |
| 5 | Water jacket (0.5m thick) | Secondary neutron and gamma absorption |
| 6 (inner) | Standard hull plating | Structural integrity and final barrier |

4.1.2 Total shielding reduces radiation exposure inside the inner ring to approximately 2x Earth background — safe for 90-day rotations. The outer ring receives approximately 10x Earth background during normal conditions, increasing dramatically during storms.

### 4.2 Storm Shielding

4.2.1 During magnetospheric storms, the station's magnetic field barrier (Layer 4) is reinforced by dedicated electromagnetic generators that increase the field strength by up to 500%. This reinforcement is power-intensive and cannot be sustained indefinitely — maximum duration at full storm reinforcement: 6 hours.

---

## 5. Power Systems

5.1 Each Crucible station is powered by 2 high-output fusion reactors (Baltic Energy Group Model CR-400).

| Parameter | Value (per reactor) |
|---|---|
| **Output** | 1.8 gigawatts thermal; 720 megawatts electrical |
| **Total station electrical output** | 1.44 gigawatts (2 reactors) |
| **Storm reinforcement power draw** | 1.1 gigawatts (both reactors at maximum) |

5.2 During storm reinforcement, the station's power system operates near maximum capacity. If a reactor fails during a storm, the remaining single reactor cannot sustain both storm shielding and full station operations simultaneously. In this scenario, non-essential systems are shed to prioritize shielding and life support.

---

## 6. Personnel

### 6.1 Rotation Schedule

6.1.1 All Crucible station personnel serve 90-day rotations. This limit is imposed by cumulative radiation exposure standards. At the end of each 90-day rotation, the entire crew is replaced by a fresh rotation arriving on a dedicated transport vessel.

### 6.2 Compensation

6.2.1 Crucible station workers are among the highest-paid employees in human civilization. Base compensation for a 90-day rotation is approximately 500,000 credits — more than most colonial residents earn in 5 years. Hazard bonuses, life insurance, and post-rotation medical care are provided by Nexus.

### 6.3 Fatality Rate

6.3.1 The worker fatality rate at Crucible stations is approximately 1.2% per year — the highest occupational mortality rate in human civilization. The majority of fatalities are collector vessel crew lost during magnetospheric storm events. Since 2177, 89 workers have died at Crucible stations (as of 2260).

### 6.4 Culture

6.4.1 Crucible workers are a distinct subculture — fatalistic, close-knit, darkly humorous. The station mess has a tradition of toasting absent colleagues at every meal. The average worker serves 3 rotations (270 days total) before requesting transfer. Workers who serve 5 or more rotations — "lifers" — are regarded with a mix of respect and concern.

---

## 7. Strategic Considerations

7.1 The Crucible stations represent the most strategically significant infrastructure in human civilization. If all stations were destroyed, humanity's exotic matter reserve (approximately 1,800 grams as of 2260) would sustain foldstream operations for approximately 3 years before exhaustion. After that, interstellar travel ceases. Colonies beyond QEC range lose all contact with each other. Human civilization fragments into isolated stellar systems.

7.2 This vulnerability is the primary argument for the diversification of exotic matter sources — building more Crucible stations, at more pulsars, with wider geographical distribution. The construction of Crucible-III (2265) and the planned Crucible-IV and beyond reflect this imperative.

7.3 The stations' joint TFA-Nexus governance structure reflects the political reality that neither the TFA alone nor Nexus alone can afford to build and operate these facilities. The TFA provides military protection and regulatory oversight; Nexus provides capital, engineering expertise, and operational management. The arrangement is symbiotic and, by most accounts, functional — if occasionally tense.

---

*This manual is maintained by the Nexus Corporate Consortium Engineering Division, in coordination with the TFA Exotic Matter Division.*

*End of Document NCC-ENG-0200*
