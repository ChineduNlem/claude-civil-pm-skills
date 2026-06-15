# civil-pm-skills

> A full-stack AI skill suite for civil and structural engineering project management. Built for Claude. MIT licensed.

**16 skills. One orchestrator. Every civil PM workflow covered.**

---

## What this is

A collection of Claude skills that turns your AI assistant into a structured civil engineering project management team. One entry point — describe what just happened on site and the orchestrator routes everything: risk, programme, cost, quality, HSE, RFI, reporting. State persists across sessions. Lessons accumulate over time.

Built by a practising structural engineer (COREN-registered, 19 years offshore/onshore Nigeria and West Africa). Not a software team doing civil PM theory. Every workflow has been tested against real project conditions.

---

## The problem this solves

Claude is excellent at one-off tasks. It is poor at maintaining project state, routing the right action for the right event, and compounding lessons across multiple projects. This skill suite adds all three.

Without it: you describe the situation, Claude answers generally, nothing is tracked.  
With it: you describe the situation, the orchestrator classifies it, routes it to the correct skill, updates the project state, and surfaces what else needs attention.

---

## Skills

### Conductor layer
| Skill | What it does |
|---|---|
| `orchestrator` | Single entry point. Classifies every input, routes to correct skill or chain, surfaces overdue items at session start |
| `state` | Session persistence. Generates a compact state block at session end; parses it at session start. Solves the context loss problem between conversations |
| `skillify` | Experience accumulator. Captures lessons from every solved problem. Retrieves relevant prior experience before tackling new problems |

### PM suite
| Skill | What it does |
|---|---|
| `risk` | Risk register lifecycle — identify, score (5×5 matrix), assign, mitigate, escalate, close |
| `programme` | Schedule management — WBS, milestones, critical path, delay analysis, earned value |
| `cost` | Budget control — contract sum, variation log, forecast final account, invoice register |
| `quality` | ITP, NCR lifecycle (MINOR/MAJOR/CRITICAL), material submittal register |
| `hse` | Safety plan, MSRA register, incident classification, statutory reporting |
| `report` | Progress reports (weekly/monthly), meeting minutes, correspondence, action register |
| `rfi` | RFI and submittal register, drawing register, late-response escalation |
| `output` | Output integration — routes PM content to Word documents and Excel workbooks |

### Engineering layer
| Skill | What it does |
|---|---|
| `investigate` | Root cause investigation protocol. Iron law: no remedy without root cause first |
| `scope` | Pre-proposal interrogation. Six forcing questions before any scope is committed |
| `careful` | Professional sign-off gate. Hold point before issuing any consequential document |
| `retro` | Project close-out retrospective. Fee performance, scope drift, lessons learned |
| `document-release` | Post-delivery document audit. Catches drift between what was proposed vs. delivered |

---

## Quick start

**New project:**
```
Describe your project to Claude, then say: "Start a new project with civil-pm-skills."
The orchestrator will ask for the essentials and build your project state.
```

**Continuing a project:**
```
Paste your saved state block into the conversation.
The orchestrator restores full context automatically.
```

**Handling a site event:**
```
"The contractor just found soft ground at 1.5m depth in foundation trench 3."
→ Orchestrator classifies: SITE-ANOMALY
→ Routes to: investigate (root cause first) → rfi (if design input needed)
  → risk (update register) → cost (flag potential variation)
```

**End of session:**
```
"Save state."
→ Generates a compact state block to save externally.
→ Paste it at the start of your next session to restore context.
```

---

## Installation

### Claude.ai (no code required)
1. Download the `skills/` folder
2. Upload skills to your Claude skills directory: `Settings → Skills → Add skill folder`
3. Start a conversation and describe your project

### Claude Code (CLI)
```bash
git clone https://github.com/[your-handle]/civil-pm-skills.git ~/.claude/skills/civil-pm-skills
```
Add to your project's `CLAUDE.md`:
```markdown
## civil-pm-skills
Available skills: /orchestrator, /state, /skillify, /risk, /programme, /cost,
/quality, /hse, /report, /rfi, /output, /investigate, /scope, /careful, /retro,
/document-release
```

---

## Workflow

```
Think → Scope → Plan → Execute → Monitor → Report → Close
  ↓       ↓       ↓       ↓          ↓         ↓       ↓
scope  careful  risk   investigate  risk    report   retro
        careful programme  rfi      programme output  document-
                cost    quality    cost             release
                        hse        quality
                                   hse
```

Each skill feeds the next. The orchestrator manages routing. State persists the context.

---

## State persistence

Claude.ai starts every conversation fresh. `state` solves this:

**Session end:** `state` generates a compact block — programme status, cost status, open items, critical flags, next priority.

**Session start:** Paste the block. `state` parses it, restores full context, runs proactive alerts.

Save your state block in: Obsidian, Notes, a text file — anywhere. One paste restores everything.

---

## Requirements

- Claude (claude.ai or Claude Code) — any current model
- For Excel outputs: Python + openpyxl (`pip install openpyxl`)
- For Word outputs: Python + python-docx (`pip install python-docx`)

No other dependencies. No external services. No API keys.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Areas where contributions are most needed:

- Contract administration layer (FIDIC Red Book, NEC4)
- Offshore/marine project overlay
- Procurement and tendering workflow
- Regional regulatory contexts (UK CDM, US OSHA, Australian WHS)
- Additional language support

---

## Who built this

Structural and civil engineer with 19 years of offshore and onshore project experience in Nigeria and West Africa (oil and gas infrastructure, FPSO, marine, buildings, industrial). This suite was built to solve real problems encountered managing real projects. It is used in practice, not just published.

---

## License

MIT. Free forever. Fork it, adapt it, improve it.

If it helps you, a star helps others find it.
