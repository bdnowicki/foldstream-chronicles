---
title: "Technical Bulletin: Mark-I Coolant System Degradation in Extended Service Vessels"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "12 August 2210 STC"
author_in_universe: "TFA Engineering Corps, Fleet Maintenance Division"
word_count_target: 1500
classification: "RESTRICTED"
cross_references:
  - technical/mark-i-operations-manual.md
  - technical/design-doc-mark-i-prototype-2115.md
  - technical/power-systems-fusion-reactors.md
---

# TECHNICAL BULLETIN: Mark-I Coolant System Degradation in Extended Service Vessels

**Bulletin Number:** TFA-TB-2210-017
**Priority:** HIGH
**Distribution:** RESTRICTED — All vessels operating Mark-I Foldstream Engines with >60 years in service
**Issued by:** TFA Engineering Corps, Fleet Maintenance Division
**Date:** 12 August 2210 STC
**Supersedes:** None (new bulletin)

---

## 1. Summary

1.1 Fleet Maintenance Division has identified a pattern of coolant system degradation in Mark-I Foldstream Engines that have exceeded 60 years of operational service. The degradation affects the liquid lithium coolant loop that transfers waste heat from the lattice projectors and containment core to the vessel's radiator array.

1.2 The degradation manifests as a progressive reduction in coolant flow rate caused by the buildup of lithium-ceramic deposits in the coolant conduit walls. These deposits narrow the effective conduit diameter, reducing flow capacity and increasing the thermal resistance between the engine assembly and the radiator.

1.3 If unaddressed, coolant degradation will eventually cause lattice projector temperatures to exceed the 340 K operational limit during sustained fold transit, triggering thermal exceedance alarms and potentially requiring emergency fold abort.

---

## 2. Affected Vessels

2.1 This bulletin applies to all vessels operating Mark-I Foldstream Engines manufactured before 2160 STC with cumulative service exceeding 60 years.

2.2 Vessels manufactured after 2160 use a revised coolant conduit material (titanium-ceramic composite instead of the original steel-ceramic composite) that is resistant to lithium deposit formation. These vessels are not affected.

2.3 As of August 2210, the affected fleet includes approximately 32 Mark-I vessels — primarily early Promise-class colony ships, Magellan-class explorers, and Horizon-class scouts that have been in continuous service since the 2130s–2150s.

---

## 3. Technical Analysis

### 3.1 Mechanism

3.1.1 The Mark-I coolant loop uses liquid lithium as the heat transfer medium. Lithium was selected for its excellent thermal conductivity and low viscosity at operating temperature (approximately 450 K). The coolant conduit is a sealed loop of steel-ceramic composite pipe, 8 cm internal diameter.

3.1.2 Over decades of thermal cycling (the loop heats during fold transit and cools during the 72-hour cooldown), trace lithium reacts with the ceramic liner of the steel-ceramic composite conduit. This reaction produces lithium-ceramic compounds (primarily lithium aluminate, LiAlO2) that deposit on the conduit walls.

3.1.3 Deposit growth rate:
- Years 0–30: negligible (<0.1 mm total buildup)
- Years 30–50: measurable (0.1–0.5 mm buildup)
- Years 50–70: significant (0.5–2.0 mm buildup)
- Years 70+: critical (>2.0 mm; >5% reduction in effective conduit diameter)

3.1.4 The deposit growth follows an exponential curve — once the initial layer forms, it accelerates further deposition by creating a roughened surface that traps additional lithium compounds.

### 3.2 Operational Impact

| Conduit Diameter Reduction | Coolant Flow Reduction | Projector Temperature Impact |
|---|---|---|
| <5% | <3% | No operational impact |
| 5–10% | 3–8% | Projector temperatures elevated 5–15 K during sustained transit |
| 10–20% | 8–20% | Projector temperatures approach 340 K limit during long transits; reduced operating margin |
| >20% | >20% | Projector temperatures may exceed 340 K; fold transit duration must be limited or abort may be required |

### 3.3 Incident History

3.3.1 Three vessels have reported in-transit thermal exceedance events attributed to coolant degradation in the past 18 months:

| Vessel | Date | Service Age | Conduit Reduction | Event |
|---|---|---|---|---|
| TFS *Horizon* | February 2209 | 84 years | 22% | Thermal CAUTION alarm at 332 K during 9-lightyear transit. Transit completed normally but with reduced margin |
| TFS *Pathfinder* | June 2209 | 71 years | 18% | Thermal WARNING alarm at 338 K during 14-lightyear transit. Emergency fold abort executed at 11.2 ly |
| CC *First Light* | January 2210 | 68 years | 15% | Thermal ADVISORY pattern (320+ K during all transits). Identified during routine maintenance |

3.3.2 No catastrophic failures have resulted from this degradation. However, the trend is accelerating as the affected fleet ages. Without intervention, thermal exceedance events will become increasingly common and increasingly severe.

---

## 4. Required Actions

### 4.1 Immediate (Within 30 Days)

All vessels identified in Section 2 must conduct a coolant system flow rate test:

**Procedure:**
1. With the engine in cooldown state, activate coolant loop at nominal pump speed
2. Measure coolant flow rate at the engine outlet sensor
3. Compare measured flow rate to the original commissioning value (recorded in the vessel's engineering log)
4. Calculate percentage reduction from commissioning baseline

**Reporting:** Report flow rate measurement results to Fleet Maintenance Division via QEC or next-available courier within 30 days of this bulletin's receipt.

### 4.2 Based on Flow Rate Reduction

| Flow Rate Reduction | Required Action | Timeline |
|---|---|---|
| <5% | Continue monitoring; retest at next scheduled maintenance | 6-month intervals |
| 5–10% | Schedule conduit flushing at next port call (see Section 5) | Within 90 days |
| 10–20% | Restrict fold transit to <10 lightyears per sequence until conduit flushing is performed | Immediate restriction; flushing within 60 days |
| >20% | **Vessel grounded for fold transit until conduit replacement is completed** | Immediate |

### 4.3 Long-Term

All affected vessels should be scheduled for conduit replacement with the titanium-ceramic composite material (post-2160 specification) at their next scheduled dry dock overhaul. Conduit replacement eliminates the degradation mechanism entirely.

---

## 5. Conduit Flushing Procedure

5.1 For vessels with 5–20% conduit reduction, a chemical flushing procedure can remove the majority of lithium-ceramic deposits and restore flow capacity to near-original levels. This procedure is a temporary measure — deposits will reform over time — but it extends operational life by 5–10 years.

**Procedure:**
1. Drain coolant loop into holding tank (lithium recovery — do not discard)
2. Introduce flushing agent (TFA-FLUSH-110: dilute hydrofluoric acid solution) into the coolant loop
3. Circulate flushing agent at 60% pump speed for 4 hours
4. Drain flushing agent into waste containment (hazardous material handling required)
5. Rinse loop with deionized water (3 cycles)
6. Dry loop with heated nitrogen purge (2 hours)
7. Refill with fresh liquid lithium coolant
8. Conduct flow rate test to verify improvement
9. Record post-flush flow rate in engineering log

**Time required:** Approximately 12 hours. Must be performed at a maintenance facility with hazardous material handling capability.

> **WARNING:** TFA-FLUSH-110 contains hydrofluoric acid. Full chemical hazard PPE is required during handling. Skin contact is immediately dangerous. Emergency medical treatment (calcium gluconate) must be available at the work site.

---

## 6. Parts and Materials

| Item | Specification | Availability |
|---|---|---|
| Titanium-ceramic composite conduit (replacement) | TFA-PIPE-TC-080 | Luna Fleet Command stores; Caledonia Foundry |
| Flushing agent | TFA-FLUSH-110 (20-liter containers) | All TFA maintenance facilities |
| Liquid lithium coolant (refill) | TFA-COOL-LI-500 | All TFA maintenance facilities |
| Conduit seals and fittings | TFA-SEAL-080 (standard Mark-I set) | Standard fleet stores |

---

## 7. Points of Contact

- Fleet Maintenance Division, Thermal Systems Branch: FMD-TSB@tfa-eng.net (QEC relay)
- Technical questions: Senior Engineer Akira Tanaka, FMD-TSB (Luna Fleet Command)
- Parts requisition: Fleet Logistics, Luna Fleet Command

---

*End of Bulletin TFA-TB-2210-017*
