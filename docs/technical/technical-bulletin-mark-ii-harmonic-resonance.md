---
title: "Technical Bulletin: Mark-II Harmonic Resonance Anomaly in SMLC-III Active Feedback System"
type: technical
universe: "The Foldstream Epoch"
era: "Fracture Era"
date_in_universe: "28 February 2255 STC"
author_in_universe: "TFA Engineering Corps, Advanced Propulsion Division"
word_count_target: 1500
classification: "RESTRICTED"
cross_references:
  - technical/mark-ii-operations-manual.md
  - technical/incident-report-mark-ii-prototype-failure.md
  - technical/engineering-study-fold-envelope-failure-modes.md
  - technical/safety-bulletin-fold-envelope-collapse.md
---

# TECHNICAL BULLETIN: Mark-II Harmonic Resonance Anomaly in SMLC-III Active Feedback System

**Bulletin Number:** TFA-TB-2255-008
**Priority:** CRITICAL
**Distribution:** RESTRICTED — All vessels operating Mark-II Foldstream Engines
**Issued by:** TFA Engineering Corps, Advanced Propulsion Division
**Date:** 28 February 2255 STC
**Supersedes:** TFA-TB-2253-014 (interim advisory)

---

## 1. Summary

1.1 This bulletin describes a confirmed anomaly in the Mark-II Foldstream Engine's SMLC-III active feedback system that can, under specific conditions, produce a harmonic resonance in the containment lattice. The resonance causes the feedback system to amplify rather than dampen lattice variance — the opposite of its intended function. If unchecked, the resonance escalates to containment failure within 15–45 seconds.

1.2 This anomaly was the root cause of the TFS *Vanguard* catastrophic failure on 18 March 2247, which killed 6 crew members. [See: technical/incident-report-mark-ii-prototype-failure.md]

1.3 A hardware cascade limiter and software filter have been developed to prevent the resonance from developing. This bulletin mandates installation of both countermeasures on all Mark-II vessels.

---

## 2. Technical Description

### 2.1 The SMLC-III Active Feedback System

2.1.1 The Mark-II engine's SMLC-III containment system uses a 7-layer magnetic lattice with an active feedback loop. The feedback loop consists of 2,048 sensors distributed across all 7 layers, continuously measuring magnetic field strength and containment variance. The feedback controller adjusts the magnetic coil currents in real time to maintain containment — a significant advancement over the Mark-I's passive SMLC-II system.

2.1.2 Under normal conditions, the active feedback system reduces containment variance by a factor of 10 compared to the SMLC-II. This improved containment enables the Mark-II's higher streaming rates and shorter fold initiation time.

### 2.2 The Harmonic Resonance Mechanism

2.2.1 The anomaly occurs when the feedback system's correction cycle aligns with a natural resonant frequency of the magnetic lattice. The 7-layer SMLC-III has several natural resonant modes — frequencies at which mechanical and electromagnetic oscillations reinforce each other. Under normal operation, the feedback system's correction timing is asynchronous with these modes, and resonance does not develop.

2.2.2 The trigger condition: when exactly 3 non-adjacent layers simultaneously experience variance events within a 0.8-second window, the feedback controller's correction algorithm enters a synchronized correction cycle. This synchronized cycle happens to match the lattice's third harmonic mode (approximately 47.3 Hz).

2.2.3 Once synchronized, each correction cycle adds energy to the resonance rather than removing it. The feedback system is attempting to correct the variance — but its corrections arrive at precisely the wrong time, amplifying the oscillation.

2.2.4 The resonance escalation timeline:

| Time (from onset) | Containment Variance | Alarm Level | Status |
|---|---|---|---|
| 0 seconds | 0.001% (normal) | ADVISORY | Resonance begins; not yet detectable by crew |
| 5 seconds | 0.003% | CAUTION | Crew may notice oscillating readings |
| 10 seconds | 0.008% | WARNING | Resonance pattern visible on containment displays |
| 15 seconds | 0.015% | CRITICAL | Fold termination required |
| 25 seconds | 0.04% | CRITICAL (escalating) | Jettison should be considered |
| 35–45 seconds | 0.05%+ | EMERGENCY | Containment breach imminent |

### 2.3 Why This Was Not Detected in Testing

2.3.1 The trigger condition — simultaneous variance events in 3 non-adjacent layers within 0.8 seconds — has an extremely low probability per fold sequence (estimated 1 in 50,000). The Mark-II prototype testing program conducted approximately 400 fold sequences before certification. The probability of encountering the trigger during testing was approximately 0.8%.

2.3.2 The resonance also does not occur in static containment tests (no fold transit). It requires the dynamic conditions of fold streaming — where the containment lattice is under continuous load from the fold envelope's energy throughput — to create the conditions where the feedback cycle can synchronize.

2.3.3 TFS *Vanguard* encountered the trigger condition during fold sequence 203 — the 203rd operational fold transit of the Mark-II fleet. Statistically, this was within expected bounds for first occurrence.

---

## 3. The Vanguard Incident (Summary)

3.1 On 18 March 2247, TFS *Vanguard* (first Mark-II operational vessel) experienced the harmonic resonance during a routine transit. The containment variance escalated from ADVISORY to EMERGENCY in approximately 40 seconds. The crew executed emergency jettison at the 35-second mark, but the resonance had already caused partial containment breach. Six crew members in the engineering section were killed by the energy release preceding jettison.

3.2 The investigation initially attributed the failure to a manufacturing defect in the SMLC-III unit. It was not until 2253, after 3 additional non-fatal resonance events (detected and terminated before escalation), that the pattern was recognized as a systemic design vulnerability.

---

## 4. Countermeasures

### 4.1 Hardware: Cascade Limiter

4.1.1 The cascade limiter is a hardware device installed between the feedback controller and the SMLC-III coil power supply. It monitors the feedback correction signal for harmonic content and blocks any correction that would add energy at the identified resonant frequencies.

| Parameter | Value |
|---|---|
| **Designation** | CL-7 Cascade Limiter |
| **Function** | Filters feedback correction signals to remove resonant frequency components |
| **Blocked frequencies** | 44–51 Hz (encompassing the 3rd harmonic mode and adjacent modes) |
| **Installation location** | Feedback controller output bus (within the engine control cabinet) |
| **Installation time** | 4 hours (requires engine shutdown; no hull work) |
| **Weight** | 12 kg |
| **Power draw** | Negligible (passive filtering with active monitoring) |

4.1.2 The CL-7 does not degrade normal feedback performance. Outside the blocked frequency range, the feedback system operates identically to the original design. Within the blocked range, the feedback system effectively reverts to passive containment — still safe, though with reduced correction capability for that specific oscillation mode.

### 4.2 Software: Resonance Detection Filter

4.2.1 The resonance detection filter is a software update to the feedback controller's operating firmware. It continuously monitors the feedback correction signal's spectral content and triggers an alert if harmonic buildup is detected at any natural resonant frequency — not just the known 47.3 Hz mode.

4.2.2 If harmonic buildup is detected, the filter:
1. Alerts the CE's console (RESONANCE ADVISORY alarm)
2. Temporarily desynchronizes the feedback cycle by introducing a random 0.1–0.5 second delay
3. Logs the event for analysis

4.2.3 The software filter provides defense-in-depth beyond the hardware limiter. The hardware blocks the known resonant frequency; the software detects resonance at any frequency, including modes not yet identified.

### 4.3 Installation Requirements

| Countermeasure | Installation Deadline | Installation Authority |
|---|---|---|
| CL-7 Cascade Limiter (hardware) | Within 60 days of this bulletin for all operational Mark-II vessels | TFA-certified Mark-II maintenance facility |
| Resonance Detection Filter (software) | Within 30 days of this bulletin | Shipboard CE (firmware update package distributed with this bulletin) |

> **MANDATORY COMPLIANCE:** No Mark-II vessel may initiate fold transit without the software filter installed. The CL-7 hardware installation may be deferred up to 60 days provided the software filter is installed and operational. After 60 days, both countermeasures are required for fold transit authorization.

---

## 5. Interim Operating Restrictions

5.1 Until both countermeasures are installed, the following interim restrictions apply to all Mark-II vessels:

| Restriction | Rationale |
|---|---|
| Maximum fold transit duration: 70% of rated range | Reduces the probability of encountering the trigger condition |
| Continuous manual monitoring of containment displays by CE or designated watch | Ensures fastest possible human response to resonance onset |
| Emergency jettison drill before every fold transit | Maintains crew readiness for the 15-second response window |

---

## 6. Verification

6.1 After CL-7 installation, the CE must conduct the following verification:

1. Power up the feedback system in test mode
2. Inject a synthetic 47.3 Hz signal into the feedback controller input
3. Verify that the CL-7 blocks the signal (output amplitude <5% of input)
4. Verify that a non-resonant signal (e.g., 30 Hz) passes through unchanged
5. Record verification results in the engine maintenance log

6.2 After software filter installation, the CE must conduct:

1. Inject a synthetic resonance pattern into the feedback monitoring system
2. Verify that RESONANCE ADVISORY alarm triggers within 2 seconds
3. Verify that the desynchronization delay activates
4. Record verification results

---

## 7. Reporting

7.1 Any vessel that experiences a resonance event (RESONANCE ADVISORY alarm or manual detection of oscillating containment readings) must report the event to Advanced Propulsion Division within 48 hours via QEC or courier.

7.2 Report must include: vessel name, date/time, fold transit parameters, Penumbra sensor data (if equipped), containment alarm log, and crew actions taken.

---

*End of Bulletin TFA-TB-2255-008*
