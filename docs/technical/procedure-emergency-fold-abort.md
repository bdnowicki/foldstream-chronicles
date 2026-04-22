---
title: "Emergency Fold Abort Procedures"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "15 March 2195 STC"
author_in_universe: "TFA Engineering Corps, Fleet Safety Division"
word_count_target: 2000
classification: "PUBLIC"
cross_references:
  - technical/mark-i-operations-manual.md
  - technical/mark-ii-operations-manual.md
  - technical/safety-bulletin-fold-envelope-collapse.md
  - technical/damage-control-manual.md
  - technical/procedure-fold-transit-checklist.md
---

# Emergency Fold Abort Procedures

**Publication Reference:** TFA-EC-FSD-0195
**Distribution:** PUBLIC — All Foldstream Vessel Personnel
**Prepared by:** TFA Engineering Corps, Fleet Safety Division
**Date:** 15 March 2195 STC (Revision 4)
**Applicable Engines:** Mark-I, Mark-II (Mark-III supplement issued separately)

---

## 1. Purpose and Scope

1.1 This document defines the procedures for emergency termination of a fold transit sequence. Emergency fold abort may be required when in-transit conditions threaten the safety of the vessel, crew, or fold envelope integrity.

1.2 Emergency fold abort is distinct from normal fold termination. Normal termination occurs at the planned destination as part of the standard transit sequence. Emergency abort occurs during transit when conditions require immediate termination regardless of position.

1.3 All personnel aboard foldstream-capable vessels must be familiar with this document. Fold engineering personnel must demonstrate competency in these procedures annually through simulation exercises.

---

## 2. Abort Authority

2.1 The following personnel have authority to order an emergency fold abort:

| Authority Level | Personnel | Conditions |
|---|---|---|
| **Primary** | Commanding Officer | Any condition the CO deems sufficient |
| **Engineering** | Chief Engineer | CRITICAL or EMERGENCY containment alarm; imminent engine failure |
| **Medical** | Chief Medical Officer | Mass casualty event requiring immediate cessation of transit |
| **Automatic** | Fold control system | Pre-programmed automatic abort triggers (see Section 5) |

2.2 Any crew member may report conditions warranting an abort to the CO or CE. The decision to abort rests with the authorized personnel listed above.

---

## 3. Emergency Fold Abort — Standard Procedure

### 3.1 Applicability

This procedure applies when conditions require fold termination but the engine is responsive and containment is intact. This is the most common abort scenario.

### 3.2 Procedure

| Step | Time | Action | Responsible |
|---|---|---|---|
| 1 | T+0 sec | Abort authority orders: "EMERGENCY FOLD ABORT" | CO or CE |
| 2 | T+2 sec | CE activates fold termination sequence at engineering console. States: "Fold termination initiating" | CE |
| 3 | T+2–8 sec | Engine executes controlled fold termination. Exotic matter feed ceases. Fold envelope collapses symmetrically over 4–6 seconds | Automatic |
| 4 | T+8 sec | CE confirms: "Fold envelope collapsed. Normal space confirmed" | CE |
| 5 | T+10 sec | NAV determines current position. States coordinates and distance from planned route | NAV |
| 6 | T+15 sec | CE conducts rapid engine assessment. States engine condition: NOMINAL / DEGRADED / FAILED | CE |
| 7 | T+30 sec | CO sets appropriate condition (GENERAL QUARTERS if threat; DAMAGE CONTROL if engineering casualty) | CO |
| 8 | T+60 sec | CE provides detailed engine status report. Determines if fold transit can resume | CE |

### 3.3 Post-Abort Actions

After a standard emergency abort:
1. CE conducts full SMLC containment check (all layers)
2. CE verifies lattice projector alignment and temperature
3. CE inspects exotic matter feed system
4. NAV plots current position and calculates options for resuming transit or diverting
5. CO determines next action: resume transit (if engine NOMINAL), divert to nearest system, or hold position for repair

### 3.4 Cooldown After Abort

3.4.1 An emergency fold abort does not reset the cooldown clock. If the abort occurs during a fold sequence, the standard cooldown period applies from the time of abort (Mark-I: 72 hours; Mark-II: 36 hours).

3.4.2 Exception: if the CE determines the engine was operating for less than 10% of its rated fold duration before abort, a reduced cooldown may be authorized (Mark-I: 24 hours minimum; Mark-II: 12 hours minimum). This requires CE certification and CO approval.

---

## 4. Emergency Fold Abort — Containment Emergency

### 4.1 Applicability

This procedure applies when SMLC containment is failing and standard fold termination may not complete before containment breach. This is the highest-stakes abort scenario.

### 4.2 Decision Tree

```
CONTAINMENT ALARM DETECTED
         |
    What level?
    /    |     \
ADVISORY CAUTION WARNING/CRITICAL/EMERGENCY
   |       |            |
Monitor  Assess     PROCEED TO 4.3
          |
     Resolved?
     /       \
   Yes       No
    |         |
 Continue  PROCEED TO 4.3
```

### 4.3 Procedure

| Step | Time | Action | Responsible |
|---|---|---|---|
| 1 | T+0 sec | CRITICAL or EMERGENCY containment alarm sounds | Automatic |
| 2 | T+1 sec | CE immediately initiates fold termination: "EMERGENCY FOLD ABORT — CONTAINMENT" | CE |
| 3 | T+1 sec | CE simultaneously activates jettison pre-arm: "JETTISON PRE-ARMED" | CE |
| 4 | T+1–7 sec | Engine attempts controlled fold termination. CE monitors containment variance continuously | CE |
| 5 | — | **DECISION POINT: Is fold termination completing normally?** | CE |
| | | **YES** — Fold envelope collapsing symmetrically; containment stabilizing | Proceed to Step 8 |
| | | **NO** — Containment variance increasing; containment breach imminent | Proceed to Step 6 |
| 6 | T+7 sec | CE orders: "JETTISON ENGINE." Activates dual-key jettison | CE + Bridge |
| 7 | T+7.3 sec | Explosive bolts fire. Engine assembly separates from vessel (Mark-I: 0.3 sec; Mark-II: 0.15 sec) | Automatic |
| 8 | — | CE reports: "Fold terminated, containment stable" OR "Engine jettisoned, vessel secure" | CE |
| 9 | T+15 sec | NAV determines position. OPS sets GENERAL QUARTERS | NAV, OPS |
| 10 | T+60 sec | Full damage assessment | All stations |

### 4.4 Jettison Decision Criteria

4.4.1 The CE must decide within seconds whether to continue attempting controlled fold termination or jettison the engine. The decision criteria:

**JETTISON if any of the following are true:**
- Any SMLC layer variance exceeds 0.05% (EMERGENCY level)
- Three or more SMLC layers simultaneously exceed 0.003% (CRITICAL level)
- Containment breach indicators are present (exotic matter detection outside the SMLC boundary)
- Fold termination sequence is not progressing (envelope not collapsing after 5 seconds)

**DO NOT JETTISON if:**
- Fold termination is progressing normally (envelope collapsing)
- Containment variance is stabilizing or decreasing
- Only one layer is affected and remaining layers are nominal

> **CRITICAL NOTE:** Hesitation kills. If the CE cannot determine containment status within 5 seconds of CRITICAL alarm, the default action is JETTISON. The cost of losing an engine is measured in credits. The cost of a containment breach is measured in lives.

### 4.5 Post-Jettison Actions

After engine jettison:
1. Vessel is without fold capability. CO must initiate distress protocol
2. NAV determines position and calculates subluminal transit time to nearest star system
3. OPS activates distress beacon on all frequencies
4. CE assesses vessel damage from jettison (structural stress, utility connections severed)
5. CO initiates QEC distress message (if equipped) to paired station
6. Crew enters survival mode pending rescue

4.5.1 Without a fold engine, the vessel can only travel at subluminal speeds. If the vessel is in deep space between star systems, rescue depends on another foldstream vessel reaching the distressed vessel's reported position. QEC-equipped vessels can report their position immediately. Non-QEC vessels must rely on the distress beacon and hope for detection.

---

## 5. Automatic Abort Triggers

5.1 The following conditions trigger automatic fold termination without crew input:

| Trigger | Condition | Action |
|---|---|---|
| **SMLC EMERGENCY** | Any layer variance >0.05% | Automatic fold termination + jettison pre-arm |
| **Reactor failure** | Reactor output drops below minimum (Mark-I: 94%; Mark-II: 96%) | Automatic fold termination |
| **Navigation computer failure** | Both navigation computers disagree or fail | Automatic fold termination |
| **Fold geometry critical** | Fold envelope asymmetry >2.0% | Automatic fold termination |
| **Hull stress critical** | Hull stress exceeds 90% of rated maximum | Automatic fold termination |

5.2 Automatic abort triggers can be overridden by dual-key authorization (CO + CE) only in the following circumstance: the reactor output trigger may be overridden if the CE certifies that reactor output is recovering and will reach minimum within 30 seconds.

5.3 All other automatic abort triggers CANNOT be overridden. This is a design decision, not a limitation. The conditions that trigger automatic abort are conditions where human decision-making is likely impaired by time pressure and stress. The system is designed to save the crew when the crew cannot save itself.

---

## 6. Position Uncertainty After Emergency Abort

6.1 An emergency fold abort terminates the fold sequence at whatever position the vessel has reached at the moment of termination. This position may be:
- Along the planned fold corridor (if abort occurs during normal streaming)
- Off-corridor (if the fold geometry was distorted before abort)
- Unknown (if navigation computers were compromised)

6.2 After abort, NAV must immediately determine the vessel's position using:
1. Star field analysis (pattern matching against the navigation database)
2. Pulsar timing (if within range of cataloged pulsars)
3. QEC position report (if available and if paired station can assist with cross-referencing)

6.3 Position determination typically takes 5–30 minutes. During this period, the vessel's location relative to any star system, gravity well, or hazard is unknown. The CO should assume the worst case and maintain GENERAL QUARTERS until position is confirmed.

---

## 7. Training Requirements

7.1 All fold engineering personnel must complete emergency fold abort simulation exercises every 12 months. The simulation must include:
- Standard abort (engine responsive)
- Containment emergency abort with jettison decision
- Post-abort position determination
- Post-jettison survival protocol

7.2 The CO and CE must jointly complete a jettison decision exercise every 6 months. This exercise specifically trains the jettison/no-jettison decision under time pressure.

7.3 Training records must be maintained in the vessel's certification log. A vessel may not initiate fold transit if any on-duty fold engineering personnel have expired abort training certifications.

---

## REVISION HISTORY

| Revision | Date | Changes |
|---|---|---|
| Rev 1 | 2130 STC | Initial publication |
| Rev 2 | 2142 STC | Added automatic abort triggers following TFS *Constellation* loss |
| Rev 3 | 2165 STC | Updated jettison decision criteria; added decision tree |
| Rev 4 | 2195 STC | Current revision; added Mark-II parameters; expanded post-jettison survival protocol |

---

*End of Document TFA-EC-FSD-0195 (Rev 4)*
