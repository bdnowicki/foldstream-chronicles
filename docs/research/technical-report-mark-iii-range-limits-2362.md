---
title: "Mark-III Operational Range Limits: Lessons from the Deep Galactic Expedition"
type: technical-report
universe: "The Foldstream Epoch"
era: "Threshold"
date_in_universe: "1 November 2362 STC"
author_in_universe: "Chief Engineer Ronan Calloway & Captain Astrid Holm, Joint Exploration Command"
journal: "JEC Technical Report Series, JEC-TR-2362-0003"
word_count_target: 1200
cross_references:
  - research/paper-mark-iii-exotic-matter-efficiency-2358.md
  - research/paper-deep-galactic-environment-2368.md
  - research/lab-notebook-calloway-mark-iii-2353.md
---

# Mark-III Operational Range Limits: Lessons from the Deep Galactic Expedition

**Report Number:** JEC-TR-2362-0003
**Classification:** UNCLASSIFIED
**Prepared by:** Chief Engineer Ronan Calloway & Captain Astrid Holm
**Date:** 1 November 2362 STC

---

## 1. Purpose

TFS-ORS-CC *Farthest Shore* completed the first deep galactic expedition in 2362, reaching HIP 57050 (1,187 lightyears from Sol) and surveying 4 Builder Coordinate systems. This report documents the operational limits encountered by the Mark-III Foldstream Engine during extended deep-space operations and recommends modifications for future expeditions.

## 2. Expedition Parameters

| Parameter | Value |
|---|---|
| Vessel | TFS-ORS-CC *Farthest Shore* (420m, crew 218) |
| Engine | Mark-III (RMLC, resonant streaming) |
| Duration | 14 months (March 2361 – May 2362) |
| Total distance traversed | 8,420 lightyears |
| Fold sequences completed | 54 |
| Exotic matter consumed | 17,682 grams |
| Mean consumption rate | 2.10 g/ly |

## 3. Performance Observations

### 3.1 Consumption Stability

Over the first 30 fold sequences (approximately 4,800 ly), the Mark-III performed at or better than specification. Mean consumption: 2.08 g/ly, with the conditioning effect producing gradual improvement (reaching 2.01 g/ly by sequence 28).

Beginning at approximately sequence 31, consumption began increasing. By sequence 40, mean consumption had risen to 2.19 g/ly. By sequence 54 (final), consumption was 2.34 g/ly — 11% above the nominal rate.

The increase was gradual and consistent. It did not correspond to any identifiable environmental factor along the transit route. It appeared to be an intrinsic degradation of engine performance with cumulative use.

### 3.2 Root Cause: RMLC Harmonic Drift

Investigation during cooldown periods identified the cause: gradual drift in the RMLC's compound resonance phase relationship. The Adaptive Harmonic Controller maintained phase precision within specification (< 0.001 radians) for individual fold sequences. However, the cumulative thermal and mechanical stress of 54 fold sequences over 14 months caused subtle changes in the superconducting lattice crystal structure that shifted the optimal resonance frequency.

The AHC compensated for each individual shift — but its reference baseline was calibrated at departure. By sequence 31, the accumulated shifts had moved the optimal resonance frequency far enough from the AHC's baseline that the controller was maintaining resonance at a slightly suboptimal frequency. The consumption increase reflects the engine operating near, but not at, its true resonance.

**The RMLC needs periodic recalibration during extended operations.** The current calibration protocol requires specialized equipment not carried on *Farthest Shore*. This was an oversight in mission planning.

### 3.3 Cooldown Extension

The 12-hour cooldown specification held for the first 20 sequences. Beginning at sequence 21, cooldown times began extending — reaching 14.2 hours by sequence 40 and 16.8 hours by sequence 54. The extension was caused by:

1. **RMLC thermal accumulation** (60% of extension): each fold sequence deposits heat into the containment lattice. Between sequences, the thermal management system cools the lattice to operational baseline. But the cooling system has finite capacity, and during intensive operations (multiple fold sequences per week), residual heat accumulates. By mid-expedition, the lattice was starting each fold sequence approximately 2.3 degrees above nominal.

2. **Cryogenic coolant depletion** (40% of extension): the RMLC's cryogenic cooling system consumes helium-3 at a rate of 0.04 kg per fold sequence. *Farthest Shore* departed with 4.2 kg of helium-3 reserve. By sequence 40, reserves were at 2.6 kg, and the thermal management system was operating at reduced capacity to conserve coolant.

### 3.4 Fold Envelope Anomalies

Beyond 500 lightyears from Sol, the deep galactic environment introduced fold envelope perturbations not observed in near-Sol operations:

- **Gravitational wave density:** 2.4x higher than near-Sol values, causing envelope geometry fluctuations of 0.3-0.8% (negligible safety impact but measurable consumption increase)
- **Cosmic ray flux:** 1.7x higher, increasing envelope boundary radiation by approximately 40%
- **Fold ghost incidence:** 6x higher than near-Sol (1.4% of fold sequences vs. 0.23%). The increased ghost incidence was unexpected and is under separate investigation

The gravitational wave perturbations account for approximately 2% of the observed consumption increase. Environmental factors are secondary to the RMLC harmonic drift.

## 4. Range Implications

### 4.1 Practical vs. Theoretical Range

The Mark-III's theoretical range is unlimited — given sufficient exotic matter, it can transit any distance. The practical range is constrained by:

1. **Exotic matter supply:** *Farthest Shore* carried 18,000 grams (sufficient for ~8,500 ly at nominal consumption). Actual consumption averaged 2.10 g/ly, consuming 17,682 grams over 8,420 ly.

2. **RMLC recalibration interval:** approximately 30 fold sequences before significant harmonic drift. For a vessel averaging 200 ly per fold sequence, this corresponds to ~6,000 ly between recalibrations.

3. **Helium-3 reserve:** approximately 50 fold sequences at current consumption rates, corresponding to ~10,000 ly.

4. **Crew endurance:** 14 months of continuous deep-space operations tested crew psychological limits. The expedition's psychologist reported elevated stress markers in 34% of crew by month 10.

The binding constraint for current Mark-III operations is RMLC recalibration: ~6,000 ly between service stops. For operations beyond 6,000 ly from a service facility, the vessel must carry calibration equipment — adding mass, complexity, and trained personnel.

### 4.2 Sagittarius Coordinates Implications

The Sagittarius coordinates identified in the Horizon Signal are approximately 4,200 lightyears from Sol. A round trip of 8,400 ly is within the Mark-III's range but at the outer limit of comfort:

- Exotic matter requirement: ~17,640 grams (round trip at nominal consumption)
- RMLC recalibration: required at least once during the outbound transit
- Helium-3: sufficient for round trip if consumption is carefully managed
- Estimated transit time: ~42 days each way (84 days round trip, not including time at destination)

These constraints are manageable but leave minimal safety margin. We recommend the following for any expedition to the Sagittarius coordinates:

## 5. Recommendations

1. **Carry RMLC field calibration equipment** on all expeditions exceeding 4,000 ly. Design a portable calibration system (estimated mass: 2.8 tonnes, 6-hour calibration procedure).
2. **Increase helium-3 reserves** to 6.0 kg for expeditions exceeding 8,000 ly (round trip).
3. **Upgrade thermal management** with secondary heat exchangers to prevent cooldown extension during intensive operations.
4. **Establish forward resupply caches** at Threshold Station (200 ly) and at one or more Builder Coordinate systems along the route to Sagittarius.
5. **Crew rotation planning** for expeditions exceeding 6 months: carry sufficient crew for watch rotation to prevent psychological fatigue.

The Mark-III can reach the Sagittarius coordinates. But it cannot do so casually. The expedition will require careful planning, adequate supplies, and a crew prepared for the longest and most isolated journey in human history.

---

*JEC Technical Report Series, JEC-TR-2362-0003, 2362.*

[See: research/paper-mark-iii-exotic-matter-efficiency-2358.md]
[See: research/paper-deep-galactic-environment-2368.md]
