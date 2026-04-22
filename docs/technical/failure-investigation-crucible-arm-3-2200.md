---
title: "Failure Investigation: Crucible Station Harvesting Arm 3 Structural Failure"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "30 April 2200 STC"
author_in_universe: "Nexus Corporate Consortium, Engineering Division, Safety Investigations"
word_count_target: 1500
classification: "RESTRICTED"
cross_references:
  - technical/engineering-specifications-crucible.md
  - technical/exotic-matter-handling.md
  - technical/design-doc-crucible-station-2180.md
---

# FAILURE INVESTIGATION REPORT

**Report Number:** NCC-FIR-2200-011
**Facility:** Crucible-I, PSR J0437-4715 orbit
**Date of Incident:** 2 February 2200 STC
**Location:** Outer ring, Harvesting Arm 3 (collector vessel docking bay)
**Classification:** Structural failure with personnel casualties
**Casualties:** 3 killed, 7 injured
**Investigating Authority:** Nexus Corporate Consortium, Engineering Division, Safety Investigations
**Report Date:** 30 April 2200 STC

---

## 1. Summary

1.1 On 2 February 2200, Harvesting Arm 3 on Crucible-I's outer ring suffered a structural failure during routine collector vessel recovery operations. The arm's docking collar separated from the outer ring hull, causing rapid decompression of the arm's interior pressurized volume. Three workers were killed and seven injured.

---

## 2. Background

2.1 Crucible-I's outer ring includes 6 harvesting arms — extendable docking structures that receive collector vessels returning from magnetosphere harvest runs. Each arm telescopes outward from the ring hull, extends a docking collar to interface with the collector vessel, and retracts the vessel into a pressurized maintenance bay.

2.2 Harvesting Arm 3 was one of the original 6 arms installed during Crucible-I's construction in 2177. At the time of the incident, it had been in service for 23 years and had conducted approximately 4,200 docking operations.

---

## 3. Sequence of Events

| Time (STC) | Event |
|---|---|
| 1415 | Collector vessel CV-7 returns from harvest run; approaches Arm 3 docking collar |
| 1422 | Docking collar extends and interfaces with CV-7 |
| 1425 | Arm 3 begins retraction cycle (drawing CV-7 into pressurized bay) |
| 1427 | **Anomalous vibration detected in arm structure** (reported by docking bay operator) |
| 1427:15 | **Structural failure**: docking collar separates from arm at the collar-to-arm junction |
| 1427:15 | **Rapid decompression** of Arm 3 pressurized volume (estimated 90% atmosphere loss in 8 seconds) |
| 1427:25 | Emergency bulkheads seal at Arm 3's junction with the outer ring, isolating the arm |
| 1428 | CV-7 drifts free (docking collar still attached to vessel; arm end open to vacuum) |
| 1430 | Damage control teams respond; begin rescue of injured personnel from the outer ring side of the bulkhead |

---

## 4. Casualties

| Name | Role | Status |
|---|---|---|
| Technician Karl Eriksson | Docking bay operator (inside Arm 3) | Killed (decompression) |
| Technician Amara Osei | Docking bay operator (inside Arm 3) | Killed (decompression) |
| Technician Ravi Sharma | SMLC transfer specialist (inside Arm 3) | Killed (decompression) |
| 7 additional personnel | Various (in adjacent outer ring section) | Injured (pressure differential injuries when bulkhead sealed) |

---

## 5. Root Cause Analysis

### 5.1 Structural Examination

5.1.1 Post-incident examination of the failed collar-to-arm junction revealed extensive fatigue cracking in the junction's structural ring — a welded steel assembly that bears the full mechanical load of the retraction cycle.

5.1.2 The cracks originated at the weld toe (the junction between the weld bead and the base metal) and propagated through approximately 70% of the ring's cross-section before catastrophic failure.

### 5.2 Fatigue Mechanism

5.2.1 Each docking/retraction cycle imposes cyclic stress on the collar-to-arm junction. The stress amplitude is modest — well within the steel's endurance limit for a single cycle. However, 4,200 cycles over 23 years, combined with the following aggravating factors, exceeded the fatigue life:

- **Radiation-induced material degradation:** Crucible-I operates in an extreme radiation environment (500x Earth background gamma, 1,200x X-ray). Over 23 years, radiation exposure has degraded the steel's ductility by an estimated 15–20%, reducing its fatigue resistance.
- **Thermal cycling:** The arm extends into vacuum (approximately 4 K) during docking operations and retracts into the pressurized bay (approximately 293 K). This 289 K thermal cycle imposes additional stress on the junction.
- **Corrosion:** Trace amounts of exotic matter contamination on the arm's exterior surfaces (from collector vessel off-gassing) caused localized corrosion at the weld toe — creating stress concentration points where cracks initiated.

### 5.3 Missed Detection

5.3.1 The arm's structural inspection program called for visual inspection of the collar-to-arm junction every 6 months and ultrasonic crack detection every 2 years.

5.3.2 The most recent ultrasonic inspection (August 2199, 6 months before the failure) detected cracks but classified them as "minor — within acceptable limits" based on the acceptance criteria in the original 2177 structural manual. Those criteria did not account for radiation-induced material degradation.

5.3.3 The cracks detected in August 2199 had propagated through approximately 30% of the ring cross-section. The inspectors correctly measured the crack length but applied acceptance criteria that were too lenient for material that had been radiation-degraded for 22 years.

---

## 6. Findings

6.1 **Primary finding:** Harvesting Arm 3 failed due to fatigue cracking at the collar-to-arm junction, accelerated by radiation-induced material degradation and exotic matter corrosion.

6.2 **Secondary finding:** The structural inspection criteria (2177 vintage) were inadequate for a facility operating in Crucible-I's extreme radiation environment. Crack acceptance limits based on non-degraded material properties do not apply after decades of radiation exposure.

6.3 **Tertiary finding:** The August 2199 inspection detected the cracks but did not trigger corrective action because the acceptance criteria were wrong. This was a system failure, not an inspector failure.

---

## 7. Recommendations

7.1 **Immediate: Inspect all 6 harvesting arms** using updated ultrasonic techniques and revised acceptance criteria that account for radiation-degraded material properties. Estimated crack acceptance limit for 23-year irradiated steel: 50% of the original criteria.

7.2 **Short-term: Replace structural rings** on all arms showing crack propagation beyond 20% of cross-section. Replacement rings should be manufactured from radiation-hardened steel alloy (NCC-STEEL-RH-200).

7.3 **Medium-term: Revise all Crucible station structural inspection criteria** to account for radiation-induced material degradation. Commission a comprehensive study of radiation effects on all structural materials used at Crucible stations.

7.4 **Long-term: Establish a radiation-induced degradation monitoring program** for all Crucible station structural components, with mandatory reinspection using updated criteria every 12 months.

7.5 **Personnel safety: Install pressure suits and emergency rescue equipment** in all harvesting arm work areas. Personnel inside the arms during docking operations should wear pressure suits capable of sustaining life for 15 minutes in vacuum.

---

## 8. Implementation

8.1 Arms 1, 2, 4, 5, and 6 were inspected within 72 hours of the incident. Arms 2 and 5 showed cracking requiring immediate repair. Arms 1, 4, and 6 showed early-stage cracking requiring monitoring.

8.2 Replacement structural rings for Arms 2, 3, and 5 are being fabricated at Luna Fleet Command. Estimated delivery: 4 months.

8.3 Pressure suit requirement for arm work areas implemented immediately.

---

*Investigating Officer: Senior Engineer Miriam Adler, NCC Safety Investigations*
*End of Report NCC-FIR-2200-011*
