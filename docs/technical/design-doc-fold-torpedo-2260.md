---
title: "Fold Torpedo Weapons System: Design Specification (TFA-WPN-0261)"
type: technical
universe: "The Foldstream Epoch"
era: "Fracture Era"
date_in_universe: "10 March 2260 STC"
author_in_universe: "TFA Weapons Systems Division, Advanced Munitions Branch"
word_count_target: 2500
classification: "CLASSIFIED"
cross_references:
  - technical/weapons-systems-overview.md
  - technical/foldstream-theory-manual.md
  - technical/exotic-matter-handling.md
  - technical/interdiction-systems-manual.md
---

# Fold Torpedo Weapons System: Design Specification

**Publication Reference:** TFA-WPN-0261
**Distribution:** CLASSIFIED — Weapons Systems Personnel and Flag Officers Only
**Prepared by:** TFA Weapons Systems Division, Advanced Munitions Branch
**Date:** 10 March 2260 STC

---

## 1. Introduction

### 1.1 Concept

1.1.1 The fold torpedo represents the application of foldstream technology to weapons delivery. A fold torpedo carries a miniaturized fold engine and an exotic matter warhead. Upon launch, the torpedo initiates a micro-fold that translocates it across the intervening space between launcher and target. The torpedo emerges from fold transit inside the target's defensive perimeter and detonates its exotic matter payload on impact — or, more precisely, the payload annihilates on contact with the target's hull.

1.1.2 The fold torpedo bypasses all conventional defenses. Point defense systems, electronic countermeasures, evasive maneuvers — none of these affect a weapon that does not travel through normal space between launch and impact.

### 1.2 Development History

1.2.1 The fold torpedo concept was first proposed in 2232 by Dr. Yuki Tanaka (TFA Advanced Weapons Research) as a theoretical exercise. Practical development began in 2248, concurrent with the Mark-II engine certification, when the SMLC-III containment technology was miniaturized for torpedo applications. The first successful test firing occurred in 2255. The weapon was declared operational in 2258.

---

## 2. System Architecture

### 2.1 Torpedo Assembly

```
  FOLD TORPEDO — LONGITUDINAL SECTION

  +============================================+
  |                                            |
  | [A] GUIDANCE  [B] FOLD    [C] EXOTIC       |
  |     SECTION       ENGINE      MATTER       |
  |                               WARHEAD      |
  | +--------+  +-----------+  +----------+   |
  | | Nav    |  | Mini-SMLC |  | 0.1g EM  |   |
  | | Computer|  | Annihil.  |  | warhead  |   |
  | | + IMU  |  | Chamber   |  | (armed)  |   |
  | |        |  | + Lattice |  |          |   |
  | +--------+  +-----------+  +----------+   |
  |                                            |
  | [D] POWER   [E] THERMAL    [F] CONTACT    |
  |     CELL        SHIELDING      DETONATOR  |
  |                                            |
  +============================================+
       <-------- 4.2 meters -------->
       Mass: 800 kg total
```

### 2.2 Component Specifications

| Component | Specification |
|---|---|
| **Guidance Section** | Inertial navigation unit (INU) + pre-programmed target coordinates. No mid-fold correction capability |
| **Fold Engine** | Miniaturized single-use fold engine (SMLC-Mini, 2-layer containment). Capable of one fold sequence only |
| **Exotic Matter Warhead** | 0.1 grams of exotic matter in dedicated SMLC-Mini containment. Armed by the launching vessel prior to firing |
| **Power Cell** | High-density capacitor bank. 90-second operational life (sufficient for fold initiation + transit) |
| **Thermal Shielding** | Ceramic heat sink absorbs waste heat from the miniaturized fold engine |
| **Contact Detonator** | On impact, the SMLC-Mini containment is mechanically disrupted, releasing the exotic matter warhead into contact with the target hull. Annihilation follows instantly |

### 2.3 Overall Specifications

| Parameter | Value |
|---|---|
| **Length** | 4.2 meters |
| **Diameter** | 0.4 meters |
| **Mass** | 800 kg (including 0.1g EM warhead) |
| **Fold range** | Up to 0.5 lightyears |
| **Fold initiation time** | 12 seconds |
| **Fold transit time** | 0.1–0.8 seconds (depending on range) |
| **Guidance** | Pre-programmed coordinates; inertial navigation |
| **Accuracy** | Within 50 meters at 10,000 km; degrades with range |
| **Warhead yield** | Approximately 50 tonnes TNT equivalent (0.1g EM annihilation) |
| **Shelf life** | 10 years (limited by power cell degradation and SMLC-Mini containment stability) |

---

## 3. Operating Principles

### 3.1 Launch Sequence

3.1.1 Standard fold torpedo launch sequence:

| Step | Time | Action |
|---|---|---|
| 1 | T-60 sec | Weapons officer designates target. Fire control system calculates target coordinates and fold solution |
| 2 | T-45 sec | Torpedo loaded from magazine to launch tube. Torpedo power cell activated |
| 3 | T-30 sec | Fire control uploads fold solution and target coordinates to torpedo guidance system |
| 4 | T-15 sec | Warhead armed. SMLC-Mini containment verified |
| 5 | T-5 sec | Commanding officer authorizes: "Torpedo away" |
| 6 | T-0 | Torpedo ejected from launch tube by compressed gas catapult (initial velocity: 50 m/s) |
| 7 | T+2 sec | Torpedo clears vessel's hull by 100 meters. Fold engine begins initiation |
| 8 | T+14 sec | Fold initiation complete. Torpedo folds to target coordinates |
| 9 | T+14.1–14.8 sec | Torpedo arrives at target coordinates. Contact detonator engages on impact |

3.1.2 Total time from launch order to impact: approximately 20 seconds at 10,000 km range. The target has approximately 6 seconds between the torpedo's fold termination near the target and physical impact — insufficient time for most evasive maneuvers.

### 3.2 Fold Transit

3.2.1 The torpedo's miniaturized fold engine generates a minimal fold envelope — just large enough to enclose the torpedo body. The engine operates for one fold sequence only; the SMLC-Mini containment is single-use and is consumed during the fold.

3.2.2 The torpedo's fold initiation requires the same minimum safe distance from gravity wells as the Mark-I engine (0.5 AU). The torpedo cannot fold if launched within 0.5 AU of a significant gravitational body.

### 3.3 Detonation

3.3.1 Upon impact with the target, the contact detonator fires a shaped charge that mechanically ruptures the SMLC-Mini containment vessel. The 0.1 grams of exotic matter is released into direct contact with the target hull material.

3.3.2 The annihilation of 0.1 grams of exotic matter releases approximately 50 tonnes of TNT equivalent energy — directed into the target hull at the point of contact. This is sufficient to:

- Breach any known hull armor
- Create a hole approximately 8–12 meters in diameter in the target hull
- Kill all personnel within approximately 30 meters of the impact point
- Cause severe secondary damage (fires, decompression, system failures) throughout the target vessel

3.3.3 A single fold torpedo impact is rarely sufficient to destroy a capital-class vessel outright but will cripple it. Multiple torpedo impacts (2–3 on a Sentinel-class frigate, 4–6 on a Bulwark-class cruiser) are generally required for complete destruction.

---

## 4. Guidance and Accuracy

### 4.1 Pre-Programmed Targeting

4.1.1 The fold torpedo's guidance system is entirely pre-programmed. The fire control system calculates the target's predicted position at the time of torpedo arrival (accounting for fold transit time and target motion) and uploads this position as fixed coordinates to the torpedo's inertial navigation unit.

4.1.2 There is no mid-fold correction capability. Once the torpedo enters fold transit, it will emerge at the pre-programmed coordinates regardless of whether the target has moved.

### 4.2 Accuracy Analysis

| Range | Fold Transit Time | Target Time to Evade | Accuracy (CEP) | Hit Probability (vs. stationary target) | Hit Probability (vs. maneuvering target) |
|---|---|---|---|---|---|
| 1,000 km | 0.01 sec | ~6 sec | 5 meters | >99% | 95% |
| 10,000 km | 0.1 sec | ~6 sec | 50 meters | >99% | 85% |
| 100,000 km | 1.0 sec | ~6 sec | 500 meters | 95% | 60% |
| 1,000,000 km | 10 sec | ~6 sec | 5,000 meters | 70% | 30% |

4.2.1 Fold torpedo accuracy is excellent at engagement ranges below 50,000 km. Beyond this range, the uncertainty in the target's position during the longer fold transit degrades hit probability significantly.

4.2.2 Against a maneuvering target, the 6-second window between fold termination and impact (during which the torpedo travels on ballistic trajectory) allows limited evasion. A frigate executing maximum-thrust maneuvers can displace approximately 200 meters in 6 seconds — sufficient to avoid a direct hit at longer ranges.

### 4.3 Countermeasures

4.3.1 **Foldstream interdiction** is the only effective countermeasure against fold torpedoes. An active interdiction field prevents the torpedo's fold engine from initiating. However, maintaining interdiction consumes 0.5 grams of exotic matter per hour — a defensive cost that may exceed the offensive cost of the torpedoes it deflects.

4.3.2 **Decoys** (false targets that present the same sensor signature as the actual vessel) can draw torpedo fire away from the real target. The torpedo's pre-programmed guidance cannot distinguish between the real target and a decoy at the time of fold solution calculation.

4.3.3 **Evasive maneuvers** at short range are minimally effective but become increasingly viable at longer ranges.

---

## 5. Logistics and Supply

### 5.1 Production

5.1.1 Fold torpedo production is limited by two factors:

1. **Exotic matter allocation:** Each torpedo contains 0.1 grams of exotic matter. TFA Weapons Division's annual exotic matter allocation for weapons production is approximately 3 grams — sufficient for 30 torpedoes per year.
2. **SMLC-Mini manufacturing:** The miniaturized containment systems are precision-manufactured at the Vasquez Institute (Earth) and Luna Fleet Command. Combined production capacity: approximately 40 units per year.

5.1.2 Total TFA fold torpedo inventory (2260): approximately 220 torpedoes.

### 5.2 Storage

5.2.1 Fold torpedoes are stored in dedicated magazines aboard equipped vessels. Magazine requirements:

- Temperature: 15–25 C
- Humidity: below 30%
- SMLC-Mini containment monitoring: continuous, with alarm at any containment variance
- Separation: minimum 1 meter between torpedoes
- Access: weapons-certified personnel only

5.2.2 Torpedo shelf life: 10 years. After 10 years, the power cell must be replaced and the SMLC-Mini containment must be re-certified or replaced. Expired torpedoes must be returned to a depot facility for refurbishment.

### 5.3 Cost

5.3.1 Per-torpedo cost: approximately 8 million credits (dominated by the exotic matter warhead at approximately 5 million credits for 0.1 grams, plus the SMLC-Mini containment at approximately 2 million credits).

5.3.2 Every fold torpedo fired represents a non-trivial expenditure of exotic matter. In a civilization where 600 grams per year sustains all interstellar travel, spending 0.1 grams on a single weapon is a significant decision. This cost alone imposes fire discipline.

---

## 6. Ethical and Legal Framework

6.1 The fold torpedo is an offensive weapon of significant destructive power. Its use is governed by:

- **TFA Rules of Engagement (TFA-ROE-0240):** Commanding officer authorization required for each torpedo launch. Employment near inhabited bodies (within 0.1 AU) requires Fleet Admiral authorization.
- **Treaty of Distant Shores (Article 7):** Use against civilian vessels is a war crime.
- **Interstellar Resource Authority regulations:** Each torpedo expenditure must be reported to the IRA as exotic matter consumption.

6.2 The fold torpedo's ability to bypass all conventional defenses raises ethical concerns about proportionality and escalation. A weapon that cannot be defended against by any means other than counter-interdiction fundamentally changes the calculus of naval warfare. The TFA Weapons Systems Division acknowledges this concern and recommends continued investment in interdiction technology as the necessary counterbalance.

---

*End of Document TFA-WPN-0261*
