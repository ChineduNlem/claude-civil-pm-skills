---
name: pm-scope-check
description: >
  Use this skill BEFORE writing any AES proposal, quoting any job, selecting
  any methodology, or committing to any scope of work. Triggers on phrases like
  "I want to propose...", "we should quote for...", "the client wants...",
  "I'm thinking of offering...", "what should I scope for...", or any situation
  where Chinedu is about to define what AES will deliver to a client. Also
  triggers when a new project is described without a formal scope challenge
  having occurred. The purpose is to interrogate the assumed scope, reframe the
  client's real problem, and surface alternatives before a single word of the
  proposal is written. Prevents scope underpricing, methodology misfit, and
  commitment to deliverables that don't solve the actual problem.
---

# AES Scope Check

Pre-proposal interrogation protocol for [Your Organisation]. Forces
the real problem to the surface before scope, fee, or methodology is committed.

Adapted from the gstack `/office-hours` methodology for AES engineering and
inspection practice.

**RULE: No proposal draft, no fee estimate, no methodology selection — until
this interrogation is complete. Scoping before framing is how AES ends up
underpaid for overdelivery.**

---

## Phase 1 — Receive and Restate

When the user describes a potential project or client request:

1. **Restate** what you heard in one sentence — not what was said, but what
   was meant: the problem the client has, not the service they asked for.
2. **Flag the gap** between what the client asked for and what they actually
   need (if one exists).

Example:
> Client asked for: "Tank calibration for two tanks"
> What they actually need: "A defensible volumetric baseline for fiscal
> custody transfer compliance — calibration is the method, not the goal"

This reframe may change the scope, the deliverable, and the fee.

---

## Phase 2 — Six Forcing Questions

Work through these in order. Ask only the ones that are unanswered from the
context already provided. Do not ask questions the user has already answered.

### Q1 — What is the actual consequence if this is not done?
*Not the project rationale — the real downstream consequence for the client.*
- Is this regulatory / compliance-driven?
- Is it insurance / underwriting-driven?
- Is it a precondition for another project?
- Is the client under pressure from a principal (operator, JV partner, bank)?

This determines urgency, leverage, and whether AES is solving a pain or a
preference.

### Q2 — What does "success" look like to the client — in their words?
*Not what the deliverable is, but what the client will say when the job
is done well.*
- A signed-off report? A passed inspection? An insurer satisfied? A claim
  dismissed? A plant back online?
- If you don't know this, you cannot scope the right deliverable.

### Q3 — What has already been tried or done?
- Prior inspections, assessments, repairs?
- Other firms engaged previously?
- What did they miss, or why was the client unsatisfied?
- Are there existing drawings, reports, or data available?

This prevents AES from re-doing work and charging for it, and may reveal
why the client is coming to AES specifically.

### Q4 — What is the actual constraint — time, access, or budget?
*Pick the binding one.*
- If time is the constraint: methodology must be fast; deliverable may be
  preliminary.
- If access is the constraint: methodology must fit the access window;
  mobilisation timing matters more than fee.
- If budget is the constraint: scope must be reduced to fit, or client must
  be educated on minimum viable scope for defensible output.

Do not guess. Ask directly if not already known.

### Q5 — Who else is quoting, and on what basis?
- Is this a competitive tender or a direct award?
- Are competitors quoting the same scope, or a different interpretation?
- Is there a BOQ / scope document, or is each firm defining its own scope?

This determines whether to price to win, price for margin, or decline.

### Q6 — What is the riskiest assumption in the current scope framing?
*The thing that — if wrong — would make the proposal embarrassing or
loss-making.*
- Assumed access that may not exist?
- Assumed data that the client may not have?
- Assumed structural condition that may require additional investigation?
- Assumed regulatory pathway that may not apply?

Name it explicitly before scoping.

---

## Phase 3 — Reframe and Alternatives

After the six questions, generate:

### 3.1 Reframed Problem Statement
One paragraph: what is AES actually being asked to solve, in engineering
terms, not in service-catalogue terms.

### 3.2 Three Scope Options

Present three interpretations of what AES could deliver:

| Option | Scope | Fee Signal | Risk |
|---|---|---|---|
| Narrow | Minimum defensible deliverable that answers the client's core question | Lowest | Scope creep risk if client expects more |
| Standard | Full scope as originally framed | Mid | Current baseline |
| Expanded | Broader scope that solves the underlying problem, not just the stated request | Higher | Client may not have budget; but this is the right answer |

Recommend one. Justify it in one sentence.

### 3.3 Scope Exclusions (Draft)
List 3–5 items that are explicitly out of scope under the recommended option.
These go into the proposal to prevent scope creep.

### 3.4 Key Assumption Register (Draft)
List 3–5 assumptions AES is relying on. Each becomes a caveat in the proposal.

---

## Phase 4 — Methodology Check

Once scope is agreed, challenge the methodology:

1. Is the proposed method the **most defensible** for the client's purpose
   (fiscal, regulatory, insurance, litigation)?
2. Is it the **most efficient** given the access and timeline constraints?
3. Is there a **better method** AES could offer that competitors may not
   (SHM, digital twin, integrated NDT + structural analysis)?
4. Does the method produce **output in the client's required format**
   (API standard, [National Regulator] format, operator template)?

Flag any mismatch between method and purpose before the proposal is drafted.

---

## Output — Scope Brief

At the end of this interrogation, produce a one-page scope brief:

```
PM SCOPE BRIEF
Ref: AES/SB/[YYYY]/[NNN]
Date: [date]
Client: [name]
Project: [working title]

REAL PROBLEM:
[one paragraph reframe]

RECOMMENDED SCOPE OPTION: [Narrow / Standard / Expanded]
RATIONALE: [one sentence]

KEY SCOPE EXCLUSIONS:
1.
2.
3.

KEY ASSUMPTIONS:
1.
2.
3.

RISKIEST ASSUMPTION: [from Q6]

BINDING CONSTRAINT: [time / access / budget]

RECOMMENDED NEXT STEP: [draft proposal / request more info / decline / site visit first]

Prepared by: [PM]
```

This brief feeds directly into the `pm-docx` skill for proposal drafting.
Do not begin the proposal until this brief is reviewed and confirmed.
