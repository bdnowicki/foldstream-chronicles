---
title: "Field Modification: Mark-III Early Production Run Corrections"
document_type: field_modification
modification_id: JEC-FM-2360-001
classification: INTERNAL — JOINT ENGINEERING DIVISION
date_issued: 22 January 2360 STC
issuing_authority: Joint Engineering Division, Mark-III Production Program
applicable_systems: Mark-III Foldstream Engine, Production Lots 1–4 (serial numbers MIII-001 through MIII-013)
in_universe_author: Chief Engineer Ronan Calloway
keywords: [Mark-III, field modification, early production, corrections, RMLC, resonant streaming]
---

# FIELD MODIFICATION JEC-FM-2360-001

## Mark-III Early Production Run Corrections

**Date Issued:** 22 January 2360 STC
**Applicable Engines:** Mark-III serial numbers MIII-001 through MIII-013

---

## 1. Overview

Five years of Mark-III operational service (certification 2355, first deployment 2356) have identified a collection of minor issues specific to the first 13 production engines. These issues do not individually warrant safety alerts but collectively require a coordinated field modification to bring early production engines to current production standards.

This field modification consolidates 7 individual corrections into a single maintenance action, minimizing vessel downtime.

## 2. Corrections

### Correction 1: RMLC Layer 6–8 Coil Replacement
**Issue:** NTX-7 alloy calibration drift (ref: JEC-SA-2358-002)
**Fix:** Replace NTX-7 coils in lattice layers 6, 7, and 8 with re-annealed NTX-7A coils. NTX-9 coils will be installed when available (estimated 2362); NTX-7A is the interim solution.
**Time:** 18 hours per engine

### Correction 2: Fold Geometry Shaping Coil Alignment
**Issue:** Production lots 1–2 (MIII-001 through MIII-006) have primary shaping coils aligned to a tolerance of +/- 0.15mm. Current production standard is +/- 0.08mm. The looser tolerance does not affect safety but reduces resonant streaming efficiency by 0.5–1.2%.
**Fix:** Realign primary shaping coils to current tolerance standard.
**Time:** 12 hours per engine (lots 1–2 only)

### Correction 3: Emergency Jettison Actuator Spring Rate
**Issue:** The emergency exotic matter jettison actuator in lots 1–3 uses a spring with a rate of 4,200 N/m. Testing revealed that at the extreme low end of operating temperature (-35C), the spring response time degrades from 0.08 seconds to 0.11 seconds. Current production uses a 4,800 N/m spring rated to -50C.
**Fix:** Replace jettison actuator springs.
**Time:** 4 hours per engine (lots 1–3 only)

### Correction 4: Containment Chamber Thermal Sensor Calibration
**Issue:** Thermal sensors in the RMLC containment chamber of all 13 engines read 0.3–0.8K higher than actual temperature. This is caused by a manufacturing defect in the sensor mounting brackets that conducts heat from the chamber wall to the sensor tip. The error is small but accumulates in the thermal management system's control loop, causing unnecessary coolant cycling.
**Fix:** Install insulated sensor mounting brackets (production standard since lot 5).
**Time:** 6 hours per engine

### Correction 5: Firmware Update — Resonant Streaming Controller
**Issue:** Firmware version 3.1.x (installed on lots 1–4) has a minor timing error in the resonant streaming feedback loop that causes a 0.002 Hz oscillation in the streaming frequency. The oscillation is below the alarm threshold and has no safety impact, but it reduces exotic matter efficiency by approximately 0.3%.
**Fix:** Update to firmware version 3.2.3.
**Time:** 2 hours per engine (includes recalibration)

### Correction 6: Coolant Line Routing
**Issue:** Lots 1–2 have the secondary coolant return line routed within 8cm of the primary exotic matter feed line. Thermal cross-talk between these lines is negligible under normal operations but could cause feed rate oscillation during high-demand fold initiation. Current production routes these lines with a minimum 20cm separation.
**Fix:** Re-route secondary coolant return line.
**Time:** 8 hours per engine (lots 1–2 only)

### Correction 7: FEMS-600 Boom Sensor Wiring
**Issue:** Three of the 12 boom-mounted FEMS-600 sensors on engines MIII-003 and MIII-007 use non-standard wiring harnesses that are 15% more susceptible to electromagnetic interference from the RMLC field. Under normal conditions this has no measurable effect; during resonant streaming at full power, the affected sensors show a 0.5% increase in measurement noise.
**Fix:** Replace wiring harnesses with standard production specification.
**Time:** 3 hours per engine (MIII-003 and MIII-007 only)

## 3. Combined Maintenance Schedule

| Engine | Applicable Corrections | Total Downtime |
|---|---|---|
| MIII-001 through MIII-002 | All 7 | 53 hours |
| MIII-003 | 1, 3, 4, 5, 7 | 33 hours |
| MIII-004 through MIII-006 | 1, 2, 3, 4, 5 | 42 hours |
| MIII-007 | 1, 4, 5, 7 | 29 hours |
| MIII-008 through MIII-013 | 1, 4, 5 | 26 hours |

## 4. Scheduling

All modifications shall be completed during each vessel's next scheduled maintenance period or within 12 months, whichever comes first. The Mark-III Production Program will provide modification kits (parts, firmware, and installation instructions) to each vessel's engineering team 30 days in advance of the scheduled maintenance period.

Vessels currently on extended deployment (specifically *Farthest Shore*, currently in deep space) will receive modifications upon return to a maintenance facility.

## 5. Note from Chief Engineer Calloway

Every new engine generation has teething problems. The Mark-I had fold envelope oscillation. The Mark-II had thermal exceedance. The Mark-III has these. None of these corrections address safety-critical issues — they are refinements that bring early production units to the standard we established once we had operational data to learn from.

I am satisfied that all 13 early production engines are safe to operate pending these modifications. I am not satisfied that they are operating at the standard I intended, which is why we are fixing them.

— R. Calloway

---

*Filed under: Joint Engineering Division Field Modification Archive*
*[See: technical/mark-iii-technical-brief.md]*
*[See: technical/safety-alert-mark-iii-calibration-drift-2358.md]*
