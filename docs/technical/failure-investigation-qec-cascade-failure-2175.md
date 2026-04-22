---
title: "Failure Investigation: QEC Network Cascade Failure, Nova Brasilia Relay"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "18 September 2175 STC"
author_in_universe: "TFA Engineering Corps, Communications Systems Branch"
word_count_target: 1500
classification: "RESTRICTED"
cross_references:
  - technical/qec-operations-manual.md
---

# FAILURE INVESTIGATION REPORT

**Report Number:** TFA-FIR-2175-012
**System:** QEC Relay Network, Nova Brasilia Hub
**Date of Incident:** 3 July 2175 STC
**Location:** QEC Relay Station, Chandrasekaran Field, Nova Brasilia
**Classification:** Communications failure — multi-node cascade
**Casualties:** None (communications blackout only)
**Investigating Authority:** TFA Engineering Corps, Communications Systems Branch
**Report Date:** 18 September 2175 STC

---

## 1. Summary

1.1 On 3 July 2175, the QEC relay station at Nova Brasilia experienced a cascade failure that destroyed 4 of the station's 6 QEC paired arrays. The failure resulted in a communications blackout between Nova Brasilia and four other nodes (Luna Fleet Command, Caledonia, Volkov's Landing, and Helix Station) lasting 14 days — until replacement QEC arrays could be physically transported from Earth.

1.2 The cascade was triggered by a power surge during a Proxima Centauri stellar flare that exceeded the station's power conditioning capacity.

---

## 2. Background

2.1 The Nova Brasilia QEC relay station houses 6 QEC paired arrays, making it the largest QEC hub outside Earth. Each array is paired with a different partner:

| Array | Paired With | Function |
|---|---|---|
| QEC-NB-1 | Luna Fleet Command | TFA military/administrative |
| QEC-NB-2 | Caledonia relay | Compact intercolonial |
| QEC-NB-3 | Volkov's Landing relay | Compact intercolonial |
| QEC-NB-4 | Helix Station | Trade/diplomatic |
| QEC-NB-5 | Frontier relay | Outer colony link |
| QEC-NB-6 | Crucible-II | Nexus operational |

2.2 All 6 arrays are housed in a single facility at Chandrasekaran Field spaceport. The facility draws power from the Nova Brasilia colonial power grid, supplemented by a local solar array and battery backup.

---

## 3. Sequence of Events

| Time (STC) | Event |
|---|---|
| 0312 | Proxima Centauri stellar flare begins (Class X-4, one of the largest recorded) |
| 0314 | Flare electromagnetic pulse reaches Nova Brasilia surface |
| 0314 | Colonial power grid experiences voltage fluctuation (+18% above nominal) |
| 0314:05 | QEC relay station power conditioning units engage to regulate voltage |
| 0314:08 | **Second flare pulse** (more intense; +34% above nominal). Power conditioning units saturated |
| 0314:09 | Unregulated power surge reaches QEC arrays |
| 0314:09 | **QEC-NB-1 signal processor board destroyed by overvoltage** |
| 0314:10 | QEC-NB-1 failure causes a transient electromagnetic pulse within the facility |
| 0314:10 | **QEC-NB-2, QEC-NB-3, QEC-NB-4 signal processor boards destroyed by combined overvoltage and internal EMP** |
| 0314:11 | Battery backup engages, stabilizing power to QEC-NB-5 and QEC-NB-6 (these units survived) |
| 0315 | Facility staff arrive. Four arrays confirmed destroyed |
| 0316 | Emergency QEC message sent via QEC-NB-5 (Frontier relay, then relayed to other nodes) confirming blackout |

---

## 4. Root Cause Analysis

### 4.1 The Power Surge

4.1.1 The X-4 class Proxima Centauri flare generated an electromagnetic pulse that induced voltage surges across the Nova Brasilia colonial power grid. The QEC station's power conditioning units (PCUs) — designed to handle surges up to +20% — successfully managed the first pulse (+18%).

4.1.2 The second pulse (+34%) arrived 3 seconds after the first, before the PCUs had fully recovered from the first event. The PCUs saturated, allowing the unregulated surge to reach the QEC arrays.

### 4.2 The Cascade

4.2.1 QEC signal processor boards are extremely sensitive electronic devices containing quantum-state components. The boards are rated for ±5% voltage tolerance. The +34% surge destroyed QEC-NB-1's board instantly.

4.2.2 The destruction of QEC-NB-1's board released a localized electromagnetic pulse within the facility (from the rapid discharge of the board's capacitors). This internal EMP, combined with the continuing external power surge, overwhelmed the remaining arrays. QEC-NB-2, 3, and 4 failed within 1 second of QEC-NB-1.

4.2.3 QEC-NB-5 and QEC-NB-6 survived because they were located in a separate wing of the facility, connected to the battery backup system. The battery system engaged 2 seconds after the surge began, isolating the separate wing from the grid.

### 4.3 Why the Surge Was Not Prevented

4.3.1 The PCUs were rated for +20% surge tolerance — adequate for typical Proxima flares (Class X-1 to X-3). The X-4 class flare was larger than any previously recorded at Nova Brasilia since the colony's founding in 2125.

4.3.2 The Nova Brasilia colonial power grid's surge protection was designed for the same X-3 maximum. No grid-level protection existed for an X-4 event.

---

## 5. Impact

5.1 The 14-day communications blackout had significant consequences:

| Impact | Description |
|---|---|
| Military | Luna Fleet Command lost contact with the Compact's capital for 14 days — during a period of rising tension with the Outer Reaches |
| Commercial | Trade coordination between Nova Brasilia and 3 partner colonies disrupted; estimated economic impact: 8 million credits |
| Personal | Approximately 1.2 million people on Nova Brasilia were cut off from personal QEC message service to family on other worlds |
| Political | The blackout intensified Compact demands for locally manufactured QEC arrays rather than dependence on TFA-controlled production |

5.2 Replacement QEC arrays were transported from Luna Fleet Command by Mark-I courier vessel. Transit time: 21 days (including cooldown). Arrays were installed and operational by 17 July 2175.

---

## 6. Findings

6.1 **Primary finding:** The QEC cascade failure was caused by an unregulated power surge from a Proxima Centauri X-4 class stellar flare that exceeded the facility's power conditioning capacity.

6.2 **Secondary finding:** The co-location of 6 QEC arrays in a single facility created a single point of failure. The loss of one array generated an internal EMP that destroyed adjacent arrays.

6.3 **Tertiary finding:** The power conditioning units were rated for X-3 class flares based on historical data. The X-4 event was beyond the design basis.

---

## 7. Recommendations

7.1 **Upgrade power conditioning** at all QEC facilities on worlds orbiting flare stars (Nova Brasilia, Haven, and future colonies around red dwarfs). New PCUs must be rated for X-5 class events (50% above the previous maximum recorded flare).

7.2 **Physical separation of QEC arrays:** No more than 2 QEC arrays should be co-located in a single facility. Adjacent facilities must be separated by at least 500 meters and served by independent power supplies. This prevents a single-point cascade.

7.3 **Dedicated power supply:** Each QEC array should have an independent uninterruptible power supply (UPS) capable of sustaining the array for 24 hours without grid power. The UPS must include surge protection rated for X-5 class events.

7.4 **QEC manufacturing diversification:** The investigation supports the Colonial Compact's request for QEC manufacturing capability at Caledonia. Dependence on a single manufacturing facility (Luna Fleet Command) for replacement arrays creates unacceptable lead times.

---

## 8. Implementation

8.1 PCU upgrades at Nova Brasilia: approved, funded, installation commenced. Estimated completion: January 2176.

8.2 Physical separation of QEC arrays at Nova Brasilia: approved. New facilities under construction. Estimated completion: June 2176.

8.3 QEC manufacturing at Caledonia: under political negotiation. Not an engineering decision.

---

*Investigating Officer: Senior Engineer Tomoko Sato, Communications Systems Branch*
*End of Report TFA-FIR-2175-012*
