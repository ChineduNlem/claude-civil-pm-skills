---
name: pm-retro
description: >
  Use this skill at the close of any AES project, engagement, or inspection
  campaign — or at the end of any working week with active project activity.
  Triggers on phrases like "project is done", "we've issued the final report",
  "close out this job", "what did we learn from this", "weekly review",
  "how did that go", or any request to reflect on a completed or paused
  engagement. Produces a structured retrospective covering what was scoped vs.
  delivered, fee performance, scope drift, methodology issues, client
  relationship notes, and lessons to carry forward into future proposals.
  Run this before the next proposal on a similar job — learnings compound.
---

# AES Retro

Structured project retrospective for [Your Organisation]. Captures
what happened, what drifted, what was learned, and what to do differently
next time — before the next similar job is scoped.

Adapted from the gstack `/retro` methodology for AES engineering practice.

**RULE: Run this within one week of final report issue or project pause.
Memory degrades. Lessons not captured are lessons paid for twice.**

---

## Phase 1 — Project Reconstruction

Reconstruct the engagement from available records. Extract:

### 1.1 Scope vs. Delivery Gap

| Item | Proposed | Delivered | Variance |
|---|---|---|---|
| Deliverables | [from proposal] | [what was actually issued] | [additions / omissions] |
| Mobilisations | [proposed visits] | [actual visits] | [extra / fewer] |
| Duration | [proposed timeline] | [actual timeline] | [days over/under] |
| Fee | [contracted] | [recovered] | [% variance] |

Flag any line where variance exceeds 20%.

### 1.2 Scope Drift Events

List every instance where scope changed after contract execution:
- What was added or removed
- Who requested it (client, AES, site conditions)
- Whether it was charged, absorbed, or unresolved
- Whether it was covered by a variation order or verbal agreement only

Unresolved scope drift with no variation order = revenue leakage. Flag it.

### 1.3 Timeline Events

List any delays:
- Client-caused (late access, late data, late payment)
- AES-caused (resource conflict, rework, equipment availability)
- External (weather, regulatory, third-party)

---

## Phase 2 — Fee Performance

```
FEE PERFORMANCE SUMMARY:
  Contract value:          ₦ / $ [amount]
  Invoiced to date:        ₦ / $ [amount]
  Collected to date:       ₦ / $ [amount]
  Outstanding:             ₦ / $ [amount]
  Payment terms compliance: [on schedule / delayed — [N] days average]
  Effective rate (if time-based): [₦/day actual vs. ₦/day target]
```

### Recovery Assessment

| Question | Answer |
|---|---|
| Was the fee adequate for the work delivered? | Yes / No / Marginal |
| Was there unpriced work absorbed? | Yes / No — [describe] |
| Would the same scope be priced differently next time? | Yes / No — [how] |
| Was there a mobilisation cost not recovered? | Yes / No |

---

## Phase 3 — Technical Performance

### 3.1 Methodology Assessment
- Did the chosen method produce the required output to the required standard?
- Were there any method limitations that were not anticipated in the proposal?
- Was the equipment adequate, or were there capability gaps?
- Were there any findings that required re-inspection or re-testing?

### 3.2 Report Quality
- Was the first draft issued on schedule?
- How many revision cycles occurred?
- Were revisions due to client comments, AES errors, or scope clarification?
- Were there any findings in the report that were later challenged by the client
  or a third party?

### 3.3 Standards and Compliance
- Were the applicable standards correctly identified at proposal stage?
- Were there any standards gaps discovered during execution?
- Were any [National Regulator], API, or client-specific format requirements not anticipated?

---

## Phase 4 — Client Relationship

```
CLIENT ASSESSMENT:
  Client name:        [name]
  Relationship owner: [PM] / [other]
  Engagement type:    Direct / Via [intermediary]

  Payment behaviour:  [prompt / slow / disputed]
  Communication:      [responsive / unresponsive / high-maintenance]
  Scope management:   [clear / scope-creep / changed requirements mid-job]
  Technical competence of client representative: [high / moderate / low]
  Would AES pursue repeat work with this client?  [Yes / Yes with conditions / No]
  If conditions: [state them]
```

### Relationship Actions
List any follow-up actions for this client relationship:
- Outstanding invoice chase
- Variation order to formalise verbal scope additions
- Thank-you note / close-out communication
- Reference request
- Prequalification documentation to provide

---

## Phase 5 — Lessons Learned

### 5.1 What Went Well
List 3–5 specific things that worked — methodology, process, communication,
logistics. Be specific enough that these can be repeated.

### 5.2 What Failed or Underperformed
List 3–5 specific failures or near-misses. For each:
- What happened
- Root cause (pricing, planning, execution, client management, external)
- What to do differently next time

### 5.3 Proposal Lessons
Answer these directly:
- Was the scope definition adequate, or did we commit to ambiguous deliverables?
- Was the fee adequate for the risk?
- Were the payment terms appropriate for the client's payment behaviour?
- Was the `pm-scope-check` interrogation used before proposing? If not, would
  it have caught any of the issues that arose?

### 5.4 Carry-Forward Items
List 3–5 specific changes to make to:
- Future proposals for this type of work
- Standard scope exclusion language
- Standard assumptions register
- Equipment or capability gaps to address
- Pricing adjustments

---

## Phase 6 — AES Capability Record Update

Flag whether this project adds to AES's documented track record:

- [ ] New service line demonstrated (add to capability brochure)
- [ ] New sector or client type (add to client list)
- [ ] New standard or regulatory context navigated (document for future bids)
- [ ] Case study potential (strong outcome, novel methodology, measurable result)
  → If yes, flag for `pm-docx` case study write-up

---

## Output — Retrospective Record

```
PM PROJECT RETROSPECTIVE
Ref: AES/RETRO/[YYYY]/[NNN]
Date: [date]
Project: [name]
Client: [name]
Contract ref: [AES contract reference]

SCOPE VARIANCE:      [summary — on scope / over scope / under scope]
FEE PERFORMANCE:     [adequate / marginal / loss]
TIMELINE:            [on time / [N] days late — reason]
CLIENT RATING:       [pursue repeat / pursue with conditions / do not pursue]

TOP 3 LESSONS:
1.
2.
3.

CARRY-FORWARD ACTIONS:
1.
2.
3.

CAPABILITY RECORD UPDATE NEEDED:  [Yes / No]

Prepared by: [PM]
```

File this alongside the project folder. Reference it before scoping the next
similar engagement.
