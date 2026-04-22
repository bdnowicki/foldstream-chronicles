---
title: "Foldstream Communications Relay Station Specifications"
document_type: equipment_specification
specification_id: TFA-SPEC-FCRS-100
classification: UNCLASSIFIED
date_issued: 20 August 2180 STC
revision: 2.0 (updated 14 April 2355)
issuing_authority: TFA Communications Division, Infrastructure Branch
manufacturer: TransPacific Aerospace
in_universe_author: Communications Division Technical Publications
keywords: [communications relay, QEC, foldstream, relay station, deep space]
---

# Foldstream Communications Relay Station (FCRS)

## Technical Specifications — Revision 2.0

---

## 1. System Overview

The Foldstream Communications Relay Station (FCRS) is an unmanned deep-space installation that extends QEC communications coverage by providing intermediate relay points between distant systems. Because each QEC array can only communicate with its single paired partner, relay stations bridge gaps in the communications network by hosting multiple paired QEC arrays and routing messages between them.

An FCRS at a waypoint between Sol and an outer colony can receive a QEC message from Sol on one array and retransmit it via a second array paired with the colony — effectively creating a multi-hop communications backbone.

## 2. Architecture

Each FCRS hosts between 4 and 12 QEC arrays, each paired with a different endpoint (colony, station, vessel, or another relay). An onboard routing computer receives messages on any array and retransmits them on the appropriate outgoing array based on destination addressing.

| Parameter | Value |
|---|---|
| **QEC arrays (minimum)** | 4 |
| **QEC arrays (maximum)** | 12 |
| **Routing latency** | < 2 seconds per hop (message reception, decode, re-encode, transmit) |
| **Message queue depth** | 10,000 messages |
| **Priority handling** | 5 priority levels (emergency, military, government, commercial, personal) |
| **Throughput** | 1,200 bps per array (QEC bandwidth limitation); aggregate throughput scales linearly with array count |
| **Encryption** | End-to-end encryption (relay station handles encrypted payloads without decryption; routing based on unencrypted header) |

## 3. Physical Specifications

| Parameter | Value |
|---|---|
| **Structure** | Cylindrical, 40m length x 15m diameter |
| **Mass** | 2,800 tonnes |
| **Power** | Fusion micro-reactor (50-year fuel supply) + solar backup where applicable |
| **Power consumption** | 35 kW (nominal) |
| **Station-keeping** | Ion thrusters for position maintenance |
| **Shielding** | Radiation hardened for deep-space environment |
| **Operational lifetime** | 50 years (unmanned; maintenance visits every 5 years) |

## 4. Deployment Locations (as of 2371)

| Station | Location | Arrays | Primary Routes |
|---|---|---|---|
| FCRS-Alpha | Sol-Proxima waypoint (2.1 ly from Sol) | 8 | Sol, Nova Brasilia, Caledonia, Helix Station, military reserve |
| FCRS-Beta | Helix Station co-located | 12 | All major colonies, Crucible stations, military channels |
| FCRS-Gamma | Sol-Meridian waypoint (5.2 ly from Sol) | 6 | Sol, Meridian, ORS systems, military reserve |
| FCRS-Delta | Outer Reaches relay (18 ly from Sol) | 4 | ORS outer systems, Crucible-III, exploration missions |
| FCRS-Epsilon | Deep space (65 ly from Sol) | 6 | Crucible-IV, Crucible-V, exploration missions, Threshold Station |
| FCRS-Zeta | Threshold Station co-located | 8 | Sol (via relay chain), all Mark-III exploration vessels, Crucible-VI |

## 5. Operational Modes

### 5.1 Normal
All arrays active, routing messages by priority. Standard mode for peacetime operations.

### 5.2 Emergency
Military and emergency traffic only. Commercial and personal messages queued until emergency is cleared. Activated by TFA Communications Division or automatically upon receipt of a TFA emergency declaration.

### 5.3 Silent
All transmissions halted. The station continues to receive and queue messages but does not transmit. Used during military operations to prevent the relay from being used as a signal intelligence source by hostile parties. Activated by encrypted command from TFA Fleet Command.

### 5.4 Degraded
One or more arrays offline. The routing computer automatically reroutes traffic through remaining arrays, prioritizing by message priority level. Performance degrades linearly with lost arrays.

## 6. Security

- Physical tamper detection: motion, proximity, and hull integrity sensors trigger alert to nearest TFA facility
- Anti-boarding measures: external hull electrification on command; internal compartment flooding with inert gas
- Self-destruct capability: classified; available on military command to prevent capture of QEC arrays
- Encryption: all routing data encrypted; message payloads encrypted end-to-end by sender/receiver

## 7. Maintenance

- Automated self-diagnostics transmitted daily to TFA Communications Division
- Scheduled maintenance visit every 5 years: QEC array calibration, fusion reactor servicing, structural inspection
- QEC array replacement: individual arrays can be replaced without station shutdown (remaining arrays continue operation)
- Emergency repair: nearest TFA vessel dispatched; average response time 4–14 days depending on location

## 8. Limitations

- QEC bandwidth remains the fundamental bottleneck: 1,200 bps per array regardless of relay infrastructure
- Each relay hop adds approximately 2 seconds of latency (negligible for text/data; noticeable for time-sensitive military commands)
- Relay stations are fixed installations — they cannot relocate to cover new routes without physically transporting replacement QEC arrays
- The loss of a relay station isolates all endpoints that depend on it for routing (redundant routing paths mitigate this)

## 9. Manufacturer

TransPacific Aerospace, Division of Nexus Corporate Consortium
Primary facility: Singapore Aerospace Complex, Earth

---

*Filed under: TFA Equipment Specifications Archive*
*[See: technical/qec-operations-manual.md]*
*[See: technical/training-qec-operator-certification.md]*
