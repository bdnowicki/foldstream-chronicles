---
title: "Failure Investigation: Fold Torpedo Premature Detonation, Battle of Epsilon Eridani"
type: technical
universe: "The Foldstream Epoch"
era: "Fracture Era"
date_in_universe: "30 August 2264 STC"
author_in_universe: "TFA Weapons Systems Division, Munitions Safety Board"
word_count_target: 1500
classification: "CLASSIFIED"
cross_references:
  - technical/design-doc-fold-torpedo-2260.md
  - technical/weapons-systems-overview.md
  - technical/exotic-matter-handling.md
---

# FAILURE INVESTIGATION REPORT

**Report Number:** TFA-WSD-MSB-2264-002
**Classification:** CLASSIFIED — Weapons Systems Personnel and Flag Officers Only
**Subject:** Fold Torpedo Premature Detonation Aboard TFS *Steadfast*
**Date of Incident:** 17 June 2264 STC
**Location:** Epsilon Eridani system, Battle of Far Haven engagement zone
**Vessel:** TFS *Steadfast* (Bulwark-class Cruiser)
**Casualties:** 31 killed, 47 injured (aboard *Steadfast*)
**Investigating Authority:** TFA Weapons Systems Division, Munitions Safety Board
**Report Date:** 30 August 2264 STC

---

## 1. Summary

1.1 During the Battle of Far Haven (17 June 2264), TFS *Steadfast* attempted to launch a fold torpedo against ORS vessel *Mjolnir*. During the launch sequence, the torpedo's fold engine initiated prematurely — while the torpedo was still inside the launch tube. The resulting micro-fold event within the vessel's hull caused catastrophic damage to the forward weapons section, killing 31 crew and injuring 47.

1.2 The torpedo's exotic matter warhead (0.1 grams) did not detonate. The SMLC-Mini containment remained intact throughout the event. Had the warhead detonated, TFS *Steadfast* would have been destroyed with all hands.

---

## 2. Background

2.1 TFS *Steadfast* was engaged in the Battle of Far Haven — the largest naval engagement of the Sovereignty War. At the time of the incident, *Steadfast* was in combat with multiple ORS vessels at a range of approximately 8,000 km.

2.2 The torpedo launch sequence had been initiated per standard procedure (TFA-WPN-0261). The weapons officer had designated the target, the fire control system had calculated a fold solution, and the commanding officer had authorized the launch.

---

## 3. Sequence of Events

| Time (STC) | Event |
|---|---|
| 1423:15 | Weapons officer designates ORS *Mjolnir* as target |
| 1423:30 | Torpedo loaded from magazine to launch tube 3 |
| 1423:45 | Fold solution and target coordinates uploaded to torpedo guidance |
| 1424:00 | Warhead armed. SMLC-Mini containment verified |
| 1424:10 | CO authorizes: "Torpedo away" |
| 1424:15 | Compressed gas catapult fires — torpedo begins ejection from tube |
| 1424:15.3 | **Torpedo fold engine initiates — while torpedo is still 2 meters inside the launch tube** |
| 1424:15.3 | **Micro-fold event within the hull**: the torpedo generates a fold envelope inside the launch tube. The envelope distorts the surrounding hull structure |
| 1424:15.5 | Fold envelope collapses (insufficient clearance for stable formation). Energy release tears open the forward weapons section |
| 1424:16 | Forward weapons section decompresses. Hull breach: approximately 8 meters x 4 meters |
| 1424:17 | Emergency bulkheads seal. Damage control response initiated |
| 1424:20 | Torpedo body ejected from the breached hull section into space. Warhead intact (SMLC-Mini containment holding) |
| 1425 | *Steadfast* withdraws from engagement. Combat ineffective |

---

## 4. Root Cause Analysis

### 4.1 Premature Fold Initiation

4.1.1 The fold torpedo's launch sequence is designed with a safety interlock: the fold engine should not initiate until the torpedo has cleared the launching vessel's hull by 100 meters. This clearance is verified by an accelerometer in the torpedo's guidance section that measures the catapult acceleration profile and calculates distance traveled from the launch tube.

4.1.2 Investigation of the recovered torpedo's guidance section (recovered from space debris near *Steadfast*) revealed that the accelerometer had malfunctioned. The accelerometer's sensor element had fractured — likely due to the severe vibration and impact loading experienced during the battle (multiple railgun salvos, evasive maneuvers at high G-loading).

4.1.3 The fractured sensor element produced a false acceleration reading that the guidance computer interpreted as "100 meters clearance achieved" — approximately 0.3 seconds before the torpedo had actually left the tube.

### 4.2 Why the Safety Interlock Failed

4.2.1 The safety interlock relies on a single accelerometer. There is no redundant sensor. The accelerometer is a commercial-grade MEMS device — not rated for the shock and vibration environment of a capital ship in combat.

4.2.2 The fold torpedo was designed for use from a vessel in controlled conditions (pre-positioned for torpedo attack, steady course). The design did not contemplate launch during active maneuvering combat at sustained G-loads exceeding 3g — the conditions aboard *Steadfast* during the Battle of Far Haven.

---

## 5. Findings

5.1 **Primary finding:** The fold torpedo's fold engine initiated prematurely due to a false clearance reading from a fractured accelerometer, causing a micro-fold event inside the launching vessel's hull.

5.2 **Secondary finding:** The accelerometer used in the fold torpedo guidance section is not rated for the vibration and shock environment of a capital ship in active combat.

5.3 **Tertiary finding:** The fold engine clearance interlock relies on a single sensor with no redundancy. This is a single point of failure in a weapon system where premature initiation is catastrophic.

5.4 **Positive finding:** The SMLC-Mini containment maintained integrity throughout the event. The exotic matter warhead did not detonate. The containment system performed as designed under extreme conditions.

---

## 6. Recommendations

6.1 **Immediate: Replace the commercial-grade MEMS accelerometer** in all fold torpedo guidance sections with a military-grade accelerometer rated for 50g shock and 20g sustained vibration (specification TFA-ACCEL-MIL-50). Retrofit all torpedoes in fleet inventory.

6.2 **Dual-sensor interlock:** Add a second independent clearance sensor to the fold torpedo guidance section. The fold engine should not initiate unless both sensors independently confirm 100-meter clearance. Implementation requires a redesign of the guidance section PCB — estimated development time: 6 months.

6.3 **External clearance verification:** Add a hull-mounted sensor at each launch tube exit that transmits a "tube clear" signal to the torpedo via short-range radio. The fold engine requires this external confirmation in addition to the onboard accelerometer. This provides a third independent clearance check.

6.4 **Combat launch restrictions (interim):** Until recommendations 6.1 and 6.2 are implemented, fold torpedo launches should be conducted only when the launching vessel is on a steady course with G-loading below 2g. This restriction limits tactical flexibility but reduces the risk of accelerometer failure.

---

## 7. Fleet Impact

7.1 Total TFA fold torpedo inventory: approximately 200 torpedoes. All require accelerometer replacement (Recommendation 6.1). Estimated cost: 400,000 credits per torpedo (80 million credits fleet-wide).

7.2 The dual-sensor redesign (Recommendation 6.2) will require all future torpedo production to use the new guidance section. Existing torpedoes can be retrofitted during their next scheduled maintenance cycle.

7.3 TFS *Steadfast* sustained damage requiring 4 months of repair at Luna Fleet Command. The vessel returned to service in October 2264.

---

## 8. Casualties

8.1 The 31 killed were primarily weapons section personnel at their battle stations. The forward weapons section decompressed faster than emergency pressure suits could be sealed.

8.2 The investigation recommends that all weapons section personnel wear sealed pressure suits during combat operations, regardless of vessel pressurization status. This recommendation has been forwarded to Fleet Operations.

---

*Investigating Officer: Captain Aleksander Volkov, Munitions Safety Board*
*End of Report TFA-WSD-MSB-2264-002*
