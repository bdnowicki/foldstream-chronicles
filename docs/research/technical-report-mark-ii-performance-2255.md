---
title: "Mark-II Foldstream Engine: Five-Year Operational Performance Review"
type: technical-report
universe: "The Foldstream Epoch"
era: "Expansion"
date_in_universe: "15 December 2255 STC"
author_in_universe: "TFA Engineering Division, Performance Analysis Branch"
journal: "TFA Technical Report Series, TFA-TR-2255-0178"
word_count_target: 1200
cross_references:
  - research/lab-notebook-kowalski-resonance-2242.md
  - research/paper-mark-iii-exotic-matter-efficiency-2358.md
---

# Mark-II Foldstream Engine: Five-Year Operational Performance Review

**Report Number:** TFA-TR-2255-0178
**Classification:** RESTRICTED (declassified 2282)
**Prepared by:** Performance Analysis Branch, TFA Engineering Division
**Date:** 15 December 2255 STC

---

## 1. Summary

The Mark-II Foldstream Engine was certified in 2248 and entered fleet service in 2250. This report reviews five years of operational performance data from the 28 Mark-II-equipped vessels currently in TFA service.

## 2. Fleet Status

As of December 2255, the Mark-II fleet comprises:

| Vessel Class | Count | Primary Role |
|---|---|---|
| Sentinel-class Frigate | 14 | Patrol, escort |
| Bulwark-class Cruiser | 6 | Fleet combat |
| Compact-class Transport | 5 | Inter-colonial transport |
| Other (various) | 3 | Special operations |
| **Total** | **28** | |

Cumulative operational data: 3,847 fold transits, 142,000 lightyears traversed, 965,000 grams of exotic matter consumed.

## 3. Performance Against Specification

### 3.1 Effective Velocity

| Metric | Specification | Observed Mean | Range |
|---|---|---|---|
| Sustained cruise velocity | 25c | 24.7c | 23.8c – 25.4c |
| Maximum burst velocity | 30c (not recommended) | 29.1c | 27.4c – 30.8c |

Mean cruise velocity is 1.2% below specification. The deficit is attributable to conservative navigation practices — most captains operate at 98-99% of rated power as a precaution. Two vessels have exceeded the specified 25c during emergency transits, reaching 25.4c without incident.

### 3.2 Exotic Matter Consumption

| Metric | Specification | Observed Mean | Range |
|---|---|---|---|
| Consumption rate (cruise) | 6.8 g/ly | 6.83 g/ly | 6.51 – 7.24 g/ly |
| Consumption rate (burst) | 8.5 g/ly | 8.72 g/ly | 8.14 – 9.31 g/ly |

Mean cruise consumption is within 0.4% of specification — excellent agreement. However, the range of observed values (6.51–7.24 g/ly) is wider than expected. Analysis of outlier transits reveals three contributing factors:

1. **Corridor stability** (accounting for 40% of variance): transits through less stable corridors consume more fuel due to envelope geometry corrections.
2. **Exotic matter purity** (30% of variance): Grade B fuel increases consumption by 1.7% compared to Grade A, consistent with Nexus purity standards data.
3. **SMLC-III calibration state** (30% of variance): engines with recently recalibrated containment systems perform measurably better than those approaching their 5,000-hour calibration interval.

### 3.3 Cooldown Period

| Metric | Specification | Observed Mean | Range |
|---|---|---|---|
| Cooldown period | 36 hours | 36.4 hours | 34.2 – 41.8 hours |

Mean cooldown is within specification. The extended cooldowns (38-42 hours) occur after high-intensity transits where the SMLC-III thermal load exceeds the nominal cooling curve. Reducing post-transit thermal load through improved heat exchangers could bring all cooldowns within 36 hours.

### 3.4 Fold Range

| Metric | Specification | Observed Mean | Maximum Achieved |
|---|---|---|---|
| Maximum fold range | 50 ly per sequence | 48.3 ly | 51.2 ly |

Mean range is 3.4% below specification. The maximum achieved range (51.2 ly, TFS *Resolute* during tactical exercise) confirms that the engine is capable of exceeding specification under optimal conditions. The sub-specification mean reflects operational practice: most transits target destinations well within maximum range, and navigators do not push to the range limit.

### 3.5 Reliability

| Metric | Value |
|---|---|
| Total fold initiations attempted | 3,892 |
| Successful initiations | 3,847 (98.8%) |
| Failed initiations (safe abort) | 44 (1.1%) |
| Emergency terminations during transit | 1 (0.03%) |
| Containment alarms (non-critical) | 23 |
| Containment failures | 0 |
| Hull loss | 0 |

The 98.8% initiation success rate is acceptable but below the Mark-I's 99.4% rate. Analysis of the 44 failed initiations:

- 18: exotic matter feed system timing errors (firmware issue, corrected in patch FW-2253-04)
- 12: SMLC-III thermal pre-check failure (conservative; most were unnecessary aborts)
- 8: fold corridor hazard detection (appropriate safety response)
- 6: unknown cause (under investigation)

The single emergency termination (TFS *Kepler*, 15 August 2255) was triggered by a gravitational anomaly in the Epsilon Eridani corridor. The engine performed an automatic safe shutdown. No damage, no injuries. The anomaly has been added to the navigation hazard database.

## 4. Comparative Analysis: Mark-II vs. Mark-I

| Parameter | Mark-I | Mark-II | Improvement |
|---|---|---|---|
| Effective velocity | 8c | 25c | 3.1x |
| Maximum range | 15 ly | 50 ly | 3.3x |
| Cooldown | 72 hr | 36 hr | 2.0x |
| Consumption | 2.3 g/ly | 6.8 g/ly | -2.96x (worse) |
| Initiation time | 270 sec | 135 sec | 2.0x |
| Transit time Sol-Proxima | 21 days | 4 days | 5.25x |

The Mark-II is faster and longer-ranged in every dimension except fuel economy. The 2.96x consumption increase is the engine's primary strategic liability. A round-trip Sol-to-Gliese 667 C transit (47.2 ly) consumes 321 grams of exotic matter in a Mark-II — nearly 40% of a Crucible station's annual output.

At current fleet levels and transit rates, the Mark-II fleet consumes approximately 190 grams of exotic matter per year — roughly a third of total annual production. Planned fleet expansion to 50 Mark-II vessels (projected by 2270) would consume approximately 340 grams per year — over half of projected production. This consumption trajectory is unsustainable without new Crucible stations or significant efficiency improvements.

## 5. Recommendations

1. **Firmware update deployment:** Push FW-2253-04 to all Mark-II vessels to resolve feed timing errors
2. **Calibration interval reduction:** Reduce SMLC-III calibration interval from 5,000 hours to 4,000 hours to maintain peak performance
3. **Heat exchanger upgrade:** Install improved post-transit heat exchangers to reduce extended cooldown incidence
4. **Consumption reduction research:** Prioritize resonant stabilization research (currently classified) for potential consumption improvement
5. **Fleet planning caution:** Revise fleet expansion projections to account for exotic matter consumption constraints
6. **Navigation database update:** Incorporate all 3,847 transit datasets into corridor stability models

---

*TFA Technical Report Series, TFA-TR-2255-0178. Declassified 2282.*

[See: research/lab-notebook-kowalski-resonance-2242.md]
[See: research/paper-mark-iii-exotic-matter-efficiency-2358.md]
