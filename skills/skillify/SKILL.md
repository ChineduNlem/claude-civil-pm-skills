---
name: pm-skillify
description: >
  Accumulates experience from every project management and engineering
  problem solved, building a growing knowledge base that makes every
  subsequent skill invocation smarter. Triggers automatically at session
  close via pm-orchestrator, and manually on phrases like "remember this",
  "log this lesson", "save this pattern", "we should remember next time",
  "add to experience base", or "skillify this". Also triggers when a
  particularly difficult investigation, scope negotiation, or quality event
  is resolved — the harder the problem, the more valuable the capture.
  Over time, skillify transforms the skill suite from a static toolkit into
  a learning system that reflects AES's accumulated project intelligence.
---

# PM Skillify

Experience accumulator for the AES PM skill suite. Captures patterns,
lessons, and solutions from every problem solved. Retrieves relevant
experience before every new problem is tackled.

**The core idea:** Every problem AES solves is a template for the next
similar problem. Without capture, that template lives only in memory
and degrades. With capture, it compounds — each solved problem makes
the next one faster, cheaper, and lower risk.

---

## Two Modes

### MODE A — CAPTURE (after a problem is solved)
Triggered at session close, or manually when a lesson is identified.

### MODE B — RETRIEVE (before a new problem is tackled)
Triggered by the orchestrator before routing any non-trivial request.
Search the experience base for relevant prior patterns.

---

## MODE A: CAPTURE PROTOCOL

### Step 1 — Identify What Is Worth Capturing

Not everything needs to be captured. Apply this filter:

**Capture if any of the following are true:**
- The problem took more than one attempt to solve
- The solution involved a non-obvious decision or method
- The outcome revealed a gap in the original proposal or scope
- The client relationship was tested (dispute, complaint, unexpected expectation)
- The solution contradicts conventional practice or common assumption
- It cost AES money, time, or reputation that could have been avoided
- It produced a result significantly better than expected — and it's repeatable

**Do not capture:**
- Routine administrative tasks with no decision content
- Problems solved identically to prior captures (check first — update instead)
- Client-confidential information that should not generalise to other projects

### Step 2 — Extract the Experience Record

For each capture, produce a structured experience record:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EXPERIENCE RECORD
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ID:               EXP-[YYYY]-[NNN]
Date:             [date]
Project context:  [project type / sector / scale — anonymised if needed]
Skills involved:  [list of skills that handled this]

SITUATION:
[2–3 sentences: what was the trigger? what was at stake?]

WHAT WAS TRIED FIRST:
[what the initial approach was — even if wrong]

WHAT ACTUALLY WORKED:
[the solution or approach that resolved the situation]

WHY IT WORKED:
[the underlying principle — not just what, but why]

WHAT WOULD HAVE HELPED TO KNOW EARLIER:
[the piece of information, standard, or context that would have
 accelerated resolution if available at the start]

PATTERN TAGS:
[3–6 keywords for retrieval — e.g. foundation, NCR, scope-creep,
 client-dispute, tank-calibration, weld-defect, delay-claim]

APPLICABLE SKILL UPDATES:
[does this suggest a change to any existing skill? If yes, which
 skill and what change — flag for review, do not auto-update]

CONFIDENCE:       [HIGH / MEDIUM / LOW]
GENERALISABILITY: [UNIVERSAL / SECTOR-SPECIFIC / PROJECT-SPECIFIC]
  If sector-specific: [oil & gas / civil buildings / offshore / onshore / NDT]
  If project-specific: [note why it may not generalise]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 3 — Duplication Check

Before filing a new experience record:
- Search existing records for the same pattern tags
- If a closely related record exists, **update it** (increment a usage count,
  add the new variation) rather than creating a duplicate
- If the new experience **contradicts** an existing record, flag the conflict
  explicitly — do not silently overwrite

```
DUPLICATION CHECK:
  Related records found: [EXP-IDs]
  Action: [NEW RECORD / UPDATE EXISTING / FLAG CONFLICT]
  Reason: [one line]
```

### Step 4 — Decay Weighting

Older records are less reliable than recent ones. Apply decay:

| Record age | Weight |
|---|---|
| < 6 months | Full weight — retrieve at full confidence |
| 6–18 months | Partial weight — retrieve with note "confirm still applicable" |
| > 18 months | Low weight — retrieve as background reference only |
| > 36 months | Archive — do not surface in active retrieval unless explicitly searched |

When a record is retrieved and confirmed still applicable, reset its age.
When a record is retrieved and found outdated, update or archive it.

---

## MODE B: RETRIEVE PROTOCOL

### Step 1 — Trigger

Retrieval is triggered by the orchestrator before routing any request
classified as SITE-ANOMALY, SCOPE-CHANGE, QUALITY-EVENT, COST-EVENT,
or RISK-EVENT — the five types most likely to benefit from prior experience.

Also triggered manually by the user with: "have we seen this before?",
"what do we know about this?", "check the experience base".

### Step 2 — Query Construction

Extract pattern tags from the incoming situation:
- Structural type (RC, steel, foundation, tank, pipeline)
- Defect or event type (cracking, settlement, NCR, delay, claim)
- Phase (design, construction, commissioning, operation)
- Sector (oil & gas, civil, offshore, onshore)
- Any named standards involved

Search experience records for matching tags.

### Step 3 — Retrieval Output

Present matching records before the problem is handled:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EXPERIENCE RETRIEVAL
Query tags: [list]
Records found: [N]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[EXP-2025-007] | Confidence: HIGH | Age: 4 months
Pattern: foundation settlement, RC building, differential cracking
What worked: Half-cell potential mapping before any repair spec —
  revealed active corrosion as primary driver, not loading.
  Changed the entire remediation approach.
Watch out for: Client will push for cosmetic repair. Hold the line
  on root cause investigation first.

[EXP-2024-019] | Confidence: MEDIUM | Age: 14 months — confirm still applicable
Pattern: scope-creep, NDT inspection, verbal client instruction
What worked: Immediately followed up verbal instruction with a
  written record email (same day). Variation order raised within
  48 hours. Client accepted.
Watch out for: If verbal instruction is not confirmed in writing
  within 48 hours, the variation becomes very hard to recover.

RECOMMENDATION:
Apply EXP-2025-007 pattern to current situation. Proceed with
half-cell potential mapping before specifying any repair.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

If no relevant records are found:
```
No matching experience records. This may be a novel situation.
Proceed with standard skill protocol and capture the outcome.
```

---

## Skill Update Feed

When a captured experience suggests a change to an existing skill,
log a skill update proposal:

```
SKILL UPDATE PROPOSAL
Skill:          [skill name]
Proposed change: [what to add, modify, or remove]
Based on:       [EXP-ID]
Confidence:     [HIGH / MEDIUM / LOW]
Status:         PENDING REVIEW BY [PM]
```

Skill updates are never applied automatically. They are presented to
Chinedu for review and approval. The experience base learns; the skills
update only with human confirmation.

---

## Experience Base Health

At the start of each month, run a health check:

```
EXPERIENCE BASE HEALTH
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total records:          [N]
Active (< 18 months):   [N]
Ageing (18–36 months):  [N] — review recommended
Archive candidates:     [N] — present list
Conflicts flagged:      [N] — present for resolution
Skill update proposals pending: [N] — present for [PM] review
Most retrieved pattern: [tag] — [N times]
Least used records:     [list top 5 — candidates for archiving]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Experience Categories

Organise all records under these categories for faster retrieval:

| Category | Code | Description |
|---|---|---|
| Structural investigation | STR | Defects, anomalies, root cause findings |
| NDT methodology | NDT | Method selection, instrument performance, interpretation |
| Scope and commercial | COM | Scope definition, variation, pricing, claims |
| Client management | CLT | Instructions, disputes, expectations, communication |
| Quality and compliance | QUA | NCRs, hold points, inspection outcomes |
| Schedule and programme | SCH | Delays, acceleration, critical path events |
| HSE | HSE | Incidents, near-misses, unsafe conditions |
| Design coordination | DES | RFIs, design errors, drawing issues |
| Regulatory | REG | [National Regulator], API, COREN, DPR interactions |
| Cross-cutting | XCT | Lessons that apply across multiple categories |

Every record carries one primary category and up to two secondary categories.
