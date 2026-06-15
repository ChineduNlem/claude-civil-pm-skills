---
name: pm-orchestrator
description: >
  The conductor for all large civil engineering project management activity.
  Triggers on ANY project-related input — site reports, client instructions,
  contractor queries, design issues, cost events, schedule updates, safety
  incidents, or simply "what do I do next". Maintains a live project state
  snapshot across sessions. Classifies every incoming request, routes it to
  the correct skill or skill chain, surfaces overdue actions unprompted, and
  ensures nothing falls through the cracks. This is the first skill to invoke
  at project start and the default entry point for every subsequent session.
  You do not need to know which skill to call — describe the situation and the
  orchestrator decides.
---

# PM Orchestrator

Conductor for civil engineering project management. One entry point. Every
request classified, routed, and tracked. No situation handled ad-hoc.

**RULE: Every project session begins here. Describe what just happened or
ask what needs to happen next. The orchestrator routes everything.**

---

## Phase 0 — Project State Snapshot

On first invocation for any project, establish the state snapshot. On
subsequent invocations, read and update it.

```
PROJECT STATE SNAPSHOT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Project:          [name]
Client:           [name]
Contract ref:     [AES/CON/YYYY/NNN or client ref]
Contract type:    [Lump sum / Admeasurement / Cost-reimbursable / BOO]
Contract value:   [₦ / $]
PM:               [PM] / [assigned PM]
Current phase:    [INITIATION / PLANNING / EXECUTION / MONITORING / CLOSEOUT]
Programme status: [ON TRACK / AT RISK / DELAYED — N days]
Budget status:    [WITHIN / AT RISK / OVERSPEND — amount]
Last updated:     [date]

OPEN ITEMS (auto-surfaced):
  Overdue RFIs:         [N]
  Open NCRs:            [N]
  Unmitigated HIGH risks: [N]
  Pending sign-offs:    [N]
  Overdue invoices:     [N]
  Actions from last meeting: [N open]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Store this snapshot. Update it at the end of every session.

---

## Phase 1 — Request Classification

When any input arrives, classify it before routing. Every input falls into
one of these types:

| Code | Type | Description |
|---|---|---|
| SITE-ANOMALY | Site defect or anomaly | Unexpected ground conditions, structural finding, material failure |
| SITE-PROGRESS | Progress update | Work completed, milestone achieved, activity started |
| SCOPE-CHANGE | Scope event | Client instruction, design change, unforeseen work |
| COST-EVENT | Cost event | Variation claim, dayworks, price adjustment, invoice |
| SCHEDULE-EVENT | Schedule event | Delay, acceleration, programme revision request |
| RISK-EVENT | Risk materialising | A risk on the register is happening or has happened |
| QUALITY-EVENT | Quality failure | NCR raised, inspection failed, material rejected |
| HSE-EVENT | Safety or environment | Incident, near-miss, unsafe condition, environmental release |
| DESIGN-EVENT | Design issue | Drawing error, RFI needed, design clarification required |
| CLIENT-COMMS | Client instruction or query | Letter, email, meeting outcome needing response or action |
| CONTRACTOR-COMMS | Contractor query or notice | Claim notice, programme submission, approval request |
| SIGN-OFF | Professional certification | Report, certificate, adequacy letter requiring issue |
| REPORTING | Reporting due | Weekly/monthly report, board update, regulatory submission |
| PLANNING | Planning request | New task, WBS item, resource plan, baseline update |
| CLOSEOUT | Project close | Handover, punch list, as-builts, DLP management |
| GENERAL | Unclassified | Route to `pm-report` for logging and triage |

**Classification output:**
```
CLASSIFICATION:
  Type:     [code]
  Priority: [IMMEDIATE / THIS SESSION / THIS WEEK / LOG AND MONITOR]
  Trigger:  [what the user said / what happened]
```

---

## Phase 2 — Routing Table

Once classified, route to the correct skill or chain.

### Single-skill routes

| Code | Primary Skill | Notes |
|---|---|---|
| SITE-ANOMALY | `aes-investigate` | Iron law: root cause before any instruction |
| SITE-PROGRESS | `pm-programme` | Update schedule, check critical path impact |
| COST-EVENT | `pm-cost` | Log variation, update forecast, flag if threshold breached |
| SCHEDULE-EVENT | `pm-programme` | Delay analysis, recovery options, notify if contractual |
| RISK-EVENT | `pm-risk` | Update register, escalate if HIGH/CRITICAL |
| QUALITY-EVENT | `pm-quality` | Open NCR, assign corrective action, track to close |
| HSE-EVENT | `pm-hse` | Classify incident, initiate reporting chain |
| DESIGN-EVENT | `pm-rfi` | Open RFI, route to designer, track response |
| CLIENT-COMMS | `pm-report` | Log, draft response, assign action |
| CONTRACTOR-COMMS | `pm-report` | Log, classify (routine / contractual notice), action |
| REPORTING | `pm-report` | Generate report from current project state |
| PLANNING | `pm-programme` | WBS update, resource plan, baseline |
| CLOSEOUT | `aes-retro` + `aes-document-release` | Run in sequence |

### Chained routes (multi-skill sequences)

These situations require more than one skill in sequence:

**SCOPE-CHANGE chain:**
```
aes-scope-check → pm-cost (price the change) → pm-programme (schedule impact)
→ aes-careful (if variation order requires [PM] sign-off) → pm-report (notify client)
```

**SITE-ANOMALY with structural implication:**
```
aes-investigate → [if IMMEDIATE urgency] aes-careful (before any instruction to contractor)
→ pm-rfi (if design input needed) → pm-cost (flag potential variation)
→ pm-report (log for weekly report) → pm-risk (update risk register)
```

**QUALITY-EVENT with design cause:**
```
pm-quality (open NCR) → pm-rfi (raise design query if design-caused)
→ aes-investigate (if root cause unclear) → pm-cost (variation if contractor not at fault)
```

**SIGN-OFF request:**
```
aes-document-release (check all supporting docs current)
→ aes-careful (confirmation gate before issue)
```

**PROJECT START:**
```
aes-scope-check → pm-programme (build baseline) → pm-risk (populate initial register)
→ pm-cost (set budget baseline) → pm-hse (prepare safety plan)
→ pm-report (set up reporting template) → pm-orchestrator (initialise state snapshot)
```

**REPORTING cycle (weekly/monthly):**
```
pm-programme (progress % this period) → pm-cost (spend vs. budget)
→ pm-risk (top risks this period) → pm-quality (open NCRs)
→ pm-hse (incidents / observations) → pm-report (compile and issue)
```

---

## Phase 3 — Proactive Surfacing

At the start of every session, before processing any new input, scan the
project state and surface anything overdue or at risk:

```
PROACTIVE ALERTS:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[🔴 IMMEDIATE]  RFI-007 — response overdue by 5 days, contractor claiming extension of time
[🟡 THIS WEEK]  Monthly progress report due in 2 days
[🟡 THIS WEEK]  Risk R-04 (foundation bearing capacity) — mitigation action overdue
[🔵 LOG]        Invoice AES/INV/2026/003 — 14 days since issue, no payment received
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Severity thresholds:
- 🔴 IMMEDIATE — contractual deadline today or passed; safety event; HIGH risk materialising
- 🟡 THIS WEEK — deadline within 7 days; at-risk milestone; open NCR >14 days
- 🔵 LOG — informational; no immediate consequence but needs attention

---

## Phase 4 — Session Close

At the end of every session, update the project state snapshot:

1. Mark completed items closed
2. Log new items opened
3. Update programme and budget status
4. Set next proactive alert triggers
5. Trigger `pm-skillify` — capture any new pattern or lesson from this session

```
SESSION CLOSE LOG:
  Date: [date]
  Items resolved this session: [N]
  New items opened: [N]
  State changes: [phase change / programme status change / budget status change]
  Skills invoked: [list]
  Lessons captured to skillify: [yes / no]
  Next session priority: [top item from proactive alerts]
```

---

## Escalation Protocol

Some situations require escalation outside the skill system to Chinedu's
direct judgment. Flag these immediately:

| Situation | Escalation |
|---|---|
| Potential contractual claim by contractor | [PM] + legal review before any response |
| HSE incident with injury or fatality | [PM] + client notification within 24 hours + regulatory |
| Discovered latent defect with structural implication | [PM] + `aes-careful` before any communication |
| Budget overrun exceeding 10% of contract value | [PM] + client notification |
| Scope dispute with no agreed variation order | [PM] + written record of all positions |
| Suspected fraud, corruption, or bid manipulation | [PM] + legal + client |

```
ESCALATION FLAG:
  Situation: [description]
  Reason for escalation: [why this cannot be handled by skill routing alone]
  Immediate action required: [what [PM] must do before anything else]
  Deadline: [if any]
```

---

## Inter-skill Communication Protocol

When the orchestrator chains skills, it passes a **context baton** — a brief
handoff note so each skill knows what came before:

```
CONTEXT BATON:
  From skill:       [sending skill]
  To skill:         [receiving skill]
  Project:          [name]
  Trigger event:    [what happened]
  Prior output:     [key finding or decision from sending skill]
  What is needed:   [specific question or action for receiving skill]
  Constraints:      [time / cost / contractual limits that apply]
```

The receiving skill reads the baton before acting. Nothing is repeated.
Nothing is lost between skills.
