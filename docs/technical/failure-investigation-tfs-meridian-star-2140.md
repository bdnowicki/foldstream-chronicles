---
title: "Failure Investigation: TFS Meridian Star Fold Envelope Collapse (2140)"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "14 November 2140 STC"
author_in_universe: "TFA Engineering Corps, Failure Analysis Branch"
word_count_target: 1500
classification: "RESTRICTED"
cross_references:
  - technical/mark-i-operations-manual.md
  - technical/engineering-study-fold-envelope-failure-modes.md
  - technical/safety-bulletin-fold-envelope-collapse.md
---

# FAILURE INVESTIGATION REPORT

**Report Number:** TFA-FIR-2140-003
**Vessel:** TFS *Meridian Star* (Magellan-class Explorer)
**Date of Incident:** 8 September 2140 STC
**Location:** Fold corridor, Sol to Epsilon Eridani (approximately 6.2 ly from Sol)
**Classification:** Level 4 — Catastrophic Envelope Collapse
**Casualties:** 38 killed (all hands)
**Investigating Authority:** TFA Engineering Corps, Failure Analysis Branch
**Report Date:** 14 November 2140 STC

---

## 1. Summary

1.1 On 8 September 2140, TFS *Meridian Star*, a Magellan-class explorer carrying 38 crew, suffered a catastrophic fold envelope collapse during fold transit from Sol to Epsilon Eridani. The vessel was destroyed. There were no survivors.

1.2 The investigation concluded that the envelope collapse was caused by a feed interruption (Category FI) resulting from the depletion of exotic matter reserves below the critical threshold during transit.

---

## 2. Background

2.1 TFS *Meridian Star* departed Earth orbit on 8 September 2140 at 0742 hours STC, bound for Epsilon Eridani (10.5 ly) for a survey mission. The vessel was on its 54th fold transit since commissioning in 2132.

2.2 Pre-fold checklist records (recovered from the vessel's QEC-paired data archive at Luna Fleet Command) indicate that all systems were reported nominal. Exotic matter reserves were logged at 28.3 grams — sufficient for the 10.5 ly transit (requiring approximately 24.2 grams at 2.3 g/ly) with a margin of 4.1 grams (17% above the transit requirement).

---

## 3. Sequence of Events

| Time (STC) | Event |
|---|---|
| 0742 | Fold initiation commenced (Sol system, 0.6 AU from Earth) |
| 0746:30 | Fold envelope established; streaming commenced at 8c |
| 0746–1420 (estimated) | Normal fold transit for approximately 6.2 ly |
| ~1420 | **Exotic matter feed interruption detected** (reconstructed from telemetry fragments) |
| ~1420:08 | **Fold envelope asymmetry exceeds 2%** |
| ~1420:12 | **Catastrophic envelope collapse** |
| ~1420:12 | **Vessel destroyed** |

3.1 The timeline from feed interruption to vessel destruction was approximately 12 seconds. The crew had insufficient time to execute emergency fold termination (minimum 4–6 seconds) followed by jettison.

---

## 4. Root Cause Analysis

### 4.1 The Reserve Discrepancy

4.1.1 The pre-fold checklist recorded 28.3 grams of exotic matter in reserves. However, post-incident analysis of the vessel's maintenance records and supply logs revealed a discrepancy: the most recent exotic matter resupply (27 August 2140) delivered 15.0 grams, but the receiving technician logged the delivery as 20.0 grams.

4.1.2 The 5.0 gram discrepancy was caused by a documentation error — the technician transposed figures from the delivery manifest (which listed "15.0 g delivered, 20.0 g remaining" after the delivery) into the reserve log as "20.0 g delivered."

4.1.3 The actual reserve at the time of fold initiation was approximately 23.3 grams — not 28.3 grams. This was insufficient for the 10.5 ly transit, which required 24.2 grams. The true margin was negative: the vessel carried 0.9 grams less than needed.

### 4.2 The Depletion Event

4.2.1 At approximately 6.2 lightyears into the transit, the exotic matter reserves were exhausted. The feed system drew the last available exotic matter from the reserve tanks and injected air into the feed conduit.

4.2.2 The air injection caused an immediate feed interruption. The annihilation chamber received no exotic matter for approximately 2 seconds — long enough for the fold envelope to begin collapsing.

4.2.3 The collapse was asymmetric (the envelope was already under normal streaming stress when the feed failed) and propagated to catastrophic failure within 12 seconds.

---

## 5. Contributing Factors

5.1 **Documentation error:** The root cause. A single transposed entry in the reserve log created a 5.0 gram discrepancy that was not caught by any subsequent verification.

5.2 **Inadequate reserve verification:** The pre-fold checklist required the CE to state the reserve quantity. The CE read the logged value (28.3 grams) rather than independently verifying the tank level via the direct tank measurement system. The logged value was wrong; the tank measurement would have been correct.

5.3 **Marginal reserve margin:** Even at the logged 28.3 grams, the margin was only 17% — marginally above the 15% minimum. The 15% minimum margin is designed to accommodate consumption variations, not supply discrepancies.

5.4 **No low-reserve automatic fold termination:** The Mark-I engine has no automatic fold termination trigger for low exotic matter reserves. The reserve level alarm provides a warning, but termination is at the CE's discretion. In this case, the alarm would have triggered approximately 30 seconds before depletion — but at 8c, 30 seconds represents a significant distance, and the crew's response would have been a judgment call rather than an automatic safety action.

---

## 6. Findings

6.1 **Primary finding:** The loss of TFS *Meridian Star* was caused by exotic matter reserve depletion during fold transit, resulting from a documentation error in the reserve log.

6.2 **Secondary finding:** Existing pre-fold procedures did not require independent physical verification of exotic matter reserves. The reliance on logged values created a single point of failure.

6.3 **Tertiary finding:** The absence of an automatic fold termination trigger for reserve depletion allowed the engine to continue operating until reserves were physically exhausted, leaving no recovery margin.

---

## 7. Recommendations

7.1 **Mandatory independent reserve verification:** Amend the pre-fold checklist to require the CE to verify exotic matter reserves using the direct tank measurement system — not the maintenance log. The logged value and the measured value must agree within 0.5 grams. Any discrepancy must be resolved before fold initiation is authorized.

7.2 **Dual-person resupply verification:** All exotic matter deliveries must be verified by two qualified personnel who independently confirm the delivered quantity and update the reserve log. The two recorded values must agree.

7.3 **Automatic fold termination at 15% reserve:** Implement an automatic fold termination trigger when exotic matter reserves fall below 15% of the transit requirement (calculated at fold initiation). This trigger should be non-overridable except by dual-key CO/CE authorization.

7.4 **Reserve margin increase:** Increase the minimum required margin from 15% to 20% for all transits. The 15% margin was designed to accommodate consumption variation — not to provide a safety buffer against supply discrepancies. The 20% margin provides approximately 2 lightyears of additional range at Mark-I consumption rates, significantly increasing the likelihood of successful emergency fold termination before depletion.

---

## 8. Implementation Status

8.1 Recommendation 7.1 (independent reserve verification) has been implemented fleet-wide effective immediately upon issuance of this report.

8.2 Recommendations 7.2, 7.3, and 7.4 are under review by Fleet Operations Division. Expected implementation: Q1 2141.

---

## 9. Crew Memorial

9.1 The 38 crew members of TFS *Meridian Star* are named in Appendix A (not included in this distribution). Their names are inscribed on the Fold Transit Memorial at Luna Fleet Command.

---

*Investigating Officer: Commander Henrik Strand, Failure Analysis Branch*
*Reviewed by: Captain Priya Chandrasekaran, Fleet Modification Branch*
*End of Report TFA-FIR-2140-003*
