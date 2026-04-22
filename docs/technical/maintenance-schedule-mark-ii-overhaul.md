---
title: "Mark-II Engine 10,000-Hour Major Overhaul Schedule"
document_type: maintenance_schedule
document_id: TFA-MAINT-MKII-10K
classification: UNCLASSIFIED
date_issued: 1 January 2258 STC
revision: 3.0 (updated 15 July 2365)
issuing_authority: TFA Engineering Division, Fleet Maintenance Branch
applicable_systems: Mark-II Foldstream Engine (all production lots)
in_universe_author: Fleet Maintenance Branch Technical Publications
keywords: [Mark-II, maintenance, overhaul, 10000-hour, scheduled maintenance]
---

# Mark-II Engine 10,000-Hour Major Overhaul

## Maintenance Schedule — Revision 3.0

---

## 1. Overview

The Mark-II Foldstream Engine requires a major overhaul every 10,000 hours of cumulative operation (fold transit + powered standby). The 10,000-hour overhaul is the most comprehensive scheduled maintenance event in the Mark-II service life, involving complete disassembly, inspection, replacement of life-limited components, recalibration, and reassembly.

**Estimated downtime:** 45 days at a certified maintenance facility
**Estimated cost:** 180 million credits per overhaul
**Required facility:** Caledonia Orbital Yards, Luna Fleet Yards, or Helix Station Maintenance Bay (Level 3 certification required)

## 2. Pre-Overhaul Requirements

Before the engine enters the overhaul bay:

| Task | Responsibility | Timeline |
|---|---|---|
| All exotic matter removed from SMLC-III | Vessel engineering crew | 48 hours before arrival |
| Engine operational data downloaded | Vessel engineering crew | 24 hours before arrival |
| Fold navigation computer backup | Vessel navigation officer | 24 hours before arrival |
| Vessel positioned in maintenance bay | Yard operations | Day of arrival |
| Engine cooldown to ambient temperature | Natural cooling | 72 hours minimum |

## 3. Overhaul Schedule

### Phase 1: Disassembly and Inspection (Days 1–12)

| Day | Task |
|---|---|
| 1–2 | External inspection: engine housing, mounting bolts, coolant lines, power connections. Non-destructive testing of all external welds and joints. |
| 3–4 | SMLC-III containment system disassembly. Each of the 7 magnetic lattice layers removed individually, inspected for field homogeneity, coil resistance, and thermal damage. |
| 5–6 | Fold geometry shaping coils removed. Alignment verification, resistance measurement, thermal inspection. |
| 7–8 | Exotic matter feed system disassembly. Feed lines, injectors, metering valves, and flow sensors inspected for contamination, wear, and calibration drift. |
| 9–10 | Coolant system drain and inspection. Primary and secondary coolant loops, heat exchangers, pumps, and radiators. |
| 11–12 | Engine core disassembly. Internal structural inspection, mounting frame stress analysis, bearing inspection. |

### Phase 2: Component Replacement (Days 13–25)

All components are categorized as:
- **Condition-based:** Replace only if inspection reveals degradation beyond limits
- **Life-limited:** Replace regardless of condition at 10,000-hour interval

| Component | Category | Replacement Criteria |
|---|---|---|
| SMLC-III lattice layer coils | Condition-based | Replace if field homogeneity < 99.95% or resistance drift > 2% |
| SMLC-III active feedback sensors | Life-limited | Always replace at 10,000 hours |
| Fold geometry shaping coils (primary) | Condition-based | Replace if alignment > 0.1mm from specification |
| Fold geometry shaping coils (secondary) | Life-limited | Always replace at 10,000 hours |
| Exotic matter injectors | Life-limited | Always replace at 10,000 hours |
| Feed line seals and gaskets | Life-limited | Always replace |
| Coolant pumps | Condition-based | Replace if flow rate < 95% of rated |
| Heat exchangers | Condition-based | Replace if thermal efficiency < 90% of rated |
| Primary coolant fluid | Life-limited | Always replace (full flush and refill) |
| Engine mounting bolts (12 units) | Life-limited | Always replace at 10,000 hours |
| Emergency jettison explosive bolts | Life-limited | Always replace |
| FEMS-400 sensor heads (external) | Condition-based | Replace if calibration drift > 1% |

### Phase 3: Reassembly and Calibration (Days 26–38)

| Day | Task |
|---|---|
| 26–28 | Engine core reassembly. New mounting bolts torqued to specification. Internal structure verified. |
| 29–30 | Coolant system reassembly. Leak testing at 150% operating pressure. |
| 31–32 | Exotic matter feed system reassembly. Flow calibration with synthetic test fluid. |
| 33–34 | Fold geometry shaping coils installed and aligned. Laser alignment verification. |
| 35–36 | SMLC-III containment system reassembly. Layer-by-layer installation with field homogeneity verification at each stage. |
| 37–38 | Full system integration. Power-up sequence. SMLC-III energization without exotic matter. Thermal stability test (48 hours at operating temperature). |

### Phase 4: Testing (Days 39–45)

| Day | Task |
|---|---|
| 39–40 | Exotic matter loading (test quantity: 0.5 grams). Containment stability verification. |
| 41 | Static engine test: fold envelope generation without fold initiation (tethered test). |
| 42 | Short-range fold test: 1,000 km translation (unmanned drone). |
| 43 | Medium-range fold test: 100,000 km translation (unmanned drone). |
| 44 | Full-power certification test: 1 AU fold transit (unmanned drone). |
| 45 | Post-test inspection. Data review. Certification sign-off. |

## 4. Certification

Upon successful completion of all phases, the overhaul facility issues an Engine Serviceability Certificate valid for 10,000 hours of additional operation. The certificate is logged in the TFA Fleet Maintenance Database and a copy provided to the vessel's commanding officer.

## 5. Overhaul History Tracking

Each Mark-II engine maintains a cumulative overhaul history file. The file records:
- Date and facility of each overhaul
- Components replaced (with serial numbers)
- All inspection results
- Test results
- Certifying engineer's signature

This file accompanies the engine for its entire service life and is reviewed at each subsequent overhaul to identify trends.

## 6. Overdue Engines

Engines that exceed 10,000 hours without overhaul are restricted to 70% capacity and must be scheduled for overhaul within 500 additional hours. Engines exceeding 11,000 hours without overhaul are grounded.

---

*Filed under: TFA Fleet Maintenance Archive*
*[See: technical/mark-ii-operations-manual.md]*
*[See: technical/safety-alert-mark-ii-overheat-2255.md]*
