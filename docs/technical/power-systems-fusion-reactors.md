---
title: "Fusion Reactor Systems for Interstellar Vessels: Technical Reference"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "01 July 2165 STC"
author_in_universe: "Baltic Energy Group, in cooperation with TFA Engineering Corps"
word_count_target: 2000
classification: "PUBLIC"
cross_references:
  - technical/mark-i-operations-manual.md
  - technical/mark-ii-operations-manual.md
  - technical/mark-iii-technical-brief.md
  - technical/damage-control-manual.md
  - technical/engineering-specifications-helix-station.md
  - technical/engineering-specifications-crucible.md
---

# Fusion Reactor Systems for Interstellar Vessels: Technical Reference

**Publication Reference:** BEG-TR-0165
**Distribution:** PUBLIC — Unrestricted
**Prepared by:** Baltic Energy Group, Power Systems Division, in cooperation with TFA Engineering Corps
**Effective Date:** 01 July 2165 STC (Revision 5, updated 01 January 2356 STC)

---

## 1. Introduction

### 1.1 Role of Fusion Power

1.1.1 Fusion reactors are the standard power source for all foldstream-capable vessels, major space stations, and most established colonies. Clean, efficient, and well-understood, fusion power provides the energy that sustains every aspect of human civilization beyond Earth's solar power grid.

1.1.2 A foldstream vessel's fusion reactor serves three critical functions:

1. **Foldstream Engine power:** The SMLC containment system, lattice projectors, and exotic matter feed system all require continuous, high-output electrical power. Without the reactor, the engine cannot operate.
2. **Ship systems:** Life support, gravity generation, communications, navigation, weapons, and all other shipboard systems draw power from the reactor.
3. **SMLC containment backup:** The reactor is the primary power source for exotic matter containment. If the reactor fails, backup systems engage — but the reactor is the first line of defense against containment breach.

### 1.2 History

1.2.1 Practical fusion power was first achieved on Earth in 2041 (ITER-2 facility, Cadarache, France). By the time of the first foldstream vessels in the 2110s, fusion reactor technology was mature, reliable, and miniaturized to the point where a reactor capable of powering a small city could fit within a vessel hull.

1.2.2 Baltic Energy Group, one of the five founding corporations of the Nexus Corporate Consortium, has been the primary manufacturer of ship-rated fusion reactors since 2108.

---

## 2. Reactor Types

### 2.1 Ship-Rated Reactors

| Model | Output (Electrical) | Mass | Fuel Consumption | Application |
|---|---|---|---|---|
| **BEG-SR-100** | 120 MW | 80 tonnes | 1.5 kg D-T / year | Scouts, explorers, small vessels |
| **BEG-SR-200** | 300 MW | 140 tonnes | 3.8 kg D-T / year | Frigates, corvettes, transports |
| **BEG-SR-400** | 600 MW | 220 tonnes | 7.5 kg D-T / year | Cruisers, large vessels |
| **BEG-SR-600** | 900 MW | 310 tonnes | 11.2 kg D-T / year | Capital ships, expedition vessels |

### 2.2 Station-Rated Reactors

| Model | Output (Electrical) | Mass | Application |
|---|---|---|---|
| **BEG-ST-400** | 960 MW | 450 tonnes | Major stations (Helix Station uses 4x) |
| **BEG-CR-400** | 720 MW | 380 tonnes | Crucible stations (2x per station) |

### 2.3 Colonial Reactors

| Model | Output (Electrical) | Mass | Application |
|---|---|---|---|
| **BEG-COL-50** | 50 MW | 35 tonnes | Small colony settlement |
| **BEG-COL-200** | 200 MW | 90 tonnes | Major colony infrastructure |

---

## 3. Principle of Operation

### 3.1 Deuterium-Tritium Fusion

3.1.1 All Baltic Energy Group reactors use **deuterium-tritium (D-T) fusion** — the most efficient fusion reaction achievable with current technology. Deuterium (hydrogen-2) and tritium (hydrogen-3) nuclei are heated to approximately 150 million Kelvin, at which point they fuse to produce helium-4, a neutron, and 17.6 MeV of energy per reaction.

3.1.2 The reaction takes place within a **magnetic confinement chamber** — a toroidal vessel in which powerful magnetic fields contain the superheated plasma, preventing it from contacting the chamber walls.

```
  FUSION REACTOR — SIMPLIFIED CROSS-SECTION

  +--------------------------------------------+
  |                                            |
  |    Magnetic      +----------+     Thermal  |
  |    Confinement   | PLASMA   |     Blanket  |
  |    Coils         | (150M K) |     (lithium)|
  |    (supercon.)   |          |              |
  |         |        | D + T -> |       |      |
  |    +----+        | He + n   |  +----+      |
  |    |    |        +----------+  |    |      |
  |    |    +---magnetic field-----+    |      |
  |    |                                |      |
  |    +-------- power output ----------+      |
  |              (heat -> steam -> turbine)     |
  |                                            |
  +--------------------------------------------+
```

### 3.2 Power Conversion

3.2.1 The fusion reaction produces energy in two forms:

1. **Kinetic energy of the helium-4 nucleus:** Captured by the magnetic confinement system and transferred to the plasma, sustaining the reaction temperature.
2. **Kinetic energy of the neutron:** Neutrons escape the magnetic confinement and are absorbed by the **lithium blanket** surrounding the confinement chamber. The blanket captures the neutron energy as heat and, as a secondary benefit, breeds tritium from lithium for fuel recycling.

3.2.2 Heat from the lithium blanket is transferred via liquid metal coolant loops to steam generators, which drive turbines for electrical power production. Overall thermal-to-electrical conversion efficiency: approximately 40%.

### 3.3 Fuel

3.3.1 Deuterium is abundant — it constitutes approximately 0.015% of all hydrogen in the universe. Water from any source (Earth oceans, colonial aquifers, ice deposits) can provide deuterium through electrolysis and isotope separation.

3.3.2 Tritium is rarer and radioactive (half-life: 12.3 years). The lithium blanket breeds tritium from neutron capture, making the reactor largely self-sustaining once started. Initial tritium loads are manufactured at dedicated facilities on Earth and transported to vessels and stations.

3.3.3 Fuel consumption is remarkably low. A BEG-SR-400 reactor (600 MW output, suitable for a Bulwark-class cruiser) consumes approximately 7.5 kg of deuterium-tritium per year — a quantity that fits in a single fuel canister. Vessels carry fuel for 5–10 years of operation.

---

## 4. Ship Integration

### 4.1 Installation

4.1.1 Ship-rated fusion reactors are installed in the vessel's engineering section, typically forward of the Foldstream Engine assembly. The reactor is mounted on vibration-dampening cradles and connected to the vessel's power distribution bus through redundant power coupling interfaces.

4.1.2 Minimum safe separation between the reactor and the SMLC containment system: 15 meters. This distance ensures that a reactor containment failure (which releases superheated plasma and radiation, not an exotic matter annihilation event) does not directly damage the SMLC system.

### 4.2 Power Distribution

4.2.1 The reactor feeds power to the vessel's main power bus, from which it is distributed to all shipboard systems. Priority allocation during normal operations:

| Priority | System | Typical Allocation |
|---|---|---|
| 1 (Critical) | SMLC containment | 5–8% of output (continuous) |
| 2 (Critical) | Life support | 3–5% |
| 3 (High) | Foldstream Engine (during fold transit) | 40–60% |
| 4 (High) | Navigation and sensors | 2–3% |
| 5 (Medium) | Weapons systems (when active) | 10–30% |
| 6 (Medium) | Communications (including QEC) | 1% |
| 7 (Low) | Crew amenities (lighting, heating, cooking) | 5–10% |
| 8 (Lowest) | Non-essential systems | Remainder |

4.2.2 During fold transit, the Foldstream Engine draws 40–60% of reactor output. During combat, weapons systems (particularly plasma lances and interdiction generators) can consume 30% or more. Simultaneous fold transit and weapons operation is not possible on most vessel classes — the reactor cannot sustain both loads.

### 4.3 Redundancy

4.3.1 Most military vessels carry dual reactors (primary and backup). If the primary reactor fails, the backup activates within 1 second. During the switchover, the SMLC containment system draws from emergency batteries.

4.3.2 Civilian vessels typically carry a single reactor with a backup generator (lower output, sufficient for life support and SMLC containment only — not sufficient for fold transit or weapons).

---

## 5. Reactor Safety

### 5.1 Failure Modes

| Failure Mode | Cause | Consequence | Response |
|---|---|---|---|
| **Plasma containment loss** | Magnetic coil failure | Plasma contacts chamber wall; rapid cooling; reactor shutdown | Automatic shutdown; no explosion risk (plasma cools instantly on contact with wall material) |
| **Coolant leak** | Liquid metal coolant system breach | Loss of heat removal; reactor overheats | Automatic shutdown; seal coolant breach; monitor for secondary damage |
| **Power output loss** | Turbine or generator failure | No electrical output despite ongoing fusion | Automatic shutdown; switch to backup reactor or batteries |
| **Fuel feed interruption** | Fuel injection system malfunction | Fusion reaction ceases within seconds | Automatic shutdown; diagnose feed system; restart when repaired |

5.1.1 Fusion reactors are inherently safe in the sense that failure modes result in reactor shutdown, not explosion. Unlike fission reactors, a fusion reactor cannot "melt down" — if containment is lost, the plasma cools within milliseconds and the fusion reaction ceases. There is no chain reaction to control, no critical mass to manage, and no risk of nuclear explosion.

5.1.2 The primary safety concern is not the reactor itself but the systems that depend on it — particularly SMLC containment. A reactor failure during fold transit requires immediate action to ensure SMLC containment remains powered. [See: technical/damage-control-manual.md]

### 5.2 Radiation

5.2.1 Operating fusion reactors produce neutron radiation that is absorbed by the lithium blanket. Under normal conditions, radiation levels outside the reactor shielding are below background. Crew may work in the engineering section during normal reactor operation without radiation risk.

5.2.2 During a plasma containment loss event, a brief burst of neutron and gamma radiation is released. The reactor's biological shielding (0.5 meters of boron-polyethylene composite) attenuates this to safe levels at 5 meters from the reactor. Engineering personnel within 5 meters during a containment loss should undergo radiation exposure assessment.

---

## 6. Exotic Matter Micro-Reactors

### 6.1 Overview

6.1.1 An experimental power technology available only on the latest Mark-III vessels and major stations, exotic matter micro-reactors use trace amounts of exotic matter to generate power through controlled, extremely low-rate annihilation.

6.1.2 Exotic matter micro-reactors are not a replacement for fusion reactors. They serve as supplemental power sources for specific high-demand applications — particularly the RMLC harmonic stabilizers on the Mark-III engine, which require extremely stable, low-noise power that fusion reactors (with their turbine-based conversion) cannot provide.

### 6.2 Specifications

| Parameter | Value |
|---|---|
| **Output** | 50 MW (maximum) |
| **Exotic matter consumption** | 0.001 grams per year |
| **Applications** | RMLC harmonic stabilizer power; precision instrument power |
| **Availability** | Mark-III vessels, Threshold Station, selected research facilities |

6.2.1 At 0.001 grams per year, the exotic matter consumption is trivial compared to engine operation. However, any additional demand on exotic matter supply is politically sensitive, and the micro-reactor program has been criticized by the Free Fold Movement as an unnecessary luxury that consumes a scarce resource.

---

## 7. Fuel Supply and Logistics

7.1 Deuterium is sourced from water — available on Earth, most colonies, and as ice on many uninhabited bodies. Deuterium extraction facilities operate on every colony with a water supply.

7.2 Tritium is manufactured at 3 dedicated facilities: Earth (Geneva), Nova Brasilia, and Caledonia. Tritium is transported in sealed, shielded containers (it is mildly radioactive) and has a shelf life limited by its 12.3-year half-life. Long-stored tritium must be replenished.

7.3 Fuel resupply for vessels is performed at any major port with deuterium and tritium stores. Typical fuel load: 5–10 years of operation per fill. Fuel resupply is a routine logistics operation — unlike exotic matter, fusion fuel is neither scarce nor dangerous to handle in the quantities required.

---

*This reference is maintained by Baltic Energy Group, Power Systems Division, in cooperation with the TFA Engineering Corps. Baltic Energy Group is a founding member of the Nexus Corporate Consortium.*

*End of Document BEG-TR-0165*
