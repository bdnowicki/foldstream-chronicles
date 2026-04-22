---
title: "Damage Control Manual for Foldstream-Capable Vessels"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "01 June 2175 STC"
author_in_universe: "TFA Fleet Safety and Damage Control Division"
word_count_target: 2000
classification: "RESTRICTED"
cross_references:
  - technical/mark-i-operations-manual.md
  - technical/mark-ii-operations-manual.md
  - technical/exotic-matter-handling.md
  - technical/safety-bulletin-fold-envelope-collapse.md
  - technical/safety-bulletin-exotic-matter-contamination.md
---

# Damage Control Manual for Foldstream-Capable Vessels

**Publication Reference:** TFA-DC-0175
**Distribution:** RESTRICTED — All Foldstream Vessel Crew
**Prepared by:** TFA Fleet Safety and Damage Control Division, Luna Fleet Command
**Effective Date:** 01 June 2175 STC (Revision 4, updated 15 August 2258 STC)

---

## 1. Scope

1.1 This manual covers damage control procedures specific to foldstream-capable vessels. Standard naval damage control procedures (hull breach response, fire suppression, decompression management) are assumed as prerequisite knowledge. This manual addresses the unique hazards that foldstream technology introduces.

---

## 2. Damage Control Organization

### 2.1 Damage Control Stations

2.1.1 All foldstream vessels maintain the following damage control stations:

| Station | Location | Responsibility |
|---|---|---|
| **DC Central** | Bridge or adjacent compartment | Overall coordination; damage assessment; communication |
| **DC Engineering** | Main engineering | Engine and reactor damage; containment monitoring; SMLC integrity |
| **DC Forward** | Forward hull section | Forward compartment breaches; sensor array damage; weapons systems |
| **DC Aft** | Aft hull section | Engine compartment breaches; hull structural integrity; jettison readiness |
| **DC Medical** | Medical bay | Casualty treatment; decontamination; exotic matter exposure assessment |

### 2.2 Damage Control Teams

2.2.1 Minimum damage control team strength for foldstream vessels:

| Vessel Class | DC Teams | Personnel per Team |
|---|---|---|
| Scout / Explorer (< 100m) | 2 | 3 |
| Frigate / Corvette (100–200m) | 4 | 4 |
| Cruiser / Transport (200–350m) | 6 | 5 |
| Capital / Expedition (> 350m) | 8 | 6 |

---

## 3. Foldstream-Specific Hazards

### 3.1 Hazard: Exotic Matter Containment Breach

**Severity: CATASTROPHIC**

3.1.1 A breach of the SMLC containment system releases exotic matter, which annihilates on contact with normal matter. Energy release: approximately 0.5 kilotons per gram.

3.1.2 Response priority: **Engine jettison if possible; evacuation of aft section if not.** There is no damage control response to an active containment breach — the energy release is too rapid and too powerful. If the engine has not been jettisoned and a breach occurs, the aft section of the vessel will be destroyed. Damage control efforts must focus on protecting the forward hull and saving as many crew as possible.

3.1.3 Post-breach (if vessel survives): Seal all breached compartments. Check for exotic matter contamination in adjacent areas. [See: technical/safety-bulletin-exotic-matter-contamination.md]

### 3.2 Hazard: Fold Envelope Collapse

**Severity: CRITICAL to CATASTROPHIC**

3.2.1 Asymmetric fold envelope collapse subjects the vessel to extreme structural stress — uneven spacetime distortions that can twist, compress, or fracture the hull.

3.2.2 Response: Damage control teams cannot act during the collapse itself (duration: < 2 seconds). After collapse, the immediate priorities are:
1. Stabilize the vessel (attitude control)
2. Assess hull integrity — expect multiple breaches
3. Seal breaches and establish atmosphere in habitable sections
4. Account for all personnel
5. Assess propulsion and communication status

3.2.3 Vessels that survive envelope collapse typically have extensive structural damage. Do not assume any compartment is safe until it has been physically inspected.

### 3.3 Hazard: Hull Breach During Fold Transit

**Severity: MODERATE to CRITICAL**

3.3.1 A hull breach during fold transit (from micro-debris impact, internal explosion, or structural failure) does not directly interact with the fold envelope — the envelope surrounds the vessel at a distance, and the vessel's interior is normal space. However, the standard decompression hazard applies.

3.3.2 During fold transit, rescue from external sources is impossible. The vessel must seal its own breaches. Damage control teams must be prepared to operate without external assistance for the duration of the transit plus the time required for rescue to arrive after fold termination.

### 3.4 Hazard: Engine Compartment Fire

**Severity: HIGH**

3.4.1 Fire in the engine compartment is hazardous not because of the fire itself (standard suppression applies) but because of the risk to SMLC containment. The SMLC system's magnetic fields are powered by electrical systems that can be disrupted by fire damage. If fire threatens the SMLC power supply, containment failure may follow.

3.4.2 Response:
1. Activate compartment fire suppression (halon or CO2 flood)
2. If fire is not controlled within 60 seconds, evacuate the engine compartment
3. Monitor SMLC containment integrity continuously
4. If containment variance exceeds alarm threshold due to fire damage, execute emergency fold termination (if in transit) and prepare for engine jettison
5. Do not re-enter the engine compartment until fire is confirmed extinguished and atmosphere is safe

### 3.5 Hazard: Reactor Failure

**Severity: HIGH**

3.5.1 Loss of reactor power during fold transit is a critical event. The SMLC containment system has triple-redundant power (primary reactor, backup generator, emergency batteries). If the primary reactor fails:

1. Backup generator activates automatically (< 1 second switchover)
2. If backup fails, emergency batteries activate (168-hour endurance)
3. If in fold transit, execute emergency fold termination immediately — do not wait for reactor repair
4. In normal space, the vessel has 168 hours of battery power for SMLC containment. Repair the reactor or arrange for external power/towing within this window

> **WARNING:** If all three SMLC power sources fail, containment breach is certain. Time from total power loss to containment failure: approximately 0.3 seconds (SMLC-II), 0.2 seconds (SMLC-III). This is not survivable at the engine location. If triple power failure is imminent, execute engine jettison.

---

## 4. Damage Control Procedures by Scenario

### 4.1 Combat Damage (Railgun Impact)

4.1.1 A medium railgun projectile (5 kg at 0.02c) penetrating the hull will:
- Create an entry hole approximately 30 cm diameter
- Create spallation damage (interior fragments) in a cone behind the entry point
- Potentially create an exit hole if the projectile retains sufficient energy
- Cause immediate decompression in the affected compartment

4.1.2 Response:
1. Seal the compartment (automatic bulkhead closure or manual)
2. Apply emergency hull patches to entry and exit holes
3. Assess for casualties (spallation injuries are severe — high-velocity metal fragments)
4. Check adjacent compartments for secondary damage
5. Restore atmosphere after patching

### 4.2 Combat Damage (Plasma Lance Strike)

4.2.1 A plasma lance strike will:
- Melt through hull armor in the strike zone (up to 40 cm penetration)
- Superheated metal vapor will fill the affected compartment
- Fire is likely from ignited interior materials
- Decompression through the melted hull section

4.2.2 Response:
1. Evacuate the affected compartment immediately — metal vapor is instantly lethal if inhaled
2. Seal the compartment
3. Allow the compartment to depressurize (this will extinguish the fire)
4. After temperature drops (> 30 minutes), assess structural damage
5. Apply reinforced hull patches to the melted section

### 4.3 Combat Damage (Fold Torpedo Impact)

4.3.1 A fold torpedo detonation (0.1 grams exotic matter, approximately 50 tonnes TNT equivalent) at close range is likely to be fatal to the vessel. Damage control response is relevant only if the torpedo detonates at the outer edge of its accuracy envelope (50+ meters from the hull) or if the torpedo's fold sequence partially fails.

4.3.2 Response:
- Near-miss (50–200 meters): Blast damage to hull, multiple breaches, system failures. Standard mass-casualty damage control.
- Partial failure (torpedo folds but does not detonate fully): Exotic matter contamination hazard. Treat as a Level 3 contamination event.

---

## 5. Damage Control Equipment

### 5.1 Standard Kit (per DC Team)

| Item | Quantity | Purpose |
|---|---|---|
| Emergency hull patches (assorted) | 12 | Seal hull breaches up to 50 cm diameter |
| Magnetic sweep tool | 1 | Exotic matter contamination response |
| EMCD (contamination detector) | 1 | Contamination detection |
| Portable atmosphere analyzer | 1 | Assess compartment atmosphere safety |
| Emergency breathing apparatus | 6 | 30 minutes independent air per unit |
| Portable fire extinguisher (CO2) | 2 | Fire suppression |
| Structural reinforcement braces | 4 | Temporary structural support |
| Emergency lighting | 4 | Battery-powered illumination |
| First aid kit (trauma) | 1 | Immediate casualty care |
| Communication headset | 6 | DC team coordination |

### 5.2 Specialized Equipment (Vessel-Level)

| Item | Location | Purpose |
|---|---|---|
| Halon fire suppression system | All compartments | Automated fire suppression |
| Emergency bulkhead seals | All compartment boundaries | Automated or manual compartment isolation |
| SMLC containment monitor (portable) | DC Engineering | Remote containment monitoring if engineering console is destroyed |
| Radiation dosimeters | DC Medical | Personnel radiation exposure tracking |
| Full hazmat suits (4) | DC Medical | Exotic matter contamination response |

---

## 6. Training Requirements

6.1 All foldstream vessel crew must complete basic damage control training (40 hours) prior to assignment.

6.2 Damage control team members must complete advanced DC training (80 hours) and annual recertification (20 hours).

6.3 Monthly damage control drills are mandatory on all foldstream vessels. Drills must rotate through the scenarios described in Section 4, with at least one exotic matter containment scenario per quarter.

6.4 Commanding officers are responsible for ensuring that damage control readiness is maintained and that drill results are documented and reviewed.

---

*This manual is maintained by the TFA Fleet Safety and Damage Control Division, Luna Fleet Command.*

*End of Document TFA-DC-0175*
