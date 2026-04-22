---
title: "Mark-I Engine 1000-Hour Endurance Test Report"
type: technical
universe: "The Foldstream Epoch"
era: "Foundation Era"
date_in_universe: "20 November 2128 STC"
author_in_universe: "Engineer Marcus Webb, FTF-1 Test Director"
word_count_target: 1200
classification: "RESTRICTED"
cross_references:
  - technical/design-doc-mark-i-prototype-2115.md
  - technical/mark-i-operations-manual.md
---

# SYSTEM TEST REPORT

**Report Number:** TFA-STR-2128-001
**Title:** Mark-I Foldstream Engine 1000-Hour Endurance Test
**Test Article:** Mark-I Engine Serial M1-007 (production-representative unit)
**Test Facility:** FTF-1, Earth-Sun L2
**Test Director:** Engineer Marcus Webb
**Test Period:** 5 August – 12 November 2128 STC
**Report Date:** 20 November 2128 STC

---

## 1. Purpose

1.1 This test validates the Mark-I Foldstream Engine's capability for sustained operation over 1,000 cumulative hours of fold transit — equivalent to approximately 8,000 lightyears of transit at 8c, or roughly 15 years of typical operational use.

1.2 The 1,000-hour target represents twice the engine's expected use in its first 10 years of service. Achieving this milestone with no degradation below acceptable limits confirms the engine's long-term reliability and supports the planned 50-year service life.

---

## 2. Test Configuration

| Parameter | Value |
|---|---|
| Test article | Mark-I engine serial M1-007, production-representative |
| Test vessel | Static test frame (no vessel hull; engine mounted on FTF-1 test stand) |
| Operating profile | Cyclic: 45 hours continuous streaming at 8c equivalent power, followed by 72-hour cooldown |
| Total streaming time | 1,003.4 hours (achieved) across 23 cycles |
| Total elapsed time | 99 days (including cooldowns) |
| Exotic matter consumed | Approximately 18.4 grams (simulated consumption; test uses instrumented annihilation chamber) |
| Monitoring | Continuous telemetry on all engine parameters at 1,000 samples/second |

---

## 3. Test Results

### 3.1 Overall Result: **PASS**

The engine completed 1,003.4 hours of streaming across 23 cycles with no failures, no out-of-tolerance conditions, and no unplanned shutdowns.

### 3.2 Key Parameters

| Parameter | Acceptance Criterion | Result (1000-hour average) | Status |
|---|---|---|---|
| SMLC-II containment variance | <0.001% (ADVISORY threshold) | 0.00034% (average across all layers) | PASS |
| Lattice projector alignment | <0.0005 radians | 0.00018 radians (maximum observed) | PASS |
| Lattice projector temperature | <340 K | 318 K (average); 331 K (maximum) | PASS |
| Exotic matter feed rate stability | <0.5% deviation | 0.12% (maximum deviation) | PASS |
| Fold geometry symmetry | <0.1% asymmetry | 0.03% (maximum) | PASS |
| Waste heat generation | <50 MW | 44.7 MW (average) | PASS |
| Coolant flow rate | >95% of nominal | 97.2% (at 1000 hours) | PASS |

### 3.3 Degradation Trends

3.3.1 **Lattice projector degradation:** Projector performance degraded measurably over the 1,000-hour test period. Alignment tolerance margin decreased from 64% (at 0 hours) to 28% (at 1,000 hours). Temperature margin decreased from 22 K to 9 K. Both parameters remained within acceptance but are trending toward limits.

3.3.2 **Extrapolation:** At the observed degradation rate, projectors would reach the acceptance limit at approximately 1,800 hours — consistent with the 180-day preventive replacement interval specified in the design (180 days at typical operational tempo = approximately 900 streaming hours). The 180-day interval provides a 2:1 safety margin.

3.3.3 **SMLC-II containment:** No measurable degradation across the test period. The 5-layer containment system showed stable performance throughout. This confirms the SMLC-II's design life exceeds the 1,000-hour test duration by a substantial margin.

3.3.4 **Coolant system:** A gradual reduction in coolant flow rate was observed (from 100% to 97.2% over 1,000 hours). Post-test inspection revealed early-stage lithium compound deposits in the coolant conduit — consistent with the phenomenon later documented in Technical Bulletin TFA-TB-2210-017.

---

## 4. Anomalies

4.1 **Cycle 8 (hour 356): Minor feed rate excursion.** The exotic matter feed rate deviated by 0.4% for approximately 3 seconds before the primary injector's control loop corrected. Root cause: a microscopic contaminant in the feed conduit that briefly disrupted flow. The contaminant was flushed through the system by normal flow. No recurrence.

4.2 **Cycle 15 (hour 672): Elevated projector temperature.** Projector 6 reached 335 K (within acceptance but above the fleet average). Post-cycle inspection revealed a slight coolant flow restriction in the projector's local cooling line. The restriction was cleared during the cooldown period.

4.3 Neither anomaly required test interruption or corrective action during the test.

---

## 5. Post-Test Inspection

5.1 Following the 1,000-hour test, the engine was disassembled for detailed inspection. Key findings:

| Component | Condition |
|---|---|
| SMLC-II layers 1–5 | All coils within specification; no visible degradation |
| Lattice projectors (8) | Projectors 1–5, 7–8: within specification (degraded but acceptable). Projector 6: at acceptance limit (replacement recommended) |
| Annihilation chamber | No visible erosion or damage |
| Feed system injectors | Primary: nominal. Backup: nominal (unused during test) |
| Explosive bolts | Continuity verified; no degradation |
| Coolant conduit | Early-stage lithium deposits observed (0.1–0.3 mm buildup in sections) |

---

## 6. Conclusions

6.1 The Mark-I Foldstream Engine has demonstrated sustained reliable operation over 1,000 hours — validating the engine's design for long-term service. The 50-year service life target is supported by these results, provided that preventive maintenance intervals (180-day projector replacement, periodic coolant conduit inspection) are adhered to.

6.2 The lattice projectors are the engine's wear item. Their 180-day replacement interval is confirmed as appropriate with a 2:1 margin. The coolant system's deposit formation is a long-term concern that should be monitored.

6.3 I am satisfied that the Mark-I is ready for the fleet it is being asked to support. It is not a fragile instrument — it is a working engine that will endure hard use and bring its crews home. That was always the design intent.

---

*Marcus Webb*
*Test Director, FTF-1*
*End of Report TFA-STR-2128-001*
