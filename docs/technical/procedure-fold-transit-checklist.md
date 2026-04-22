---
title: "Standard Foldstream Transit Pre-Flight Checklist"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "1 January 2200 STC"
author_in_universe: "TFA Engineering Corps, Fleet Operations Division"
word_count_target: 2000
classification: "PUBLIC"
cross_references:
  - technical/mark-i-operations-manual.md
  - technical/mark-ii-operations-manual.md
  - technical/exotic-matter-handling.md
  - technical/fold-sickness-medical-protocol.md
  - technical/navigation-fold-corridor-charts.md
  - technical/procedure-emergency-fold-abort.md
---

# Standard Foldstream Transit Pre-Flight Checklist

**Publication Reference:** TFA-EC-FOD-0200
**Distribution:** PUBLIC — All Foldstream Vessel Personnel
**Prepared by:** TFA Engineering Corps, Fleet Operations Division
**Date:** 1 January 2200 STC (Revision 7)
**Applicable Engines:** Mark-I, Mark-II (Mark-III supplement issued separately)

---

## GENERAL INSTRUCTIONS

This checklist governs all pre-fold procedures for vessels operating Mark-I and Mark-II Foldstream Engines. Every item must be completed and verified before fold initiation is authorized. No items may be skipped, deferred, or waived except by the Commanding Officer under emergency authority, with the specific waiver logged and reported to Fleet Command.

**Responsible personnel:**
- **CO** — Commanding Officer (or Officer of the Watch with fold authority)
- **CE** — Chief Engineer (or designated engineering watch officer)
- **NAV** — Navigation Officer
- **MED** — Medical Officer (or senior medical NCO)
- **OPS** — Operations Officer

**Timing:** Begin checklist no later than T-60 minutes before scheduled fold initiation. Estimated completion time: 40–50 minutes (routine transit).

---

## PHASE 1: NAVIGATION PLANNING (T-60 min)

**Responsible: NAV, verified by CO**

| # | Item | Action | Verify |
|---|---|---|---|
| 1.1 | Destination confirmed | NAV states destination system, arrival coordinates, and fold corridor designation | CO acknowledges |
| 1.2 | Fold corridor chart review | NAV confirms corridor classification (GREEN/YELLOW/RED) from current chart revision. [See: technical/navigation-fold-corridor-charts.md] | CO verifies corridor is authorized for vessel class |
| 1.3 | Transit distance calculated | NAV states distance in lightyears (to 2 decimal places) | CE confirms engine range sufficient |
| 1.4 | Fold sequence plan | NAV presents fold sequence plan: number of sequences, waypoints, cooldown intervals | CO approves sequence plan |
| 1.5 | Gravity well clearance | NAV confirms vessel is at minimum safe distance from all gravity wells (Mark-I: 0.5 AU; Mark-II: 0.3 AU) | NAV states current distance to nearest gravity well |
| 1.6 | Fold geometry calculation | NAV loads fold geometry into navigation computer. Computer calculates fold solution | NAV states fold solution status: VALID / INVALID |
| 1.7 | Hazard review | NAV reviews known hazards along corridor: gravitational anomalies, uncharted regions, reported fold wake interference | CO acknowledges hazard status |

> **HOLD POINT 1:** CO must verbally authorize navigation plan before proceeding. If fold solution is INVALID, return to 1.6. Three consecutive INVALID solutions require engineering assessment before reattempt.

---

## PHASE 2: ENGINEERING READINESS (T-45 min)

**Responsible: CE, verified by CO**

| # | Item | Action | Verify |
|---|---|---|---|
| 2.1 | Engine status | CE confirms engine status: READY / NOT READY. If NOT READY, state reason and estimated time to READY | CE states engine status |
| 2.2 | Cooldown period complete | CE confirms minimum cooldown period has elapsed since last fold termination (Mark-I: 72 hours; Mark-II: 36 hours) | CE states time since last fold termination |
| 2.3 | SMLC containment status | CE confirms all SMLC layers nominal. States highest current variance reading across all layers | All layers <0.001% variance (ADVISORY threshold) |
| 2.4 | Lattice projector alignment | CE confirms all projectors within alignment tolerance (Mark-I: 0.0005 rad; Mark-II: 0.0002 rad) | CE states maximum projector deviation |
| 2.5 | Lattice projector temperature | CE confirms all projector temperatures below operational limit (Mark-I: 300 K pre-fold; Mark-II: 280 K pre-fold) | CE states maximum projector temperature |
| 2.6 | Exotic matter reserves | CE states total exotic matter reserve in grams. NAV confirms reserve is sufficient for planned transit plus 15% minimum margin | CE states: reserve / required / margin percentage |
| 2.7 | Feed system test | CE commands feed system self-test. Primary and backup injectors cycle | CE states feed system status: PASS / FAIL |
| 2.8 | Reactor output | CE confirms reactor output at or above minimum for engine operation (Mark-I: 94%; Mark-II: 96%) | CE states reactor output percentage |
| 2.9 | Emergency jettison system | CE confirms explosive bolt continuity on all bolts (Mark-I: 8 bolts; Mark-II: 12 bolts). Dual-key jettison circuit tested (no-fire test) | CE states: all bolts GREEN; jettison circuit VERIFIED |
| 2.10 | Thermal management | CE confirms coolant loop operational; radiator array deployed and functional | CE states coolant flow rate and radiator status |

> **HOLD POINT 2:** CE must verbally declare "ENGINEERING READY FOR FOLD" before proceeding. Any item NOT READY requires CO decision: delay fold or proceed with waiver (logged).

---

## PHASE 3: VESSEL READINESS (T-30 min)

**Responsible: OPS, verified by CO**

| # | Item | Action | Verify |
|---|---|---|---|
| 3.1 | All personnel aboard | OPS confirms all personnel are aboard and accounted for. Shore parties recalled. Airlocks sealed | OPS states personnel count: aboard / assigned |
| 3.2 | External hatches secured | OPS confirms all external hatches, cargo doors, and docking ports sealed and verified | OPS states: all hatches SEALED |
| 3.3 | Cargo secured | OPS confirms all cargo, equipment, and loose items secured for transit | OPS states: cargo SECURED |
| 3.4 | Life support status | OPS confirms atmosphere, temperature, and pressure nominal in all occupied compartments | OPS states: life support NOMINAL |
| 3.5 | Damage control readiness | OPS confirms damage control stations manned, fire suppression systems armed, emergency bulkheads tested | OPS states: DC readiness CONDITION BRAVO (minimum for fold transit) |
| 3.6 | Communication status | OPS confirms QEC operational (if equipped). External communications secured for transit (no communication possible during fold) | OPS states: comms SECURED FOR FOLD |
| 3.7 | Weapons status | OPS states weapons condition. All weapons SAFE unless in active threat environment | OPS states weapons condition |

---

## PHASE 4: MEDICAL CLEARANCE (T-20 min)

**Responsible: MED, verified by CO**

| # | Item | Action | Verify |
|---|---|---|---|
| 4.1 | Fold sickness screening | MED confirms all personnel have current genetic screening results on file. No MID-positive personnel aboard (or LP-7 protocol administered if waiver approved) | MED states: all personnel CLEARED / [number] on LP-7 protocol |
| 4.2 | Medical supplies | MED confirms anti-nausea medication distributed to all personnel (fold transit disorientation affects approximately 15% of passengers) | MED states: medication DISTRIBUTED |
| 4.3 | Medical bay readiness | MED confirms medical bay staffed and prepared for fold transit (minimum 1 medic on duty) | MED states: medical READY |
| 4.4 | Personnel advisories | MED reports any personnel with medical conditions requiring monitoring during transit (recent surgery, pregnancy, unstable conditions) | MED states: [number] personnel on monitoring list |

[See: technical/fold-sickness-medical-protocol.md]

---

## PHASE 5: FOLD INITIATION AUTHORIZATION (T-10 min)

**Responsible: CO**

| # | Item | Action |
|---|---|---|
| 5.1 | Status poll | CO polls all stations: "Navigation?" — "READY." "Engineering?" — "READY." "Operations?" — "READY." "Medical?" — "READY." |
| 5.2 | Final fold solution verification | NAV confirms fold solution remains VALID. CO verifies destination |
| 5.3 | Ship-wide announcement | CO announces: "All hands, fold transit in [time]. Secure for fold. Destination: [system name]" |
| 5.4 | Fold transit warning | OPS activates fold transit warning (audible alarm, 30-second warning tone throughout vessel) |
| 5.5 | All personnel secured | OPS confirms all personnel are at designated stations or secured positions. No personnel in restricted areas (engine room exterior, external airlocks, cargo bays) |

---

## PHASE 6: FOLD INITIATION (T-0)

**Responsible: CO and CE (dual authorization)**

| # | Item | Action |
|---|---|---|
| 6.1 | CO authorization | CO states: "Initiate fold sequence" |
| 6.2 | CE acknowledgment | CE states: "Fold sequence initiating" and activates engine initiation from the engineering console |
| 6.3 | Engine initiation | Engine begins fold initiation sequence (Mark-I: 4 min 30 sec; Mark-II: 2 min 15 sec). CE monitors all parameters continuously |
| 6.4 | Fold envelope formation | CE reports: "Fold envelope forming... envelope stable... streaming commenced" |
| 6.5 | Transit confirmed | NAV reports: "Fold transit confirmed. Effective velocity [X]c. Estimated arrival: [time/date]" |
| 6.6 | Fold transit condition | CO declares: "Fold transit condition set. Watch rotation to transit schedule" |

---

## IN-TRANSIT MONITORING

During fold transit, the following parameters are monitored continuously:

| Parameter | Monitored By | Alarm Threshold |
|---|---|---|
| SMLC containment variance (all layers) | CE | >0.001% (ADVISORY) |
| Lattice projector alignment | CE | >50% of tolerance |
| Lattice projector temperature | CE | >320 K (Mark-I); >300 K (Mark-II) |
| Fold geometry symmetry | NAV | >0.1% asymmetry |
| Exotic matter feed rate | CE | >0.5% deviation from commanded rate |
| Exotic matter reserve level | CE | <20% (CAUTION); <15% (WARNING) |
| Hull stress | OPS | >70% of rated maximum |

Any parameter reaching WARNING level requires immediate assessment by the responsible officer and notification to the CO. Any parameter reaching CRITICAL level triggers the emergency fold abort procedure. [See: technical/procedure-emergency-fold-abort.md]

---

## REVISION HISTORY

| Revision | Date | Summary of Changes |
|---|---|---|
| Rev 1 | 2130 STC | Initial publication (Mark-I only) |
| Rev 2 | 2135 STC | Added medical clearance phase (post-fold sickness diagnosis) |
| Rev 3 | 2148 STC | Mandatory MID screening requirement added |
| Rev 4 | 2165 STC | Updated exotic matter reserve minimums (15% mandatory) |
| Rev 5 | 2200 STC | Major revision; reorganized into 6 phases |
| Rev 6 | 2248 STC | Mark-II parameters added |
| Rev 7 | 2250 STC | Current revision; Mark-II interdiction detection added to Phase 2 |

---

*End of Document TFA-EC-FOD-0200 (Rev 7)*
