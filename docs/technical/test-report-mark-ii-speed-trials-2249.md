---
title: "Mark-II Engine Speed and Range Certification Trials"
type: technical
universe: "The Foldstream Epoch"
era: "Fracture Era"
date_in_universe: "8 January 2249 STC"
author_in_universe: "TFA Engineering Corps, Advanced Propulsion Division, Certification Board"
word_count_target: 1200
classification: "RESTRICTED"
cross_references:
  - technical/mark-ii-operations-manual.md
  - technical/design-doc-mark-ii-upgrade-path-2240.md
---

# SYSTEM TEST REPORT

**Report Number:** TFA-STR-2249-001
**Title:** Mark-II Foldstream Engine Speed and Range Certification Trials
**Test Vessel:** TFS *Pathfinder II* (modified Sentinel-class, Mark-II test platform)
**Test Period:** 15 October – 22 December 2248 STC
**Test Director:** Captain Elena Strand, Certification Board Chair
**Report Date:** 8 January 2249 STC

---

## 1. Purpose

1.1 This report documents the speed and range certification trials for the Mark-II Foldstream Engine, serial M2-003 (third production-intent engine). Successful completion of these trials is the final prerequisite for Mark-II operational certification.

1.2 The trials must demonstrate that the Mark-II achieves all specified performance parameters under realistic operational conditions, including the CL-7 cascade limiter and resonance detection filter modifications.

---

## 2. Test Program

### 2.1 Trial Structure

| Trial | Route | Distance | Objective |
|---|---|---|---|
| T-1 | Sol to Alpha Centauri | 4.24 ly | Baseline speed verification |
| T-2 | Alpha Centauri to Sol (return) | 4.24 ly | Repeatability confirmation |
| T-3 | Sol to Tau Ceti | 11.9 ly | Medium-range speed and consumption |
| T-4 | Tau Ceti to Epsilon Eridani | 6.2 ly | Short-range, high-precision navigation |
| T-5 | Epsilon Eridani to Sol | 10.5 ly | Return leg; endurance |
| T-6 | Sol to Gliese 667 C | 23.6 ly | Extended range (single fold sequence) |
| T-7 | Gliese 667 C to Sol | 23.6 ly | Extended range return |
| T-8 | Sol to 82 Eridani | 19.8 ly | Maximum speed demonstration |
| T-9 | 82 Eridani to HIP 24601 via Sol | 50 ly (2 sequences) | Maximum range demonstration |

### 2.2 Test Conditions

- All trials conducted with CL-7 cascade limiter and resonance detection filter installed per TFA-TB-2255-008
- Crew of 45 (certification board observers, engineering team, ship's complement)
- Exotic matter reserves: 400 grams (sufficient for all trials with 30% margin)
- Standard operational procedures per draft Mark-II Operations Manual

---

## 3. Results

### 3.1 Speed Verification

| Trial | Distance (ly) | Streaming Time | Effective Velocity | Specification | Status |
|---|---|---|---|---|---|
| T-1 | 4.24 | 18h 42m | 24.8c | 25c ± 5% | PASS |
| T-2 | 4.24 | 18h 36m | 24.9c | 25c ± 5% | PASS |
| T-3 | 11.9 | 52h 08m | 25.0c | 25c ± 5% | PASS |
| T-4 | 6.2 | 27h 18m | 24.9c | 25c ± 5% | PASS |
| T-5 | 10.5 | 46h 12m | 24.9c | 25c ± 5% | PASS |
| T-8 | 19.8 | 86h 24m | 25.1c | 25c ± 5% | PASS |

**Average effective velocity across all trials: 24.9c** — within 0.4% of the 25c specification.

### 3.2 Range Verification

| Trial | Distance (ly) | Sequences | Cooldown Between | Total Transit Time | Status |
|---|---|---|---|---|---|
| T-6 | 23.6 | 1 | N/A | 103h 48m | PASS |
| T-7 | 23.6 | 1 | N/A | 103h 24m | PASS |
| T-9 | 50.0 | 2 | 36h | 256h total (including cooldown) | PASS |

**Maximum single-fold range demonstrated: 23.6 lightyears.** The specification calls for 50 lightyears maximum. Trials T-6/T-7 confirm operation well within this range. Trial T-9 demonstrated multi-sequence operation to 50 lightyears total. A single 50-lightyear fold was not conducted due to the absence of a suitable target at that distance from the Sol region; the specification is validated by extrapolation from the measured consumption rate and reserve capacity.

### 3.3 Exotic Matter Consumption

| Trial | Distance (ly) | EM Consumed (g) | Consumption Rate (g/ly) | Specification | Status |
|---|---|---|---|---|---|
| T-1 | 4.24 | 28.9 | 6.82 | <7.0 g/ly | PASS |
| T-3 | 11.9 | 80.6 | 6.77 | <7.0 g/ly | PASS |
| T-6 | 23.6 | 161.1 | 6.83 | <7.0 g/ly | PASS |
| T-8 | 19.8 | 134.2 | 6.78 | <7.0 g/ly | PASS |

**Average consumption rate: 6.80 g/ly** — matching the design specification of 6.8 g/ly.

### 3.4 Fold Initiation Time

| Measurement | Time | Specification | Status |
|---|---|---|---|
| Average fold initiation time | 2m 12s | <2m 15s | PASS |
| Fastest initiation | 2m 08s | — | — |
| Slowest initiation | 2m 14s | <2m 15s | PASS (marginal) |

### 3.5 Cooldown Period

All cooldown periods were measured at 36 hours exactly, per the specification. No premature fold initiation was attempted.

---

## 4. Anomalies

4.1 **Trial T-4: Resonance detection filter trigger.** At hour 14 of the transit, the resonance detection filter (software, per TFA-TB-2255-008) detected a harmonic buildup at 46.8 Hz and applied a desynchronization delay. The buildup dissipated within 2 seconds. The CL-7 hardware limiter did not activate (the frequency was within the blocked band but below the activation threshold). The software filter's early detection demonstrated the defense-in-depth approach.

4.2 **Trial T-8: Elevated projector temperature.** Projector 4 reached 298 K during the 19.8 ly transit — above the fleet average but within specification (limit: 300 K pre-fold for Mark-II). The elevated temperature correlated with the longest continuous streaming in the trial series (86 hours). Coolant system performance was nominal; the temperature is attributable to the sustained duration.

---

## 5. Certification Recommendation

5.1 The Mark-II Foldstream Engine meets all specified performance parameters for speed, range, consumption, initiation time, and cooldown period. All CL-7 cascade limiter and resonance detection filter countermeasures performed as designed.

5.2 **The Certification Board unanimously recommends operational certification of the Mark-II Foldstream Engine.**

5.3 Certification is granted subject to the following conditions:
- CL-7 cascade limiter and resonance detection filter must be installed on all operational Mark-II engines
- Stress relief inserts (FM-2255-004) must be installed at first maintenance opportunity
- Operational fleet to monitor resonance events and report per TFA-TB-2255-008

---

*Captain Elena Strand*
*Chair, Mark-II Certification Board*
*End of Report TFA-STR-2249-001*
