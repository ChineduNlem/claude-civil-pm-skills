---
name: pm-programme
description: >
  Schedule management for large civil engineering projects. Triggers on any
  programme-related input: milestone updates, progress reports, delay events,
  acceleration requests, baseline changes, or requests to review the schedule.
  Also triggers when pm-orchestrator routes a SCHEDULE-EVENT or SITE-PROGRESS
  event. Manages WBS, critical path, earned value, delay analysis, and recovery
  planning. Works in both planning mode (before construction) and execution
  mode (during construction).
---

# PM Programme

Schedule management for civil engineering projects. Baseline → track →
analyse → recover.

---

## Work Breakdown Structure (WBS)

Standard WBS for a civil building / infrastructure project. Adapt per project:

```
Level 1: PROJECT
  Level 2: 1.0 PROJECT MANAGEMENT
    1.1 Project initiation and mobilisation
    1.2 Design management
    1.3 Procurement
    1.4 Reporting and administration
    1.5 Closeout

  Level 2: 2.0 CIVIL AND STRUCTURAL WORKS
    2.1 Site clearance and preparation
    2.2 Earthworks and excavation
    2.3 Foundation works
    2.4 Substructure (basement / ground floor)
    2.5 Superstructure (columns, beams, slabs per floor)
    2.6 Roof structure
    2.7 External works and drainage

  Level 2: 3.0 ARCHITECTURAL WORKS
    3.1 Masonry and blockwork
    3.2 Finishes (floor, wall, ceiling)
    3.3 Doors, windows, ironmongery
    3.4 Waterproofing and roofing

  Level 2: 4.0 MEP WORKS
    4.1 Mechanical
    4.2 Electrical
    4.3 Plumbing and drainage

  Level 2: 5.0 COMMISSIONING AND HANDOVER
    5.1 Testing and commissioning
    5.2 Punch list clearance
    5.3 As-built documentation
    5.4 Practical completion
```

---

## Milestone Register

Track these key milestones for every project:

| ID | Milestone | Baseline date | Forecast date | Actual date | Variance |
|---|---|---|---|---|---|
| M-01 | Notice to Proceed | | | | |
| M-02 | Design complete / Approved for Construction | | | | |
| M-03 | Site mobilisation complete | | | | |
| M-04 | Foundation works complete | | | | |
| M-05 | Structure to roof level | | | | |
| M-06 | Watertight / enclosed | | | | |
| M-07 | MEP rough-in complete | | | | |
| M-08 | Finishes complete | | | | |
| M-09 | Commissioning complete | | | | |
| M-10 | Practical Completion | | | | |
| M-11 | Final Account agreed | | | | |

---

## Progress Tracking

Each reporting period, record:

```
PROGRESS UPDATE
Period: [week/month ending date]

Activity updates:
  [WBS item] — [% complete this period] — [% complete cumulative] — [notes]

Milestones this period:
  [M-ID] — [ACHIEVED on date / FORECAST date / DELAYED — new forecast]

Critical path status:
  Current critical path: [list critical activities]
  Float on near-critical activities: [days]
  Critical path change since last period: [yes/no — describe change]
```

---

## Delay Analysis

When a delay is reported:

### Step 1 — Classify the delay
| Type | Description | Entitlement |
|---|---|---|
| Excusable compensable | Client-caused (instruction change, late info, access denial) | Time + money |
| Excusable non-compensable | Force majeure, exceptional weather, third-party | Time only |
| Non-excusable | Contractor-caused (resource shortage, poor planning) | No entitlement |

### Step 2 — Quantify
- Identify the delayed activity
- Check if it is on the critical path
- If on critical path: delay to completion = delay to this activity (less any float)
- If off critical path: no completion impact unless float is consumed
- Calculate completion date impact

### Step 3 — Document
```
DELAY RECORD
  ID: DEL-[NNN]
  Activity affected: [WBS reference]
  Delay type: [EXCUSABLE COMPENSABLE / EXCUSABLE NON-COMPENSABLE / NON-EXCUSABLE]
  Cause: [description]
  Duration: [calendar days]
  Critical path impact: [YES — N days to completion / NO — N days float consumed]
  Notified to client: [yes/no — date]
  Contractor notice received: [yes/no — date]
  EOT claim anticipated: [yes/no]
```

### Step 4 — Recovery options
If delay impacts completion:
1. Acceleration of successor activities (cost implication — route to `pm-cost`)
2. Re-sequencing (logic change — update schedule and re-check critical path)
3. Additional resources (contractor cost — check contract for acceleration provisions)
4. Revised completion date (notify client — route to `pm-report`)

---

## Earned Value Snapshot

At each reporting period (if sufficient data):

| Metric | Formula | Value | Status |
|---|---|---|---|
| Planned Value (PV) | Budget for work scheduled | | |
| Earned Value (EV) | Budget for work completed | | |
| Actual Cost (AC) | Cost actually incurred | | |
| Schedule Variance (SV) | EV − PV | | + ahead / − behind |
| Cost Variance (CV) | EV − AC | | + under / − over |
| SPI (Schedule Performance Index) | EV / PV | | <1 behind, >1 ahead |
| CPI (Cost Performance Index) | EV / AC | | <1 over, >1 under |
| EAC (Estimate at Completion) | BAC / CPI | | |

Report to `pm-report` if SPI < 0.85 or CPI < 0.90 — threshold for client notification.
