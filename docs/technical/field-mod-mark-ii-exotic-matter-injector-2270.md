---
title: "Field Modification: Mark-II EM Injector Efficiency Upgrade (FM-2270-009)"
type: technical
universe: "The Foldstream Epoch"
era: "Fracture Era"
date_in_universe: "18 August 2270 STC"
author_in_universe: "TFA Engineering Corps, Advanced Propulsion Division"
word_count_target: 1000
classification: "RESTRICTED"
cross_references:
  - technical/mark-ii-operations-manual.md
  - technical/exotic-matter-handling.md
  - technical/design-doc-mark-ii-upgrade-path-2240.md
---

# FIELD MODIFICATION NOTICE

**FM Number:** FM-2270-009
**Title:** Mark-II Exotic Matter Injector Efficiency Upgrade
**Priority:** RECOMMENDED
**Applicable Vessels:** All Mark-II equipped vessels
**Issued by:** TFA Engineering Corps, Advanced Propulsion Division
**Date:** 18 August 2270 STC
**Compliance Deadline:** Next scheduled engine overhaul

---

## 1. Background

1.1 The Mark-II Foldstream Engine consumes 6.8 grams of exotic matter per lightyear — nearly three times the Mark-I's 2.3 grams. This consumption rate was identified as the Mark-II's most significant strategic vulnerability during the design phase and has been confirmed as such during 22 years of operational service.

1.2 The post-war fleet expansion and the ongoing cold peace have increased exotic matter demand. Every gram saved per lightyear translates directly to either additional transit capacity or strategic reserve growth. The IRA projects a consumption-production gap within 10 years unless consumption is reduced or production expanded.

1.3 Advanced Propulsion Division has developed an upgraded exotic matter injector for the Mark-II that reduces consumption from 6.8 to approximately 6.3 grams per lightyear — a 7.4% improvement. While modest in percentage terms, across the 55-vessel Mark-II fleet, this saves approximately 15–20 grams per year of fleet-wide exotic matter consumption.

---

## 2. Technical Description

### 2.1 The Injector's Role

2.1.1 The exotic matter injector meters the flow of exotic matter from the reserve tanks to the annihilation chamber. The precision of this metering directly affects fold efficiency — exotic matter that is injected too fast or too slow relative to the optimal streaming rate is partially wasted (annihilated without contributing to fold geometry).

2.1.2 The original Mark-II injector (designated EMI-200) uses a mechanically actuated metering valve. The valve's response time — the time between a commanded flow rate change and the actual flow rate reaching the commanded value — is approximately 8 milliseconds.

### 2.2 The Upgrade

2.2.1 The upgraded injector (designated EMI-200R) replaces the mechanical metering valve with a magnetically actuated valve. The magnetic actuation eliminates mechanical friction and reduces response time to approximately 1.5 milliseconds.

2.2.2 The faster response time allows the injector to track the optimal flow rate profile more precisely, reducing the "waste fraction" — exotic matter that is annihilated at suboptimal timing. The waste fraction drops from approximately 8% (EMI-200) to approximately 1.5% (EMI-200R).

### 2.3 Performance Impact

| Parameter | EMI-200 (Original) | EMI-200R (Upgraded) |
|---|---|---|
| Metering valve type | Mechanical | Magnetic |
| Response time | 8 ms | 1.5 ms |
| Waste fraction | ~8% | ~1.5% |
| EM consumption (per ly) | 6.8 g | ~6.3 g |
| Power consumption | 200 W | 350 W |
| Mass | 45 kg | 48 kg |

---

## 3. Materials Required

| Item | Quantity | Specification |
|---|---|---|
| EMI-200R Injector Assembly | 1 | TFA-EMI-200R |
| Magnetic valve controller | 1 | TFA-MVC-200R |
| Feed conduit adapter | 1 | TFA-FCA-200R (adapts EMI-200R to existing feed conduit) |
| Calibration standard | 1 | TFA-CAL-EM-200R |

---

## 4. Installation Procedure

**Estimated time:** 6 hours (2-person team)
**Prerequisites:** Engine in cooldown state (minimum 36 hours). Exotic matter feed system depressurized. SMLC annihilation chamber verified empty.

1. Depressurize exotic matter feed system (follow standard EM feed shutdown procedure)
2. Verify annihilation chamber empty (dual-person verification required)
3. Disconnect EMI-200 from feed conduit (2 coupling points, upper and lower)
4. Disconnect EMI-200 power and data cables
5. Remove EMI-200 from mounting bracket (4 fasteners)
6. Install feed conduit adapter (TFA-FCA-200R) on existing conduit connections
7. Mount EMI-200R on mounting bracket (same 4 fastener points; adapter spacer included in kit)
8. Connect EMI-200R to feed conduit via adapter
9. Connect power cable (350 W — verify power bus capacity)
10. Connect data cable to engine control computer
11. Install magnetic valve controller in engine control cabinet (single rack slot)
12. Connect controller to EMI-200R and engine control computer
13. Repressurize feed system (follow standard EM feed startup procedure)
14. Calibrate EMI-200R using calibration standard:
    a. Command known flow rates (10%, 25%, 50%, 75%, 100% of rated maximum)
    b. Measure actual flow rate using calibration standard
    c. Adjust controller parameters until measured flow rate is within 0.1% of commanded rate at all test points
15. Record calibration data and installation details in engine maintenance log

---

## 5. Acceptance Criteria

| Parameter | Requirement |
|---|---|
| Flow rate accuracy | Within 0.1% of commanded value at all test points |
| Response time | <2 ms (measured from command to 90% of target flow rate) |
| Leak test | Zero leakage at 120% rated feed pressure |
| Power draw | <400 W at full flow rate |

---

## 6. Operational Notes

6.1 The EMI-200R is a direct replacement for the EMI-200 and requires no changes to operating procedures. The engineering watch officer and fold transit crew will not notice any difference in engine behavior.

6.2 The consumption reduction (6.8 to 6.3 g/ly) applies to sustained cruise at 25c. At reduced velocities (which some freight operations use), the savings are proportionally smaller.

6.3 The EMI-200R uses a magnetically actuated valve that is sensitive to strong external magnetic fields. If the vessel operates interdiction equipment, the EMI-200R must be electromagnetically shielded (shielding kit TFA-SHIELD-EMI-200R, ordered separately). Without shielding, interdiction field activation can cause injector flow rate fluctuations.

6.4 The removed EMI-200 should be retained as a spare. In the event of EMI-200R failure, the original injector can be reinstalled as a field expedient, restoring the vessel to original Mark-II specifications.

---

## 7. Safety

> **WARNING:** Exotic matter feed system work requires the annihilation chamber to be verified empty by two qualified personnel. Do not rely on feed system depressurization alone — a residual charge of exotic matter in the chamber or conduit is lethal if disturbed.

> **CAUTION:** The EMI-200R magnetic valve contains a permanent magnet assembly. Keep ferromagnetic tools at least 30 cm from the valve during installation.

---

*Authorized by: Senior Engineer Calloway (Consulting), Advanced Propulsion Division*
*End of FM-2270-009*
