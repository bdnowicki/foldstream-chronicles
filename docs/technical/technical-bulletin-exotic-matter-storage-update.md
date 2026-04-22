---
title: "Technical Bulletin: Updated Exotic Matter Storage Container Specifications (Post-2215 Standards)"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "1 October 2218 STC"
author_in_universe: "Interstellar Resource Authority, Safety Standards Division"
word_count_target: 1500
classification: "PUBLIC"
cross_references:
  - technical/exotic-matter-handling.md
  - technical/incident-report-crucible-breach-2215.md
  - technical/engineering-specifications-crucible.md
  - technical/design-doc-crucible-station-2180.md
---

# TECHNICAL BULLETIN: Updated Exotic Matter Storage Container Specifications

**Bulletin Number:** IRA-SSD-2218-001
**Priority:** MANDATORY
**Distribution:** PUBLIC — All entities handling, storing, or transporting exotic matter
**Issued by:** Interstellar Resource Authority, Safety Standards Division
**Date:** 1 October 2218 STC
**Supersedes:** TFA-EM-STORE-0180 (2180 specifications)
**Effective Date:** 1 January 2219 STC

---

## 1. Purpose

1.1 This bulletin establishes updated specifications for all SMLC containment units used for the storage and transport of exotic matter. The updated specifications incorporate lessons learned from the Crucible-I disaster of 4 March 2215 STC, in which a cascade of containment failures destroyed 72% of the station and killed 43 workers. [See: technical/incident-report-crucible-breach-2215.md]

1.2 The previous storage standards (TFA-EM-STORE-0180) were issued by the TFA in 2180. Under the Treaty of Distant Shores provisions and the establishment of the Interstellar Resource Authority (IRA), exotic matter safety regulation is now an IRA responsibility. This bulletin is the IRA's first regulatory action in this domain.

1.3 Compliance with this bulletin is mandatory for all entities across all factions. Non-compliant storage installations must be brought into compliance by 1 January 2220, or exotic matter must be removed and the installation decommissioned.

---

## 2. Summary of Changes

| Parameter | Previous Standard (2180) | New Standard (2218) | Rationale |
|---|---|---|---|
| **Minimum spacing between SMLC units** | 5 meters | 10 meters | Prevent cascading annihilation between adjacent units |
| **Blast isolation** | Not required | Each unit in individual blast-resistant enclosure | Contain energy release from single-unit failure |
| **Maximum units per storage vault** | 10 | 5 | Limit maximum possible cascading damage |
| **Independent power supply** | Optional (recommended) | Mandatory per unit | Prevent common-mode power failure |
| **Containment monitoring** | Continuous with alarm | Continuous with alarm AND automatic isolation | Automated response to variance |
| **SMLC certification interval** | 24 months | 12 months | More frequent verification of containment integrity |
| **Maximum storage per facility** | No limit | 50 grams (vessels); 200 grams (stations); 500 grams (Crucible stations) | Cap total energy release potential |

---

## 3. Detailed Specifications

### 3.1 SMLC Unit Spacing

3.1.1 All SMLC containment units in a storage installation must be separated by a minimum of 10 meters (center-to-center).

3.1.2 The rationale: during the Crucible-I disaster, the annihilation of exotic matter in one SMLC unit generated sufficient electromagnetic pulse and thermal radiation to destabilize the containment of adjacent units spaced at 5 meters. The resulting cascade destroyed 7 of 10 SMLC units in the outer ring storage annex within 3.2 seconds of the initial failure. At 10-meter spacing, modeling shows that the energy density from a single unit's failure drops below the threshold required to disrupt adjacent unit containment.

### 3.2 Blast-Resistant Enclosures

3.2.1 Each SMLC containment unit must be housed within an individual blast-resistant enclosure meeting the following specifications:

| Parameter | Requirement |
|---|---|
| **Wall material** | Reinforced ceramo-steel composite, minimum 20 cm thickness |
| **Design pressure** | Rated for 500 kPa overpressure (equivalent to 0.5 gram annihilation at 10 meters) |
| **Thermal rating** | Withstand 2,000 K for 5 seconds |
| **EMP shielding** | Faraday cage rated to 100 kV/m |
| **Access** | Single access door with interlocked safety system |
| **Ventilation** | Pressure-relief valve to external vacuum (stations) or atmosphere (planetary installations) |
| **Monitoring** | Internal cameras, temperature sensors, and atmospheric sensors (detect annihilation byproducts) |

3.2.2 The enclosure serves two functions: it contains the energy release from a single unit's failure, and it shields adjacent units from the electromagnetic pulse that would otherwise destabilize their containment.

### 3.3 Maximum Units Per Vault

3.3.1 No more than 5 SMLC units may be co-located within a single storage vault. Multiple vaults may be operated within a facility, provided each vault is independently blast-isolated from all other vaults.

3.3.2 Vault isolation requirements: minimum 50 meters between vault boundaries, OR a structural separation rated for 2.5 gram simultaneous annihilation (5 units x maximum 0.5 gram per unit on vessels; adjusted for station-rated units).

### 3.4 Independent Power Supply

3.4.1 Each SMLC containment unit must be served by an independent, dedicated power supply capable of maintaining full containment for a minimum of 72 hours without external power.

3.4.2 Acceptable power sources:
- Dedicated battery bank (72-hour minimum capacity)
- Dedicated micro-reactor (where available)
- Independent connection to a separate power bus from the primary facility power

3.4.3 The power supply must include automatic switchover capability. If the primary power source fails, the backup must engage within 0.1 seconds — faster than any detectable containment variance develops.

3.4.4 The rationale: during the Crucible-I disaster, the initial magnetospheric storm surge damaged the station's primary power distribution. Three SMLC units experienced simultaneous power interruptions lasting 0.3–0.8 seconds. While 0.8 seconds is within the SMLC-II's passive containment margin, the cumulative effect of multiple brief interruptions contributed to containment degradation. Independent power supplies eliminate this common-mode failure.

### 3.5 Automated Isolation

3.5.1 Each SMLC unit's monitoring system must include an automatic isolation function. When containment variance exceeds the WARNING threshold (>0.005% for SMLC-II; >0.003% for SMLC-III), the system must:

1. Seal the blast enclosure door (if open)
2. Activate pressure-relief ventilation
3. Alert the facility control room
4. Arm the emergency power system (if not already on independent power)
5. Begin logging high-frequency containment data (10,000 samples/second)

3.5.2 Automated isolation must function without human intervention. The 43 deaths at Crucible-I included 8 workers who were performing maintenance on SMLC units when the cascade began. Automated isolation would have sealed the enclosures and prevented those workers from being in the blast zone.

### 3.6 Certification Interval

3.6.1 All SMLC units used for storage must be recertified every 12 months (reduced from the previous 24-month interval). Recertification includes:
- Full 5-layer (SMLC-II) or 7-layer (SMLC-III) containment integrity test
- Power supply backup test (simulate primary failure; verify switchover within 0.1 seconds)
- Monitoring system calibration verification
- Blast enclosure inspection
- Documentation review

3.6.2 Units that fail recertification must be taken out of service immediately. Exotic matter must be transferred to a certified unit before the failed unit is decommissioned.

### 3.7 Maximum Storage Limits

3.7.1 Total exotic matter storage capacity per facility type:

| Facility Type | Maximum Storage | Rationale |
|---|---|---|
| **Foldstream vessel** | 50 grams | Limits maximum annihilation energy to ~25 kT; survivable by vessel with damage |
| **Space station (non-Crucible)** | 200 grams | Adequate for station operations; limits catastrophic potential |
| **Crucible station** | 500 grams | Operational necessity; higher limit accepted due to remote location |
| **Planetary installation** | 100 grams | Limits surface-level blast effects |

3.7.2 Facilities requiring storage above these limits must apply for an IRA waiver, providing a detailed safety case and demonstrating compliance with enhanced containment measures.

---

## 4. Compliance Timeline

| Milestone | Deadline |
|---|---|
| All new SMLC installations must comply | Immediately (effective 1 October 2218) |
| Existing shipboard installations must comply | 1 July 2219 |
| Existing station installations must comply | 1 January 2220 |
| SMLC certification interval transition (24 to 12 months) | Next scheduled certification after 1 January 2219 |

---

## 5. Inspection and Enforcement

5.1 The IRA Safety Standards Division will conduct unannounced inspections of all exotic matter storage facilities beginning 1 January 2220.

5.2 Non-compliant facilities will receive a 90-day remediation notice. Failure to achieve compliance within 90 days will result in:
- Mandatory removal of exotic matter from the facility
- Suspension of the facility's exotic matter handling license
- Referral to the IRA Council for enforcement action

5.3 The IRA recognizes that compliance will require significant capital investment, particularly for existing Crucible stations and older vessels. Technical assistance and financing guidance are available from the IRA Engineering Support Office.

---

## 6. Acknowledgment

6.1 These standards are dedicated to the 43 workers who died at Crucible-I on 4 March 2215. Their deaths exposed deficiencies in exotic matter storage safety that this bulletin seeks to correct. No standard can eliminate risk — but we owe it to those who work with exotic matter to minimize that risk to the greatest extent our engineering allows.

---

*End of Bulletin IRA-SSD-2218-001*
