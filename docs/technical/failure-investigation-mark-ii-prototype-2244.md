---
title: "Failure Investigation: Mark-II Engine Prototype Catastrophic Containment Loss"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "15 June 2244 STC"
author_in_universe: "TFA Engineering Corps, Advanced Propulsion Division"
word_count_target: 1500
classification: "RESTRICTED"
cross_references:
  - technical/mark-ii-operations-manual.md
  - technical/incident-report-mark-ii-prototype-failure.md
  - technical/technical-bulletin-mark-ii-harmonic-resonance.md
  - technical/design-doc-mark-ii-upgrade-path-2240.md
---

# FAILURE INVESTIGATION REPORT

**Report Number:** TFA-FIR-2244-001
**Subject:** Mark-II Foldstream Engine Prototype — Catastrophic Containment Loss During Ground Test
**Date of Incident:** 22 March 2244 STC
**Location:** Foldstream Test Facility (FTF-1), Earth-Sun L2
**Classification:** Level 4 — Catastrophic (test facility damage; no personnel casualties)
**Casualties:** None (unmanned test; facility evacuated per protocol)
**Investigating Authority:** TFA Engineering Corps, Advanced Propulsion Division
**Report Date:** 15 June 2244 STC

---

## 1. Summary

1.1 On 22 March 2244, the Mark-II Foldstream Engine prototype (serial P-MK2-001) suffered a catastrophic containment loss during ground test sequence GT-047 at Foldstream Test Facility FTF-1. The SMLC-III containment system failed, resulting in the annihilation of 0.8 grams of exotic matter in the test chamber. The energy release (approximately 400 tonnes TNT equivalent) destroyed the test chamber, the prototype engine, and caused significant damage to the surrounding facility.

1.2 No personnel were injured. FTF-1 protocols require full facility evacuation during containment stress tests.

---

## 2. Background

2.1 The Mark-II engine program entered ground testing in January 2243. By March 2244, the prototype had completed 46 successful ground test sequences, including 12 static containment tests, 18 micro-fold generation tests, and 16 thermal endurance tests.

2.2 Test sequence GT-047 was the first full-power containment stress test — designed to push the SMLC-III to 95% of its rated containment capacity to verify the system's margins and characterize its behavior under extreme load.

---

## 3. Sequence of Events

| Time (STC) | Event |
|---|---|
| 0800 | Test team completes facility evacuation. Test director confirms clear |
| 0815 | SMLC-III powered to nominal containment level. 0.8 grams exotic matter loaded in annihilation chamber |
| 0820 | Active feedback system enabled. All 2,048 sensors reporting nominal |
| 0830 | Containment stress ramp begins: increasing exotic matter feed rate to raise containment loading |
| 0845 | Containment loading reaches 50% of rated capacity. All parameters nominal |
| 0900 | Containment loading reaches 75%. Active feedback system correcting minor variances normally |
| 0912 | Containment loading reaches 85%. Layer 3 variance increases to 0.002% — feedback system corrects |
| 0918 | Containment loading reaches 90%. Layer 3 and Layer 5 variances oscillating at 0.001–0.003% |
| 0920 | **Oscillation frequency locks to 47.3 Hz** |
| 0920:05 | Variances begin escalating. Layer 3: 0.005%. Layer 5: 0.004% |
| 0920:15 | Variances exceed CRITICAL threshold. Automated shutdown initiates |
| 0920:18 | **Automated shutdown fails** — feedback system override prevents clean shutdown |
| 0920:25 | Layer 3 variance exceeds 0.05%. EMERGENCY alarm |
| 0920:28 | **Containment breach. 0.8 grams exotic matter annihilates** |
| 0920:28 | Test chamber destroyed. Facility section C severely damaged |

---

## 4. Root Cause Analysis

### 4.1 The Harmonic Resonance

4.1.1 Post-incident analysis of the high-speed telemetry (transmitted in real-time before the test chamber was destroyed) revealed that the containment failure was caused by a harmonic resonance between the SMLC-III active feedback system and the containment lattice's natural mechanical resonant frequency.

4.1.2 At 90% containment loading, the feedback system's correction cycle synchronized with the lattice's third harmonic mode at 47.3 Hz. Each correction added energy to the oscillation rather than removing it. The oscillation amplitude doubled every 2 seconds — escalating from normal variance to containment breach in approximately 13 seconds.

4.1.3 This is the same resonance mechanism later identified in the TFS *Vanguard* operational failure of 2247. The ground test failure is the first documented observation of this phenomenon. [See: technical/technical-bulletin-mark-ii-harmonic-resonance.md]

### 4.2 Automated Shutdown Failure

4.2.1 The automated shutdown should have terminated the test when containment variance exceeded CRITICAL threshold (0.01%). However, the active feedback system's software architecture treated the shutdown command as a "correction request" — it attempted to correct the containment variance rather than terminate operation.

4.2.2 The shutdown command and the feedback correction command used the same software interface. When the shutdown was issued at 0920:15, the feedback system interpreted it as an instruction to reduce variance — and applied additional corrections. These corrections, arriving at the resonant frequency, amplified the oscillation further.

4.2.3 The shutdown failure was a software architecture error, not a hardware failure.

---

## 5. Findings

5.1 **Primary finding:** The Mark-II SMLC-III active feedback system can enter a harmonic resonance condition at high containment loading (>85%) that causes the feedback system to amplify rather than dampen lattice variance.

5.2 **Secondary finding:** The automated shutdown system shares a software interface with the feedback correction system, causing shutdown commands to be processed as correction inputs during a resonance event.

5.3 **Tertiary finding:** The resonance condition was not predicted by the SMLC-III theoretical models, which assumed linear feedback dynamics. The resonance is a nonlinear phenomenon that only manifests at high containment loading — explaining why it was not observed in the first 46 test sequences, which did not exceed 80% loading.

---

## 6. Recommendations

6.1 **Separate shutdown pathway:** Implement a hardware shutdown circuit that bypasses the software feedback system entirely. The hardware circuit must be capable of de-energizing all 7 SMLC-III layers within 0.5 seconds, independent of any software process.

6.2 **Harmonic resonance investigation:** Conduct a comprehensive analysis of SMLC-III resonant modes and develop countermeasures. At minimum, the feedback system must include:
- Resonance detection (spectral analysis of correction signals)
- Automatic desynchronization (randomization of correction timing when resonance is detected)
- Gain limiting (cap the maximum energy that the feedback system can inject at any frequency)

6.3 **Containment loading limit:** Until countermeasures are verified, limit SMLC-III containment loading to 80% of rated capacity during all ground and flight tests.

6.4 **Software architecture review:** Commission an independent review of the SMLC-III software architecture to identify other cases where safety commands might be processed as operational inputs.

---

## 7. Impact on Mark-II Program

7.1 The Mark-II certification timeline is delayed by an estimated 2–4 years pending resolution of the harmonic resonance issue. Original certification target was 2246; revised target is 2248.

7.2 Prototype P-MK2-001 was destroyed. Construction of P-MK2-002 authorized, incorporating Recommendation 6.1 (hardware shutdown) from the outset.

7.3 FTF-1 Section C repairs estimated at 12 months and 800 million credits.

7.4 Despite the setback, the Mark-II program remains viable. The harmonic resonance is a solvable engineering problem — not a fundamental physics barrier. The resonance manifests only under specific conditions (high loading, synchronized variance in 3+ layers) and can be prevented with appropriate detection and countermeasures.

---

*Investigating Officer: Senior Engineer Kaia Strand-Webb, Advanced Propulsion Division*
*Reviewed by: Chief Engineer Akira Tanaka, FTF-1 Director*
*End of Report TFA-FIR-2244-001*
