---
title: "Exotic Matter Containment Vessel Stress Test Series"
type: technical
universe: "The Foldstream Epoch"
era: "Foundation Era"
date_in_universe: "15 September 2115 STC"
author_in_universe: "TFA Foldstream Development Program, Containment Engineering Team"
word_count_target: 1200
classification: "RESTRICTED"
cross_references:
  - technical/exotic-matter-handling.md
  - technical/design-doc-mark-i-prototype-2115.md
---

# SYSTEM TEST REPORT

**Report Number:** TFA-STR-2115-004
**Title:** SMLC-II Containment Vessel Stress Test Series
**Test Articles:** SMLC-II units S2-001 through S2-006 (6 units)
**Test Facility:** FTF-1, Earth-Sun L2
**Test Director:** Dr. Amara Osei-Webb, Containment Engineering Lead
**Test Period:** 1 March – 10 September 2115 STC
**Report Date:** 15 September 2115 STC

---

## 1. Purpose

1.1 This test series validates the SMLC-II (Suspended Magnetic Lattice Containment, Mark II) containment system's performance under normal, degraded, and extreme conditions. The SMLC-II is the containment system for the Mark-I Foldstream Engine, replacing the failed SMLC-I that was responsible for the TFS *Endeavour* disaster (2113).

1.2 The test series must demonstrate that the SMLC-II meets all design requirements specified in TFA-DS-0115, with particular emphasis on the cascade resistance and response margin improvements that distinguish the SMLC-II from the SMLC-I.

---

## 2. Test Articles

Six SMLC-II production-representative units were tested. Each unit was loaded with exotic matter quantities ranging from 0.5 to 5.0 grams (the full rated capacity).

| Unit | Exotic Matter Load | Test Type |
|---|---|---|
| S2-001 | 1.0 g | Normal operation baseline |
| S2-002 | 5.0 g | Full-capacity operation |
| S2-003 | 1.0 g | Single-layer failure simulation |
| S2-004 | 1.0 g | Dual-layer failure simulation |
| S2-005 | 5.0 g | Power interruption test |
| S2-006 | 0.5 g | Destructive test (intentional containment breach) |

---

## 3. Test Results

### Test 1: Normal Operation Baseline (S2-001)

**Duration:** 720 hours (30 days continuous)
**Result:** PASS

S2-001 operated at 1.0 gram capacity for 30 days with all 5 layers active. Maximum containment variance: 0.00028% (well below the 0.001% ADVISORY threshold). Temperature, power consumption, and magnetic field stability all within specification. This test establishes the baseline for normal SMLC-II performance.

### Test 2: Full-Capacity Operation (S2-002)

**Duration:** 720 hours (30 days continuous)
**Result:** PASS

S2-002 operated at the maximum rated capacity of 5.0 grams. Containment variance was slightly elevated compared to S2-001 (0.00041% average) but remained well within ADVISORY threshold. Power consumption increased proportionally with load. No anomalies.

### Test 3: Single-Layer Failure Simulation (S2-003)

**Duration:** 48 hours per layer test (5 tests, one for each layer)
**Result:** PASS — all 5 scenarios

Each of the 5 containment layers was individually de-energized (simulating a complete layer failure) while the remaining 4 layers maintained containment. In all 5 scenarios, the remaining layers maintained containment with variance below CAUTION threshold (0.003%). The worst case was Layer 3 failure (the highest field strength layer), which produced a variance of 0.0024% on the remaining layers — approaching but not reaching CAUTION.

**Key finding:** The SMLC-II can sustain single-layer failure indefinitely without breaching containment. This validates the core design improvement over the SMLC-I (which could not survive single-layer failure).

### Test 4: Dual-Layer Failure Simulation (S2-004)

**Duration:** 24 hours per scenario (10 scenarios, all combinations of 2-layer failures)
**Result:** PASS — 9 of 10 scenarios. CONDITIONAL PASS — 1 scenario.

Nine of the ten 2-layer failure combinations maintained containment below WARNING threshold. The exception: simultaneous failure of Layer 2 and Layer 4 (the two 15-Tesla secondary layers) produced a variance of 0.0048% — approaching WARNING but not reaching it. Containment was maintained but with reduced margin.

**Key finding:** The SMLC-II can sustain most dual-layer failures. The Layer 2 + Layer 4 combination is the weakest, as these layers are symmetric partners that share the secondary containment function. Losing both eliminates secondary containment, leaving only primary (Layer 1), core (Layer 3), and final (Layer 5) layers active.

### Test 5: Power Interruption (S2-005)

**Duration:** Multiple interruption scenarios
**Result:** PASS

| Scenario | Interruption Duration | Containment Status |
|---|---|---|
| Brief power loss (all layers) | 0.5 seconds | Variance spike to 0.008% (WARNING); recovered to nominal within 2 seconds of power restoration |
| Brief power loss (all layers) | 1.0 second | Variance spike to 0.02% (CRITICAL); recovered within 5 seconds |
| Brief power loss (all layers) | 2.0 seconds | Variance spike to 0.04% (approaching EMERGENCY); recovered within 8 seconds |
| Extended power loss (all layers) | 5.0 seconds | **Containment breach.** Exotic matter annihilated. Test chamber destroyed (planned destructive endpoint) |

**Key finding:** The SMLC-II can survive total power loss for up to approximately 3 seconds before containment breach becomes inevitable. This defines the minimum performance requirement for backup power systems: switchover must occur in less than 2 seconds, with a 1-second safety margin.

### Test 6: Destructive Test (S2-006)

**Duration:** Single test to failure
**Result:** Test completed as planned (intentional destruction)

S2-006 was loaded with 0.5 grams and subjected to a progressive containment degradation — layers were de-energized one at a time until breach occurred. Breach occurred when only Layer 3 (core containment) remained active and its power was reduced to 60% of nominal.

**Key finding:** The SMLC-II's failure mode is predictable and gradual (when failure occurs by progressive degradation rather than sudden cascade). Time from WARNING to breach: 45 seconds. Time from CRITICAL to breach: 18 seconds. These timings validate the alarm hierarchy response windows.

---

## 4. Summary of Key Findings

| Finding | Significance |
|---|---|
| Single-layer failure: containment maintained | Validates SMLC-II's double-redundancy design |
| Dual-layer failure: containment maintained (9/10 cases) | Exceeds design requirement (single-layer only) |
| Power loss tolerance: ~3 seconds | Defines backup power switchover requirement |
| Cascade resistance confirmed | No failure propagation between magnetically decoupled layers |
| Failure mode: gradual and predictable | Crew has 18–45 seconds warning before breach |

---

## 5. Conclusions

5.1 The SMLC-II meets or exceeds all design requirements. It is a fundamentally safer containment system than the SMLC-I. The 5-layer design provides genuine redundancy — not a theoretical margin but a tested, validated capability to sustain layer failures and continue operating.

5.2 The SMLC-II is approved for installation in the Mark-I Foldstream Engine prototype.

5.3 The 14 people who died aboard TFS *Endeavour* died because the SMLC-I could not survive a single layer failure. The SMLC-II can survive two. That is what we owe them.

---

*Dr. Amara Osei-Webb*
*Containment Engineering Lead, FTF-1*
*End of Report TFA-STR-2115-004*
