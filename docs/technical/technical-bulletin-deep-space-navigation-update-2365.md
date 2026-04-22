---
title: "Technical Bulletin: Deep Space Navigation Beyond Charted Corridors"
document_type: technical_bulletin
bulletin_id: JEC-TB-2365-003
classification: UNCLASSIFIED
date_issued: 5 June 2365 STC
issuing_authority: Joint Engineering Division, Navigation Systems Branch
applicable_systems: FNC-3 (firmware 6.0+), FEMS-600, all Mark-III equipped vessels
in_universe_author: Dr. Kira Yamamoto, Chief of Deep Space Navigation
keywords: [deep space, navigation, uncharted corridors, Mark-III, exploration, beyond charted space]
---

# TECHNICAL BULLETIN JEC-TB-2365-003

## Deep Space Navigation Beyond Charted Corridors

**Date Issued:** 5 June 2365 STC

---

## 1. Purpose

With the Mark-III Foldstream Engine enabling transits of 200 lightyears per fold sequence and the Deep Galactic Exploration Initiative (DGEI) pushing the boundaries of charted space, an increasing number of vessels are operating beyond the charted fold corridor network. This bulletin establishes navigation procedures, standards, and limitations for fold transit in uncharted space.

## 2. Charted vs. Uncharted Space

**Charted space** is defined as the volume of space within which fold corridors have been surveyed, mapped, and certified by the Navigation Division. As of 2365, charted space extends approximately 200 lightyears from Sol in most directions, with deep extensions along DGEI survey routes up to 1,200 lightyears.

Within charted space, the FNC-3 uses pre-calculated corridor data — verified spacetime geometry, cataloged gravitational sources, mapped hazards — to compute safe and efficient fold corridors. Termination accuracy within charted corridors is +/- 0.0005 AU for a 50-lightyear transit.

**Uncharted space** is everywhere else. In uncharted space, the FNC-3 cannot rely on pre-calculated corridors. It must compute fold corridors in real-time using:
- The star catalog (847 million objects to magnitude 22)
- Gravitational modeling based on known stellar positions
- Sensor data collected during transit (real-time spacetime curvature measurement)
- Extrapolation from the nearest charted corridor boundary

## 3. Navigation Accuracy in Uncharted Space

Real-time corridor calculation in uncharted space is significantly less accurate than pre-calculated charted corridors:

| Transit Distance | Charted Accuracy | Uncharted Accuracy |
|---|---|---|
| 50 lightyears | +/- 0.0005 AU | +/- 0.01 AU |
| 100 lightyears | +/- 0.001 AU | +/- 0.05 AU |
| 200 lightyears (single sequence max) | +/- 0.003 AU | +/- 0.2 AU |
| 500 lightyears (multi-sequence) | N/A (beyond most charted routes) | +/- 1.0 AU |
| 1,000+ lightyears | N/A | +/- 5.0 AU |

The accuracy degradation in uncharted space is caused primarily by unmapped gravitational sources. Every star, brown dwarf, rogue planet, and dense gas cloud exerts gravitational influence on fold corridor geometry. In charted space, these influences are measured and compensated for. In uncharted space, they are estimated from the star catalog — and the catalog is incomplete, particularly for low-mass objects (brown dwarfs, rogue planets) that are difficult to detect at distance.

## 4. Mandatory Procedures for Uncharted Transit

### 4.1 Pre-Transit Preparation
Before initiating a fold sequence into uncharted space, the navigation officer shall:

1. Run the FNC-3's Uncharted Corridor Assessment (UCA) algorithm, which models the corridor using available data and estimates accuracy
2. Verify that the estimated termination uncertainty is acceptable for the mission (i.e., the uncertainty zone does not overlap with any known hazard)
3. Designate a safe termination zone: a volume of space at the destination that is free of gravitational hazards within the uncertainty radius
4. Brief the commanding officer on expected accuracy and risks
5. Log the UCA results and commanding officer's authorization in the navigation log

### 4.2 During Transit
- FEMS-600 shall operate in High-Resolution mode for the entire transit
- The FNC-3's real-time corridor geometry sensor shall be set to maximum sensitivity
- Navigation officer shall monitor corridor geometry continuously; any deviation exceeding 3x the predicted deviation triggers an immediate corridor reassessment
- If the FNC-3 determines that corridor geometry has degraded to the point where safe termination cannot be guaranteed, the commanding officer shall order emergency fold termination

### 4.3 Post-Transit
Upon fold termination in uncharted space:
1. Immediately determine actual position using star tracker fix (takes approximately 15 minutes to achieve sub-AU accuracy at great distances from Sol)
2. Compare actual termination point to predicted termination point; log the deviation
3. Conduct a full-spectrum sensor survey of the local space environment (gravitational, electromagnetic, exotic matter, fold wake)
4. Transmit position and local survey data to the Navigation Division via QEC relay chain
5. If the deviation exceeded the predicted uncertainty by more than 200%, conduct a full FNC-3 diagnostic before the next fold sequence

### 4.4 Corridor Contribution
All navigation data collected during uncharted transits shall be transmitted to the Navigation Division. This data is used to extend the charted corridor network. Each transit through uncharted space improves the accuracy of the next transit through the same region. The DGEI exploration program has expanded charted space by approximately 40% since 2361 through this iterative process.

## 5. Limitations and Restrictions

- **No civilian vessels** may operate in uncharted space without specific Navigation Division authorization
- **Mark-I and Mark-II vessels** are not approved for uncharted space transit (their navigation computers lack the UCA algorithm and their FEMS systems have insufficient resolution)
- **Single-vessel operations** in uncharted space beyond 500 lightyears from Sol require Director-level authorization from the Joint Engineering Division
- **Maximum single-sequence distance** in uncharted space is limited to **150 lightyears** (75% of Mark-III rated range) to provide margin for corridor geometry uncertainty

## 6. The Horizon Problem

At distances exceeding approximately 2,000 lightyears from Sol, the star catalog becomes increasingly incomplete. Beyond 3,000 lightyears, the catalog covers less than 40% of stellar mass in any given region. This means the FNC-3's gravitational model becomes progressively less reliable, and termination accuracy degrades further.

For Operation Far Horizon (4,200 lightyears to the Sagittarius coordinates), the Navigation Division projects termination accuracy of approximately +/- 10 AU for individual fold sequences. This is managed through frequent short-sequence transits with position fixes between sequences — the *Prometheus* mission plan calls for fold sequences of 100 lightyears (half the rated maximum), with a full star fix and corridor recalculation at each waypoint.

The Navigation Division is working with the Vasquez Institute on improved real-time gravitational sensing that could reduce uncharted space termination errors by 60–80%. This technology is expected to be available for installation aboard *Prometheus* before departure.

## 7. Point of Contact

Dr. Kira Yamamoto
Chief of Deep Space Navigation
Joint Engineering Division, Navigation Systems Branch
QEC Channel: JEC-NAV-DEEPSPACE

---

*Filed under: Joint Engineering Division Technical Bulletin Archive*
*[See: technical/navigation-fold-corridor-charts.md]*
*[See: technical/specs-fold-navigation-computer.md]*
*[See: technical/memo-deep-expedition-engineering-requirements-2365.md]*
