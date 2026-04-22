---
title: "Safety Alert: Mark-II Foldstream Engine Thermal Exceedance During Extended Operations"
document_type: safety_alert
alert_id: TFA-SA-2255-008
classification: PRIORITY ONE — OPERATIONAL RESTRICTION
date_issued: 15 August 2255 STC
issuing_authority: TFA Engineering Division, Propulsion Systems Branch
applicable_systems: Mark-II Foldstream Engine (all production lots)
applicable_vessels: All Mark-II equipped vessels
supersedes: None
in_universe_author: Senior Engineer Hiroko Taniguchi, Propulsion Systems Branch
keywords: [Mark-II, overheat, thermal management, extended operations, SMLC-III]
---

# SAFETY ALERT TFA-SA-2255-008

## Mark-II Thermal Exceedance During Extended Operations

### OPERATIONAL RESTRICTION

**Date Issued:** 15 August 2255 STC
**Classification:** PRIORITY ONE

---

## 1. Summary of Hazard

Field data from the first 7 years of Mark-II fleet operations (certified 2248) has revealed a thermal management deficiency during extended fold sequences. When a Mark-II engine operates at or above 90% of rated capacity for fold sequences exceeding 40 lightyears, thermal buildup in the fold geometry shaping coils exceeds the rated thermal envelope by 8–15%, approaching the critical threshold for coil deformation.

The SMLC-III containment system's 7-layer magnetic lattice with active feedback is designed to compensate for thermal fluctuations within the rated envelope. However, temperatures exceeding the rated envelope degrade the active feedback loop's response time, creating a window of 0.3–0.8 seconds during which the containment lattice cannot fully compensate for thermal-induced magnetic field drift.

Three incidents have been documented:

1. **TFS *Sentinel***, 4 March 2254: Fold sequence to Epsilon Eridani (10.5 ly at 98% capacity). Thermal exceedance of 9%. Active feedback compensated. No damage.
2. **TFS *Kepler***, 22 November 2254: Extended patrol fold (38 ly at 94% capacity). Thermal exceedance of 12%. Intermittent containment fluctuation detected. Minor exotic matter micro-annihilation event within containment. 0.0001 gram lost. No structural damage.
3. **ORS *Sovereign Reach***, 1 August 2255: Long-range transit (47 ly at 91% capacity). Thermal exceedance of 15%. Containment alarm triggered. Emergency engine shutdown executed at 42 ly into the fold sequence. Vessel completed transit on momentum. Post-transit inspection revealed thermal warping of primary shaping coil #3.

No casualties in any incident. However, the trend is clear: extended high-capacity operations risk thermal-induced containment compromise.

## 2. Root Cause

The Mark-II engine's thermal management system was designed based on the Mark-I's operational profile, which involves shorter fold sequences (maximum 15 lightyears) with longer cooldown periods (72 hours). The Mark-II's extended range (50 lightyears per sequence) and shorter cooldown (36 hours) create sustained thermal loads that exceed the design assumptions of the cooling system.

Specifically, the secondary coolant loop — which removes heat from the fold geometry shaping coils — was sized for fold sequences of up to 35 lightyears. Beyond that distance, the coolant loop cannot reject heat fast enough to maintain thermal equilibrium.

## 3. Mandatory Restrictions

### 3.1 Immediate (Effective Upon Receipt)

1. **All Mark-II vessels** shall limit fold sequences to **35 lightyears maximum** when operating at 85% capacity or above.
2. Fold sequences between 35 and 50 lightyears are permitted only when operating at **70% capacity or below**.
3. **Continuous thermal monitoring** of fold geometry shaping coils is mandatory during all fold sequences exceeding 20 lightyears. Thermal alert threshold set to 85% of rated envelope (reduced from 95%).
4. If thermal exceedance is detected, the commanding officer shall **immediately reduce engine capacity to 60%** or execute emergency fold termination if reduction is insufficient.

### 3.2 Cooldown Extension

For fold sequences exceeding 35 lightyears, the mandatory cooldown period is **extended from 36 hours to 48 hours** to allow complete thermal dissipation.

### 3.3 Engineering Retrofit

The Propulsion Systems Branch is developing an upgraded secondary coolant loop — designated the Enhanced Thermal Management System (ETMS) — rated for sustained 50-lightyear operations at full capacity. Estimated availability: 18 months. Retrofit timeline: 6 months per vessel after ETMS certification.

## 4. Impact Assessment

The operational restriction reduces the practical effective velocity of the Mark-II fleet for long-range transits. Vessels operating at the restricted 35-lightyear maximum will experience approximately 15% longer transit times for journeys exceeding 35 lightyears, due to the need for additional fold sequences and extended cooldown periods.

Military operations planning must account for this restriction. The Engineering Division acknowledges the tactical implications and is prioritizing the ETMS retrofit for military vessels.

## 5. Point of Contact

Senior Engineer Hiroko Taniguchi
Propulsion Systems Branch, TFA Engineering Division
Luna Fleet Command
QEC Channel: TFA-ENG-PROPULSION

---

**This alert remains in effect until the ETMS retrofit is completed fleet-wide.**

**Distribution:** All TFA Fleet Commands, All Mark-II Vessel Commanders, ORS Naval Command (via diplomatic channel), Colonial Compact Defense Force, Nexus Security Division

*Filed under: TFA Safety Alert Archive, Series 2255*
*[See: technical/mark-ii-operations-manual.md]*
*[See: technical/field-mod-mark-ii-containment-coil-2255.md]*
