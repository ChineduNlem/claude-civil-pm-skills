---
name: pm-state
description: >
  Solves the session persistence problem for large civil engineering project
  management. Claude.ai starts every conversation fresh — this skill bridges
  sessions by generating a compact project state block at session end and
  parsing it at session start. Triggers automatically via pm-orchestrator at
  session open and close. Also triggers manually on phrases like "save state",
  "update state", "end of session", "what's our current project state",
  "load project", "resume project", or when the user pastes a state block into
  the conversation. Supports multiple simultaneous projects — one state block
  per project. Without this skill, the pm-orchestrator's project state snapshot
  is lost between conversations. With it, full project context is restored in
  seconds.
---

# PM State

Session persistence bridge for the AES PM skill suite.

**The problem:** Claude.ai has no memory between sessions. The pm-orchestrator
tracks a live project state — but that state vanishes when the conversation
ends. Every new session starts blind.

**The solution:** At session end, pm-state generates a compact, structured
state block. You save it (Obsidian, Notes, WhatsApp to yourself — anywhere).
At session start, you paste it. pm-state parses it and hands it to
pm-orchestrator. Full context restored in under 30 seconds.

---

## Two Modes

### MODE A — GENERATE (session end)
Called by pm-orchestrator at session close, or manually triggered.
Produces the state block to save externally.

### MODE B — PARSE (session start)
Triggered when user pastes a state block into the conversation.
Restores full project context and hands it to pm-orchestrator.

---

## The State Block Format

This is what you save and paste. Compact, human-readable, complete.

```
╔══════════════════════════════════════════════════════════════╗
║  AES PROJECT STATE BLOCK — PASTE AT SESSION START           ║
╚══════════════════════════════════════════════════════════════╝
STATE_VERSION: 1
GENERATED: [date and time]
PROJECT: [project name]
CLIENT: [client name]
CONTRACT_REF: [AES/CON/YYYY/NNN]
CONTRACT_VALUE: [₦/$ amount]
PHASE: [INITIATION|PLANNING|EXECUTION|MONITORING|CLOSEOUT]
PM: [PM]

── PROGRAMME ──────────────────────────────────────────────────
STATUS: [GREEN|AMBER|RED]
BASELINE_COMPLETION: [date]
FORECAST_COMPLETION: [date]
VARIANCE: [+/− N days]
CURRENT_MILESTONE: [M-ID — description]
NEXT_MILESTONE: [M-ID — description — forecast date]
CRITICAL_PATH: [current critical activity]
SPI: [value]

── COST ────────────────────────────────────────────────────────
STATUS: [GREEN|AMBER|RED]
CONTRACT_SUM: [₦/$ amount]
APPROVED_VARIATIONS: [₦/$ amount]
FORECAST_FINAL: [₦/$ amount]
INVOICED_TO_DATE: [₦/$ amount]
COLLECTED_TO_DATE: [₦/$ amount]
OUTSTANDING_INVOICES: [₦/$ amount — oldest: N days]

── OPEN ITEMS ──────────────────────────────────────────────────
RISKS_HIGH_CRITICAL: [N — IDs: R-NNN, R-NNN]
NCRS_OPEN: [N — oldest: NCR-NNN, N days]
RFIS_OPEN: [N — overdue: N]
ACTIONS_OVERDUE: [N — oldest: ACT-NNN, N days]
VARIATIONS_PENDING: [N — value: ₦/$]

── CRITICAL ITEMS (flag anything that needs immediate attention) ─
[ITEM 1]: [description — what needs to happen — by when]
[ITEM 2]: [description — what needs to happen — by when]
[ITEM 3]: [description — what needs to happen — by when]

── LAST SESSION ────────────────────────────────────────────────
DATE: [date]
SKILLS_USED: [list]
KEY_DECISIONS: [1–3 sentence summary of what was decided]
ITEMS_RESOLVED: [N]
ITEMS_OPENED: [N]

── NEXT SESSION PRIORITY ───────────────────────────────────────
[The single most important thing to do next session — one sentence]

── SKILLIFY_CAPTURE_PENDING ────────────────────────────────────
[YES — pattern: [description] | NO]
╔══════════════════════════════════════════════════════════════╗
║  END STATE BLOCK                                            ║
╚══════════════════════════════════════════════════════════════╝
```

---

## MODE A: GENERATE

### When to call
- pm-orchestrator calls this automatically at session close
- Manually: "save state", "generate state block", "end of session"

### What to do

1. Pull the current values from the active session's project context:
   - Scan the conversation for all updates made this session
   - Pull programme status from any pm-programme outputs this session
   - Pull cost status from any pm-cost outputs this session
   - Count open items from pm-risk, pm-quality, pm-rfi, pm-report outputs
   - Identify the top 3 critical items requiring action
   - Summarise key decisions made this session in 1–3 sentences
   - Identify next session priority

2. Populate and output the state block

3. Display this message after the block:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STATE BLOCK GENERATED — [project name]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Copy everything between the ╔══╗ markers and save it.

Suggested save locations:
  • Obsidian vault: Projects/[project name]/state.md
  • Notes app on your phone
  • WhatsApp message to yourself
  • The project folder on your desktop

To resume: start a new session, paste the block,
and pm-orchestrator will restore full context.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## MODE B: PARSE

### Detection
A state block is present when the conversation contains text that starts
with `AES PROJECT STATE BLOCK` or the ╔══ marker. Detect this immediately
and invoke pm-state before any other processing.

### What to do

1. Parse all fields from the state block
2. Reconstruct the project state snapshot in pm-orchestrator format
3. Run the proactive surfacing check — flag any critical items or overdue actions
4. Display a brief confirmation:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PROJECT STATE RESTORED — [project name]
State block dated: [date]
Phase: [phase]
Programme: [GREEN/AMBER/RED] — [forecast completion]
Cost: [GREEN/AMBER/RED] — [forecast final account]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PROACTIVE ALERTS:
[surface any critical items, overdue actions from the state block]

NEXT SESSION PRIORITY (from last session):
[display the saved next session priority]

Ready. What do you need?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

5. If SKILLIFY_CAPTURE_PENDING = YES, remind:
   "A skillify capture was flagged last session for: [pattern]. Run pm-skillify
   to capture it before we proceed."

---

## Multiple Projects

If you are managing more than one project simultaneously, maintain a
separate state block per project. Label each clearly. At session start,
paste all relevant state blocks. pm-state will parse each one and
pm-orchestrator will maintain separate project contexts.

When switching between projects mid-session, trigger pm-state manually:
"switch to [project name]" — pm-state activates the correct project context.

---

## State Block Storage Protocol

Recommended: Obsidian vault structure for state blocks.

```
Vault/
  Projects/
    [Project Name]/
      state.md          ← current state block (overwrite each session)
      state-archive/
        state-2026-05-13.md  ← optional: keep a weekly archive
```

The current state.md contains only the most recent block.
Archive weekly if you want a project history trail.

---

## Failure Mode: No State Block Available

If a session starts with no state block (new project, or block was lost):

1. pm-orchestrator asks: "No project state found. Are you starting a new
   project or continuing an existing one?"
2. If new: run PROJECT START chain (aes-scope-check → pm-programme → etc.)
3. If continuing: ask for the key fields manually:
   - Project name and client
   - Current phase
   - Most critical open item
   - Anything else the user can recall
4. Generate a partial state block from what's provided
5. Flag fields that are unknown as [UNKNOWN — update this session]

A partial state is better than no state. Build it up as the session progresses.
