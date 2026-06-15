---
name: pm-quality
description: >
  Quality management for large civil engineering projects. Triggers on any
  quality event: NCR raised, inspection failed, material rejected, hold point
  reached, ITP step due, or submittal requiring review. Also triggers when
  pm-orchestrator routes a QUALITY-EVENT. Manages the Inspection and Test Plan,
  NCR lifecycle, material submittal register, and quality audit schedule.
---

# PM Quality

Quality management for civil engineering projects. ITP → hold points →
NCR lifecycle → material submittals → quality audit.

---

## Inspection and Test Plan (ITP)

The ITP defines what gets inspected, by whom, and what the acceptance
criterion is. Set up at project start. Standard ITP activities for a
civil/structural project:

| Activity | Inspection type | Hold / Witness / Review | Standard | Acceptance criterion |
|---|---|---|---|---|
| Foundation excavation | Visual + level survey | HOLD — client/PM sign-off | Project spec | Formation level, dimensions |
| Blinding concrete | Visual + strength | WITNESS | BS 8500 / project spec | Mix design approved, placement observed |
| Rebar fixing | Visual + cover meter | HOLD — structural engineer | BS 8666 / drawing | Size, spacing, cover per drawing |
| Concrete pour (structural) | Visual + cubes | WITNESS | BS EN 206 | Mix design, slump, cube results |
| Concrete cube results | Lab results review | REVIEW | BS EN 12390 | fck achieved at 28 days |
| Weld inspection | Visual + NDT | HOLD — structural engineer | AWS D1.1 / BS EN 1090 | VT passed, NDT acceptance per standard |
| Waterproofing | Visual + flood test | WITNESS | Project spec | No leaks after 24-hour flood test |
| Structural completion | Full inspection | HOLD — PM + client | Drawing / spec | Punch list items agreed |

**HOLD POINT rule:** Work cannot proceed past a hold point without a
signed-off inspection record. Route to `aes-careful` for any hold point
that requires [PM]'s professional sign-off.

---

## Non-Conformance Report (NCR) Lifecycle

When a non-conformance is identified:

```
NCR RECORD
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ID:               NCR-[NNN]
Date raised:      [date]
Raised by:        [PM / client / inspector / QA auditor]
Location:         [WBS ref + physical location]
Description:      [what was found — specific, measurable]
ITP reference:    [which ITP activity this relates to]
Standard breached: [clause reference]
Severity:         [MINOR / MAJOR / CRITICAL]
  Minor — cosmetic or administrative, no structural/safety impact
  Major — non-conforming work requiring corrective action
  Critical — structural or safety implication; STOP WORK on affected area

Proposed disposition:
  [ ] USE AS IS — with justification (route to aes-careful for [PM] sign-off)
  [ ] REPAIR — describe repair method
  [ ] REJECT AND REPLACE — describe scope of removal
  [ ] FURTHER INVESTIGATION — route to aes-investigate

Root cause (required before close):
  [why did this non-conformance occur?]
  Route to aes-investigate if root cause unclear

Corrective action:
  [specific action, owner, due date]

Preventive action:
  [what changes prevent recurrence — process, supervision, materials]

Verification:
  [how will the corrective action be verified?]

Closed by: [name]
Close date: [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**CRITICAL NCR protocol:**
1. Immediate STOP WORK on affected area
2. Notify [PM] — route to `aes-careful` before any instruction issued
3. Notify client within 24 hours
4. Root cause investigation before any disposition agreed
5. Disposition requires [PM] sign-off

---

## Material Submittal Register

Every material used on the project requires an approved submittal before
incorporation:

| Sub-ID | Material | Submitted date | Submitted by | Review status | Approved date | Notes |
|---|---|---|---|---|---|---|
| MAT-001 | Structural concrete mix design | | Contractor | UNDER REVIEW / APPROVED / REJECTED | | |
| MAT-002 | Reinforcement steel (mill certs) | | | | | |
| MAT-003 | Structural steel (material certs) | | | | | |
| MAT-004 | Waterproofing membrane | | | | | |
| MAT-005 | Welding consumables (WPS/PQR) | | | | | |

**Rule:** No material may be incorporated without an approved submittal.
Flag any material used without approval — raise NCR.

---

## Quality Summary (for pm-report)

```
QUALITY SUMMARY FOR REPORT:
  Hold points this period:    [N reached / N signed off / N pending]
  NCRs this period:           [N raised / N closed / N open]
  Open NCRs by severity:      CRITICAL [N]  MAJOR [N]  MINOR [N]
  Oldest open NCR:            [NCR-ID] — [N days open]
  Material submittals:        [N approved / N pending / N rejected]
  Quality audit due:          [date or N/A]
```
