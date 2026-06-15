---
name: pm-document-release
description: >
  Use this skill after any AES project milestone, report issue, or scope
  change — to audit all live project documents and ensure they reflect what
  was actually delivered, not what was originally proposed. Triggers on phrases
  like "we just issued the report", "the inspection is done", "scope changed",
  "client approved the variation", "final issue", "close out the docs",
  "update the project file", or any situation where a deliverable has been
  issued and the supporting documents (proposal, method statement, transmittal
  register, contract, programme) may have drifted from reality. Prevents the
  AES project record from containing contradictions between what was proposed,
  what was contracted, and what was delivered.
---

# AES Document Release

Post-delivery document currency audit for [Your Organisation].
Scans all live project documents after a milestone issue and flags any
that have drifted from the actual scope, findings, or programme.

Adapted from the gstack `/document-release` methodology for AES
engineering practice.

**RULE: Every issued report or milestone creates a document debt — the gap
between what the project file says and what actually happened. This skill
clears that debt before it compounds into a contractual or professional
liability.**

---

## When to Run

Run after any of these events:

| Event | Why Docs Drift |
|---|---|
| Final report issued | Findings may differ from method statement; scope exclusions may have changed |
| Interim / preliminary report issued | Programme, scope, and fee records need to reflect partial delivery |
| Variation order agreed | Contract, proposal scope, and programme all need updating |
| Scope reduced (client decision) | Deliverable register, fee schedule, and programme need to reflect reduction |
| Inspection completed (but report pending) | Field data may have revealed conditions not anticipated in the method statement |
| Project paused or suspended | Status must be recorded in all documents before file is archived |
| Project handed over to another engineer | Every document must reflect current state for continuity |

---

## Phase 1 — Document Inventory

List all live project documents. For each AES project, the standard set is:

| Document | Ref | Status |
|---|---|---|
| Proposal | AES/PROP/YYYY/NNN | [current / stale / superseded] |
| Contract / LOA | AES/CON/YYYY/NNN | [current / stale / superseded] |
| Method Statement | AES/MS/YYYY/NNN | [current / stale / not produced] |
| Programme / Schedule | — | [current / stale / not produced] |
| Transmittal Register | AES/LTR/YYYY/NNN | [current / stale / not produced] |
| Deliverable Register | — | [current / stale / not produced] |
| Field Data Records | — | [filed / unfiled / missing] |
| Final Report(s) | AES/RPT/YYYY/NNN | [issued / draft / pending] |
| Invoice Record | — | [current / outstanding items] |

Flag any document that is absent and should exist for this project type.

---

## Phase 2 — Drift Detection

For each document in the inventory, check for drift against the current
project reality.

### 2.1 Scope Drift
Compare the scope of work as stated in:
- The **proposal** (what AES offered to do)
- The **contract** (what AES was contracted to do)
- The **issued report** (what AES actually did)

Flag any discrepancy:

```
SCOPE DRIFT FLAG:
  Document: [name and ref]
  Stated scope: [what the document says]
  Actual delivery: [what was actually done]
  Drift type: [ADDITION / OMISSION / SUBSTITUTION]
  Action required: [update document / issue variation record / note in retro]
```

### 2.2 Findings Drift
Compare the findings, recommendations, or conclusions in:
- The **method statement** (what AES expected to find / how results would
  be reported)
- The **issued report** (what AES actually found)

Flag if:
- The report contains findings not anticipated in the method statement
  (new defect types, access restrictions, additional elements inspected)
- The acceptance criteria applied differ from those stated in the
  method statement

### 2.3 Programme Drift
Compare:
- Proposed programme dates
- Actual mobilisation, inspection, and report issue dates

Flag if actual dates differ from proposed by more than 14 days, and record
the reason (client delay, AES delay, external).

### 2.4 Fee Drift
Compare:
- Contract fee (as executed)
- Any variations agreed (verbal or written)
- Invoices issued to date

Flag any uncontracted work performed but not invoiced, or any agreed
variation without a formal variation order.

---

## Phase 3 — Update Actions

For each drift flag, assign one of these actions:

| Action | When to Use |
|---|---|
| **AMEND** — update the document | Factual error, administrative correction, minor addition |
| **ISSUE VARIATION RECORD** — create a brief variation note | Scope addition or change agreed with client but not formally documented |
| **NOTE IN RETRO** — log in `pm-retro` but do not amend | Informational drift that doesn't affect contract or liability |
| **ESCALATE** — requires client discussion before any document change | Disputed scope, contradictory client instructions, potential claim |
| **NO ACTION** — drift is acceptable and documented | Deliberate deviation with client knowledge |

Produce an action list:

```
DOCUMENT UPDATE ACTION LIST:
  Project: [name]
  Date: [date]

  1. [document ref] — [AMEND / VARIATION RECORD / RETRO NOTE / ESCALATE / NO ACTION]
     Reason: [one line]
     Owner: [PM]
     Due: [date]

  2. [document ref] — [action]
     ...
```

---

## Phase 4 — Transmittal Register Update

After every report or document issue, the transmittal register must reflect:

| Field | Confirm |
|---|---|
| Document title correct | [ ] |
| Document reference correct | [ ] |
| Revision number updated | [ ] |
| Issue date recorded | [ ] |
| Recipient confirmed | [ ] |
| Method of transmission recorded (email / portal / hand) | [ ] |
| Client acknowledgement / receipt recorded (if required) | [ ] |

If the transmittal register does not exist for this project, create it now
using `pm-docx`.

---

## Phase 5 — Archive Check

Before closing a project file:

- [ ] All field data (photos, raw NDT readings, calibration records) filed
  in the project folder with legible naming convention
- [ ] All client communications (emails, meeting notes, instructions) filed
- [ ] Final report in PDF/A format for long-term archiving
- [ ] Equipment calibration certificates for the inspection period filed
  (these support the report's legal validity)
- [ ] Any [National Regulator] or regulatory submission receipts filed
- [ ] Invoice and payment records reconciled

---

## Output — Document Release Note

```
PM DOCUMENT RELEASE NOTE
Ref: AES/DRN/[YYYY]/[NNN]
Date: [date]
Project: [name]
Client: [name]
Trigger event: [what just happened — report issued, variation agreed, etc.]

DOCUMENTS REVIEWED:   [N]
DRIFT FLAGS RAISED:   [N]
ACTIONS ASSIGNED:     [N]

OPEN ACTIONS:
[list from Phase 3]

ARCHIVE STATUS:       [COMPLETE / INCOMPLETE — items outstanding]

Prepared by: [PM]
```

File this note in the project folder alongside the documents it covers.
```
