---
title: "Safety Alert: Mark-III Foldstream Engine Calibration Drift in RMLC Harmonic Stabilization"
document_type: safety_alert
alert_id: JEC-SA-2358-002
classification: PRIORITY TWO — CALIBRATION ADVISORY
date_issued: 14 September 2358 STC
issuing_authority: Joint TFA-Compact-ORS Engineering Division, Mark-III Production Program
applicable_systems: Mark-III Foldstream Engine, RMLC containment system
applicable_vessels: All Mark-III equipped vessels (13 vessels as of issue date)
supersedes: None
in_universe_author: Chief Engineer Ronan Calloway
keywords: [Mark-III, calibration drift, RMLC, harmonic stabilization, resonant streaming]
---

# SAFETY ALERT JEC-SA-2358-002

## Mark-III RMLC Calibration Drift

### CALIBRATION ADVISORY

**Date Issued:** 14 September 2358 STC
**Issuing Authority:** Joint Engineering Division, Mark-III Production Program

---

## 1. Summary

Following the Mark-III certification trials in 2355 and three years of operational service, telemetry data from all 13 Mark-III vessels in service reveals a consistent pattern of calibration drift in the Resonant Magnetic Lattice Containment (RMLC) system's harmonic stabilization subsystem.

The RMLC's 9-layer containment lattice maintains exotic matter suspension through harmonic stabilization — a technique in which each lattice layer oscillates at a precisely calculated frequency, creating a resonant field pattern that is dramatically more efficient than the static configurations used in SMLC-II and SMLC-III systems. This is the core innovation that makes the Mark-III's superior performance possible.

The drift manifests as a gradual shift in the harmonic relationship between lattice layers 6, 7, and 8. Over approximately 200 hours of cumulative fold transit time, the resonant frequencies of these three layers drift by 0.03–0.05 Hz relative to their calibration baselines. This drift is self-correcting in the short term — the active feedback system compensates — but reduces the overall efficiency of resonant streaming by 2–4%, increasing exotic matter consumption slightly.

More concerning: if the drift accumulates uncorrected over approximately 800 hours of transit, modeling suggests the harmonic relationship could shift past the active feedback system's compensation range, potentially causing a resonance collapse. A resonance collapse would revert the RMLC to an effectively static containment mode — the exotic matter would remain contained, but the engine would lose resonant streaming capability and be forced into conventional streaming, reducing effective velocity from 100c to approximately 30c until recalibration.

**No resonance collapse has occurred.** This alert is precautionary, based on observed drift rates and projected consequences.

## 2. Root Cause

I'll be blunt: this is a materials issue we didn't catch in testing. The magnetic coil alloy used in lattice layers 6 through 8 — a custom niobium-tantalum composite designated NTX-7 — undergoes micro-crystalline realignment under sustained harmonic stress. The realignment subtly changes the coil's electromagnetic response characteristics, causing the frequency drift.

NTX-7 was selected for its exceptional thermal stability, which is why it's only used in the inner layers where thermal loads are highest. The crystalline realignment behavior was not observed during certification trials because the trials never accumulated enough transit hours in a single vessel to trigger it. Real-world operations, particularly aboard *Threshold* and *Farthest Shore*, have exceeded trial transit-hour totals within the first two years of service.

## 3. Mandatory Actions

### 3.1 Recalibration Schedule

All Mark-III vessels shall perform RMLC harmonic recalibration every **150 hours of cumulative fold transit time** (providing a safety margin below the 200-hour drift threshold). Recalibration requires:

- 4 hours of engine downtime
- Access to the Mark-III diagnostic suite (installed on all Mark-III vessels)
- A qualified RMLC technician (certification level 3 or above)

This recalibration can be performed during standard cooldown periods and should not impact operational schedules.

### 3.2 Monitoring Enhancement

All Mark-III vessels shall enable the RMLC Drift Monitor — a diagnostic mode that continuously tracks harmonic frequency relationships across all 9 lattice layers. The Drift Monitor is available in firmware version 3.2.1 (pushed to all vessels via QEC on 10 September 2358). If drift in any layer exceeds 0.04 Hz, an automatic alert is generated.

### 3.3 Material Replacement (Long-Term)

The Joint Engineering Division is developing a replacement alloy — designated NTX-9 — that incorporates crystalline stabilization additives to prevent micro-realignment under harmonic stress. NTX-9 is currently in testing at the Vasquez Institute. Estimated availability for fleet retrofit: 24–36 months.

In the interim, existing NTX-7 coils in layers 6–8 will be replaced with re-annealed NTX-7A coils during each vessel's next scheduled overhaul. Re-annealing resets the crystalline structure, extending the drift-free operational window from 200 to approximately 350 transit hours.

## 4. Technical Notes

I want to be clear about the risk profile here: this is an efficiency and performance issue, not a containment safety issue. Even in a worst-case resonance collapse scenario, the exotic matter remains contained. The RMLC reverts to static mode, the engine loses resonant streaming capability, and you're flying a very expensive Mark-II until the system is recalibrated at a maintenance facility.

Nobody dies. The mission gets inconvenienced. That said, an inconvenienced mission at 1,000 lightyears from Sol could become a very serious problem, which is why we're setting conservative recalibration intervals.

— Chief Engineer Ronan Calloway

## 5. Point of Contact

Chief Engineer Ronan Calloway
Mark-III Production Program
Joint TFA-Compact-ORS Engineering Division
Caledonia Orbital Yards
QEC Channel: JEC-MARKIII-PRIMARY

---

**This alert remains in effect until NTX-9 retrofit is completed fleet-wide.**

*Filed under: Joint Engineering Division Alert Archive, Series 2358*
*[See: technical/mark-iii-technical-brief.md]*
