---
title: "Fold Torpedo Live Fire Test: Results and Assessment"
document_type: test_report
test_id: TFA-TR-2261-FTLF-001
classification: SECRET — TFA MILITARY COMMAND
date_of_test: 14 February 2261 STC
date_of_report: 28 February 2261 STC
location: Designated weapons test range, 2.1 AU from Sol (beyond Mars orbit)
in_universe_author: Captain Anya Volkov-Chen, Weapons Test Division
keywords: [fold torpedo, live fire, weapons test, combat assessment, Sovereignty War]
---

# TEST REPORT TFA-TR-2261-FTLF-001

## Fold Torpedo Live Fire Test — SECRET

---

## 1. Test Objective

Conduct the first live-fire test of the FT-1 Fold Torpedo against representative naval targets under simulated combat conditions, validating performance data for operational deployment in the Sovereignty War.

## 2. Background

The fold torpedo concept was approved for development in 2258 and design completed in 2260. [See: technical/design-doc-fold-torpedo-2260.md] The FT-1 uses a miniature fold engine to translate across the space between launcher and target, materializing inside the target's defensive perimeter. Upon materialization, the torpedo's exotic matter payload (0.1 grams) detonates via controlled containment collapse, releasing approximately 50 tonnes of TNT equivalent in a concentrated annihilation blast.

Prior testing has validated the fold engine (12 successful unmanned fold sequences) and the warhead mechanism (3 successful detonations in isolation). This test is the first integrated live-fire engagement against target vessels.

## 3. Test Configuration

### Launch Platform
TFS *Resolute* (Bulwark-class Cruiser), stationed at the designated test range.

### Targets
Three decommissioned Mark-I vessels, fully instrumented for damage assessment:
- **Target Alpha:** TFS *Erikson II* (Magellan-class Explorer, 156m) — positioned at 50,000 km from launch platform
- **Target Beta:** TFS *Cook III* (Magellan-class Explorer, 156m) — positioned at 500,000 km
- **Target Gamma:** TFS *Southern Pioneer* (Promise-class Colony Ship, 340m) — positioned at 0.1 lightyears (extreme range test)

All targets unmanned, running on automated station-keeping. Point defense systems on Target Beta activated to test torpedo survivability.

## 4. Results

### Engagement 1: Target Alpha (50,000 km)

| Parameter | Value |
|---|---|
| **Torpedo launch time** | 0914:00.000 STC |
| **Fold initiation** | 0914:00.340 STC (0.34 seconds post-launch) |
| **Fold transit duration** | 0.002 seconds |
| **Materialization point** | 12 meters from Target Alpha hull (amidships) |
| **Detonation** | 0914:00.642 STC (0.3 seconds post-materialization) |
| **Target status** | Destroyed. Hull breached in 3 locations. Engineering section vaporized. Forward section separated and tumbling. |

**Assessment:** Complete success. The torpedo materialized within the target's point defense engagement envelope (had it been active) with only 0.3 seconds of exposure time — insufficient for any known defense system to track and engage.

### Engagement 2: Target Beta (500,000 km, point defense active)

| Parameter | Value |
|---|---|
| **Torpedo launch time** | 1042:00.000 STC |
| **Fold initiation** | 1042:00.340 STC |
| **Fold transit duration** | 0.019 seconds |
| **Materialization point** | 8 meters from Target Beta hull (engineering section) |
| **Point defense response** | PD-5 system detected torpedo at materialization. Tracking initiated at +0.08 seconds. Firing solution at +0.22 seconds. First laser pulse at +0.24 seconds. |
| **Detonation** | 1042:00.659 STC (0.3 seconds post-materialization) |
| **Point defense result** | One laser pulse struck torpedo casing. Insufficient energy to disable warhead. |
| **Target status** | Destroyed. Engineering section and midships obliterated. Forward section heavily damaged. |

**Assessment:** Success. The PD-5 system responded faster than predicted (0.24 seconds to first pulse vs. modeled 0.3 seconds) but could not prevent detonation. The 0.3-second window between materialization and detonation is shorter than the minimum engagement time for any current point defense system. However, the PD-7 (the newer system, not yet deployed on the decommissioned targets) has a 0.015-second engagement decision time — it is theoretically capable of firing 2–3 pulses in the 0.3-second window. Modeling suggests a 12% intercept probability for PD-7.

### Engagement 3: Target Gamma (0.1 lightyears, extreme range)

| Parameter | Value |
|---|---|
| **Torpedo launch time** | 1415:00.000 STC |
| **Fold initiation** | 1415:00.340 STC |
| **Fold transit duration** | 4.6 seconds |
| **Materialization point** | 340 meters from Target Gamma hull (outside target envelope) |
| **Course correction** | Torpedo's onboard guidance corrected approach. Conventional thruster burn: 2.1 seconds. |
| **Detonation** | 1415:07.040 STC (approximately 2.1 seconds after course correction, 7 seconds total) |
| **Target status** | Destroyed. Detonation occurred at 15 meters from hull. Blast effects devastating across 200-meter radius. |

**Assessment:** Partial success. The torpedo's fold accuracy at 0.1 lightyear range was insufficient for direct-hull materialization — the 340-meter miss distance is significant. The onboard guidance compensated via conventional thrust, but the 2.1-second conventional approach gives point defense ample engagement time. At extreme range, the fold torpedo functions more like a conventional guided missile with a fold delivery system — still effective against undefended targets but vulnerable to point defense.

## 5. Key Findings

1. **At ranges up to 0.5 lightyears, the fold torpedo is essentially undefendable.** The materialization-to-detonation window is too short for any existing or projected defense system to reliably intercept.
2. **Point defense offers marginal protection** — approximately 12% intercept probability with PD-7 at close range.
3. **Extreme range (>0.05 lightyears) degrades fold accuracy.** At 0.1 lightyears, miss distance of 340 meters required conventional approach, reducing effectiveness against defended targets.
4. **Exotic matter cost is significant.** Each torpedo consumes 0.1 grams of exotic matter — enough for approximately 14 lightyears of Mark-I transit. At current strategic reserve levels, fold torpedoes must be used judiciously.

## 6. Recommendation

The FT-1 Fold Torpedo is approved for operational deployment. Recommended initial loadout: 12 torpedoes per Bulwark-class cruiser, 4 per Sentinel-class frigate. Estimated fleet requirement: 200 torpedoes. Exotic matter cost: 20 grams.

Recommend classification of fold torpedo capability as strategic weapon, with deployment authority at the level of Commander of Military Operations.

Captain Anya Volkov-Chen
Weapons Test Division, TFA Military Command

---

*Filed under: TFA Military Command Test Archives (SECRET)*
*[See: technical/design-doc-fold-torpedo-2260.md]*
*[See: technical/weapons-systems-overview.md]*
*[See: technical/specs-point-defense-system.md]*
