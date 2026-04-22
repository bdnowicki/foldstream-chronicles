---
title: "Mark-I Foldstream Engine Prototype: Design Specification (TFA-DS-0115)"
type: technical
universe: "The Foldstream Epoch"
era: "Foundation Era"
date_in_universe: "01 March 2115 STC"
author_in_universe: "Engineer Marcus Webb, TFA Foldstream Development Program"
word_count_target: 2500
classification: "RESTRICTED"
cross_references:
  - technical/foldstream-theory-manual.md
  - technical/mark-i-operations-manual.md
  - technical/exotic-matter-handling.md
  - technical/incident-report-prometheus-2119.md
---

# Mark-I Foldstream Engine Prototype: Design Specification

**Publication Reference:** TFA-DS-0115
**Distribution:** RESTRICTED — Foldstream Development Program Personnel Only
**Prepared by:** Engineer Marcus Webb, Lead Designer, TFA Foldstream Development Program
**Date:** 01 March 2115 STC
**Location:** Foldstream Test Facility (FTF-1), Earth-Sun L2

---

## 1. Introduction

### 1.1 Background

1.1.1 This document specifies the design of the Mark-I Foldstream Engine — the first production-intent engine based on the Vasquez-Okafor Framework, incorporating the streaming modification I proposed in 2103. This design supersedes the experimental engines used aboard TFS *Horizon* (2109) and the ill-fated TFS *Endeavour* (2113), incorporating every lesson learned from both programs — particularly the Endeavour disaster.

1.1.2 TFS *Endeavour* was lost on 7 April 2113 when its SMLC-I containment system suffered a cascade failure during a test fold sequence. All 14 crew were killed. The investigation identified the SMLC-I's 3-layer magnetic lattice as fundamentally insufficient for sustained fold operations. The Mark-I design addresses this with the SMLC-II: a 5-layer system with substantially greater margin and redundancy.

### 1.2 Design Philosophy

1.1.1 The Mark-I is designed for **reliability above performance**. The Endeavour disaster taught us that the fold envelope is unforgiving — a containment failure during transit is almost certainly fatal. Every design decision in this specification prioritizes safety margin over speed, range, or efficiency. We can improve performance later. First, we must build an engine that brings its crew home alive.

---

## 2. Performance Requirements

### 2.1 Target Specifications

| Parameter | Requirement | Rationale |
|---|---|---|
| **Effective velocity** | 8c minimum (sustained cruise) | Sufficient for Proxima Centauri transit in ~21 days |
| **Maximum fold range** | 15 lightyears per fold sequence | Covers Sol-to-nearest-colony distances in 1–2 sequences |
| **Cooldown period** | 72 hours maximum | Conservative interval to ensure full lattice recalibration |
| **Exotic matter consumption** | <3.0 grams per lightyear | Must be sustainable given current Crucible-I production |
| **Minimum safe distance** | 0.5 AU from gravity wells | Conservative; allows for gravitational field model uncertainty |
| **Fold initiation time** | <5 minutes | Acceptable for non-combat operations |
| **Emergency jettison time** | <0.5 seconds | Must separate engine before containment breach propagates to hull |
| **Service life** | 50 years minimum | Must justify capital investment in vessel construction |

### 2.2 Design Constraints

2.2.1 The Mark-I must fit within a vessel hull of 12,000–50,000 tonnes displacement. It must share the vessel's reactor power (no dedicated engine reactor). It must be field-serviceable by a crew of 4 qualified engineers without specialized dry dock facilities for routine maintenance.

---

## 3. Containment System: SMLC-II

### 3.1 Design Rationale

3.1.1 The SMLC-I system that failed aboard *Endeavour* had 3 magnetic containment layers. Analysis of the failure showed that a single-layer variance event in layer 2 propagated to layers 1 and 3 within 0.8 seconds — faster than any human operator could respond. The 3-layer system had no margin for single-layer failure.

3.1.2 The SMLC-II addresses this with 5 layers, providing:

- **Double redundancy:** Any single layer can fail completely without breaching containment. The remaining 4 layers maintain exotic matter suspension.
- **Cascade resistance:** Adjacent layers are magnetically decoupled — a failure in one layer does not propagate to neighbors.
- **Response margin:** With 5 layers, the time from first-layer failure to potential containment breach is estimated at 45–120 seconds, depending on failure mode. This provides sufficient time for human intervention (emergency fold termination or jettison).

### 3.2 Layer Specifications

| Layer | Function | Field Strength | Redundancy Role |
|---|---|---|---|
| Layer 1 (outermost) | Primary confinement boundary | 12 Tesla | Can fail; layers 2–5 maintain containment |
| Layer 2 | Secondary confinement | 15 Tesla | Primary working layer during normal operations |
| Layer 3 | Tertiary confinement | 18 Tesla | Highest field strength; core containment |
| Layer 4 | Backup confinement | 15 Tesla | Mirrors layer 2; provides symmetric backup |
| Layer 5 (innermost) | Final barrier | 12 Tesla | Last line before exotic matter contacts annihilation chamber wall |

### 3.3 Magnetic Decoupling

3.3.1 Each layer's magnetic field is generated by an independent coil set with independent power supply. The coils are physically separated by 0.3-meter ceramic isolation gaps. This decoupling ensures that an electromagnetic transient (such as a coil short-circuit) in one layer does not induce failure in adjacent layers.

3.3.2 The ceramic isolation material is the same high-temperature ceramic used in reactor blanket applications — rated to 2,000 K and electromagnetically transparent.

---

## 4. Streaming Implementation

### 4.1 From Theory to Engineering

4.1.1 My 2103 paper described continuous metric streaming as a theoretical alternative to instantaneous folding. The Mark-I is the first engine to implement streaming in hardware. The key engineering challenges:

1. **Micro-fold generation rate:** The streaming modification requires generating thousands of micro-folds per second, each advancing the vessel a fraction of a lightyear. The lattice projectors must maintain geometric precision at this repetition rate.

2. **Exotic matter feed consistency:** The annihilation chamber must receive a continuous, precisely metered flow of exotic matter. Any interruption or pulse irregularity causes geometric jitter in the micro-folds, reducing effective velocity and increasing positional error.

3. **Thermal management:** Sustained streaming generates continuous waste heat in the lattice projectors. The Mark-I projectors are rated for 340 K maximum — exceeding this temperature causes magnetic field drift that degrades fold geometry.

### 4.2 Lattice Projector Array

4.2.1 The Mark-I uses 8 lattice projectors arranged in a cylindrical array around the annihilation chamber. Each projector shapes the magnetic field that channels annihilation energy into the specific geometry required for micro-fold generation.

4.2.2 Projector specifications:

| Parameter | Value |
|---|---|
| **Number of projectors** | 8 |
| **Configuration** | Cylindrical array (evenly spaced at 45-degree intervals) |
| **Maximum operating temperature** | 340 K |
| **Alignment tolerance** | 0.0005 radians |
| **Replacement interval** | 180 days (preventive) |
| **Replacement time** | 12 hours (field-serviceable) |

4.2.3 The 180-day preventive replacement interval is conservative. Testing indicates projector performance degrades measurably after approximately 250 days, but I have specified 180 days to ensure that degradation never approaches unsafe levels. We will revise this interval once operational data is available.

### 4.3 Exotic Matter Feed System

4.3.1 The feed system transfers exotic matter from the reserve tanks (4 tanks, each SMLC-II rated for 5 grams capacity) to the annihilation chamber through a sealed magnetic conduit. The feed rate is controlled by a precision injector that meters exotic matter at the rate required for the desired effective velocity.

4.3.2 Feed rate at 8c sustained cruise: approximately 0.018 grams per hour for a 10,000-tonne vessel. This translates to 2.3 grams per lightyear — well within the target consumption of <3.0 grams per lightyear.

---

## 5. Emergency Systems

### 5.1 Emergency Jettison

5.1.1 The Mark-I engine assembly is attached to the vessel hull by 8 explosive bolt assemblies. Upon activation, all 8 bolts fire simultaneously, separating the 340-tonne engine from the vessel in 0.3 seconds.

5.1.2 The jettison system is dual-key activated: the Chief Engineer's console and the bridge override panel must both be triggered within 2 seconds of each other. This prevents accidental jettison while ensuring that jettison can be executed from either location if one is compromised.

5.1.3 The explosive bolts are pyrotechnic devices — they require no electrical power to fire once the initiator is triggered. This ensures that jettison functions even during total power failure.

### 5.2 Containment Alarm Hierarchy

| Alarm Level | Condition | Action |
|---|---|---|
| **ADVISORY** | Single layer variance >0.001% | Monitor; log; no immediate action |
| **CAUTION** | Single layer variance >0.003% | Engineering assessment within 5 minutes; prepare for fold termination |
| **WARNING** | Single layer variance >0.005% OR two layers >0.003% | Immediate fold termination |
| **CRITICAL** | Any layer variance >0.01% OR three layers >0.003% | Immediate fold termination; prepare for jettison |
| **EMERGENCY** | Layer variance >0.05% OR containment breach indicators | **JETTISON** |

---

## 6. Engine Assembly Integration

### 6.1 Physical Specifications

| Parameter | Value |
|---|---|
| **Total assembly mass** | 340 tonnes |
| **Dimensions** | 18m length x 12m diameter (cylindrical) |
| **Mounting** | Aft hull section, centerline, 8x explosive bolt attachment |
| **Power coupling** | Single high-capacity power bus from main reactor |
| **Minimum reactor output for engine operation** | 94% of rated capacity |
| **Control interface** | Data bus to engineering console and bridge auxiliary panel |

### 6.2 Thermal Management

6.2.1 The engine assembly generates approximately 45 MW of waste heat during sustained fold transit. This heat is removed by a dedicated coolant loop (liquid lithium) that transfers thermal energy to the vessel's radiator array.

6.2.2 During the 72-hour cooldown period, residual heat in the lattice projectors and containment core dissipates passively. The first 6 hours of cooldown are thermal dissipation — no maintenance work may be performed on the engine during this period.

---

## 7. Testing and Certification Plan

### 7.1 Ground Testing

7.1.1 The prototype engine will undergo 12 months of ground testing at FTF-1 before installation in a test vessel. Ground tests include:

1. Containment integrity verification (all 5 SMLC-II layers)
2. Static annihilation tests (exotic matter feed without fold generation)
3. Micro-fold generation tests (low-power fold sequences in a test chamber)
4. Thermal endurance testing (sustained operation at rated output for 48 hours)
5. Emergency jettison simulation (explosive bolt test on a structural mockup)

### 7.2 Flight Testing

7.2.1 Following ground certification, the engine will be installed in TFS *Magellan* for flight testing. The flight test program comprises:

1. **Phase 1:** In-system fold tests (short-range folds within the Sol system, less than 0.1 lightyear)
2. **Phase 2:** Extended fold tests (multi-lightyear transits to nearby star systems)
3. **Phase 3:** Endurance testing (multi-sequence transits with 72-hour cooldowns)
4. **Phase 4:** Operational certification (full mission profile: Sol to Alpha Centauri and return)

7.2.2 Estimated timeline: ground testing completion by mid-2116; flight testing 2117–2119; certification and first operational transit by late 2119.

---

## 8. Risk Assessment

### 8.1 Known Risks

| Risk | Probability | Severity | Mitigation |
|---|---|---|---|
| SMLC-II layer failure during transit | Low | Catastrophic | 5-layer redundancy; decoupling; alarm hierarchy |
| Lattice projector misalignment | Medium | High | Strict alignment tolerances; 180-day replacement |
| Exotic matter feed interruption | Low | Critical | Dual-redundant feed injectors; emergency feed bypass |
| Thermal exceedance | Medium | Moderate | Conservative operating temperatures; dedicated coolant loop |
| Gravitational anomaly during transit | Low | Moderate | Conservative gravity well exclusion distance (0.5 AU) |

### 8.2 Residual Risk

8.2.1 The Mark-I design reduces risk to the lowest level I believe achievable with current technology and understanding. It does not eliminate risk. Foldstream transit involves manipulating spacetime itself — an endeavor that is inherently dangerous. The fold envelope is powerful, precise, and absolutely unforgiving of error.

8.2.2 I am confident that the Mark-I is safe for operational deployment. I am not confident that we have anticipated every failure mode. The universe has a way of surprising engineers. That is why we have 5 containment layers, explosive bolts, and a 72-hour cooldown. Belt and suspenders and a second pair of suspenders.

---

## 9. Acknowledgments

9.1 This design builds on the Vasquez-Okafor Framework (2084) and would not exist without the theoretical foundation that Dr. Vasquez and Dr. Okafor provided. It also builds on the lessons of TFS *Endeavour* — 14 people died so that we could learn what not to do. I carry their names with me in every design decision.

9.2 The engineering team at FTF-1 — 200 people who have worked 18-hour days for two years — have turned theory into metal. Whatever reputation this engine earns belongs to them.

---

*Marcus Webb*
*Lead Designer, TFA Foldstream Development Program*
*Foldstream Test Facility, Earth-Sun L2*

*End of Document TFA-DS-0115*
