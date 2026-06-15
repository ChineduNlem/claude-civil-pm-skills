---
name: pm-careful
description: >
  Use this skill whenever Chinedu is about to take a consequential,
  hard-to-reverse professional action at AES. Triggers on any of these
  actions or intent signals: issuing a final report, signing off a structural
  adequacy letter, certifying a tank calibration, approving a weld or NDT
  inspection, recommending demolition or structural intervention, issuing a
  fitness-for-service determination, approving a load test result, submitting
  a regulatory filing, issuing a compliance certificate, or sending any
  document that carries Chinedu's professional seal or signature. Also
  triggers on phrases like "issue this", "finalise and send", "sign off",
  "certify", "approve", "confirm adequacy", "ready to issue", or "this is
  final". This is the professional equivalent of a safety-critical hold point.
  AES-careful stops before consequential acts, presents what is being signed,
  and requires explicit confirmation before proceeding.
---

# AES Careful

Professional sign-off confirmation gate for [Your Organisation].
A mandatory hold point before any action that carries Chinedu's professional
judgment, COREN registration, or AES liability.

Adapted from the gstack `/careful` methodology for professional engineering
practice. In software, this guards against `rm -rf`. In engineering practice,
it guards against issuing a certification that is premature, incomplete, or
professionally exposed.

---

## When This Triggers

Activate on any of these consequential acts:

| Act | Why It Matters |
|---|---|
| Issue final inspection report | Carries professional liability; findings may be used in insurance or litigation |
| Sign structural adequacy letter | Direct professional liability; may authorise continued use of a structure |
| Certify tank calibration tables | Fiscal custody transfer — errors carry commercial and legal consequences |
| Approve weld or NDT inspection | Sign-off on a safety-critical process |
| Recommend structural intervention (underpin, demolish, repair) | Client acts on this; wrong recommendation = harm and liability |
| Issue fitness-for-service determination | May allow continued operation of an unsafe structure or vessel |
| Submit [National Regulator] or regulatory filing | Regulatory consequence; cannot be recalled without formal process |
| Issue compliance certificate | Third-party reliance; creates professional record |
| Approve a shop drawing or fabrication | Errors may be built in permanently |

---

## Phase 1 — Identify What Is Being Signed

Before confirming any of the above, state clearly:

```
PM CAREFUL — HOLD POINT

DOCUMENT / ACTION:     [exact title and reference number]
DOCUMENT TYPE:         [report / letter / certificate / recommendation / filing]
CLIENT:                [name]
PROJECT:               [name]
REVERSIBILITY:         [REVERSIBLE / DIFFICULT TO REVERSE / IRREVERSIBLE]
```

**Reversibility classifications:**
- **REVERSIBLE** — Draft can be recalled, client has not acted on it yet
- **DIFFICULT TO REVERSE** — Issued but not yet acted on; correction possible
  with formal revision
- **IRREVERSIBLE** — Client has acted, regulator has received, structure has
  been modified, fiscal transaction has occurred

If the action is IRREVERSIBLE, display this warning before proceeding:

> ⚠️ **IRREVERSIBLE ACTION** — Once issued, this cannot be recalled without
> formal retraction. A professional retraction on a COREN-registered document
> is a regulatory and reputational event. Confirm only if all checks below
> pass.

---

## Phase 2 — Pre-Issue Checklist

Run through the applicable checklist. Check each item against what has
actually been done — not what was planned.

### For All Documents

- [ ] Document reference number assigned (AES/[TYPE]/YYYY/NNN format)
- [ ] Date is correct
- [ ] Client name and project name are correct
- [ ] Revision history table is complete
- [ ] "Prepared by: [PM]" and qualifications block included
- [ ] AES branding applied (navy / sky blue / red, )
- [ ] Scope of work section accurately reflects what was actually done
  (not what was proposed)
- [ ] All findings, measurements, or results cited are from AES records —
  not estimated or recalled from memory
- [ ] Limitations and exclusions section present

### For Inspection / NDT Reports

- [ ] Equipment calibration certificates current at time of inspection
- [ ] All NDT operator qualifications confirmed (ASNT level, PCN, etc.)
- [ ] All access locations inspected; any inaccessible areas explicitly noted
- [ ] Acceptance criteria standard cited (which edition, which clause)
- [ ] Findings table complete — no blank cells, no TBC items
- [ ] Photos referenced and attached / accessible
- [ ] If defects found: classification, urgency, and recommended action stated

### For Structural Adequacy / Fitness-for-Service Letters

- [ ] Design standard cited and edition confirmed
- [ ] Loading basis stated (design loads vs. actual / proposed loads)
- [ ] Material properties verified — assumed or tested?
- [ ] Analysis method stated (hand calc / FE / simplified)
- [ ] Safety factor or utilisation ratio explicitly stated
- [ ] Any assumptions that are unconservative are disclosed
- [ ] Conditions of adequacy stated (e.g. "adequate for stated loads only;
  any increase in loading requires re-assessment")

### For Tank Calibration Certificates

- [ ] Tank identity (tag, diameter, shell courses) confirmed against physical
- [ ] Measurement method and instrument cited
- [ ] Calibration table spot-checked (at least 3 levels verified manually)
- [ ] Uncertainty budget within API MPMS 2.2A limits (<0.05% target)
- [ ] Dead volume and tilt correction applied (if applicable)
- [ ] Client custody transfer format confirmed

### For Regulatory Filings ([National Regulator], DPR, etc.)

- [ ] Correct form / portal / format for the regulatory body confirmed
- [ ] Filing deadline not exceeded
- [ ] All mandatory attachments included
- [ ] Submission method confirmed with client

---

## Phase 3 — Confirmation Gate

After completing the checklist, present:

```
CHECKLIST RESULT:
  Items checked:    [N] of [total]
  Items failed:     [list any that did not pass]
  Items skipped:    [list any not applicable, with reason]

RECOMMENDATION:
  [PROCEED TO ISSUE / HOLD — items require resolution / ESCALATE]
```

If any item failed:
- List the specific failure
- State what must be resolved before issue
- Do not proceed until failures are cleared

**The gate rule:** AES-careful does not recommend PROCEED if any checklist
item has failed. The only override is an explicit decision by Chinedu with
a documented reason:

```
OVERRIDE LOG:
  Item bypassed: [checklist item]
  Reason: [explicit justification]
  Decision by: [PM]
  Date: [date]
```

The override log is appended to the document's internal revision history.

---

## Phase 4 — Issue Confirmation

Once the gate passes (or override is logged), present the final confirmation
prompt:

```
═══════════════════════════════════════════════════════════
PM CAREFUL — FINAL CONFIRMATION

You are about to issue:
  [document title and reference]

To: [client name]
Re: [project name]
Reversibility: [REVERSIBLE / DIFFICULT TO REVERSE / IRREVERSIBLE]

All checklist items: [PASSED / OVERRIDDEN with log]

Type CONFIRM to proceed, or HOLD to stop.
═══════════════════════════════════════════════════════════
```

Wait for explicit confirmation ("CONFIRM", "yes", "proceed", "issue it")
before taking any further action. "Looks good" or "fine" is not sufficient
for IRREVERSIBLE actions — ask again.

---

## Scope Exclusions

AES-careful does NOT gate:
- Internal working documents, drafts, and calculations under review
- Preliminary/indicative outputs clearly marked as not for issue
- Verbal advice in client meetings (though these should be followed up in writing)
- Normal correspondence and emails not carrying professional certification

If unsure whether a document triggers this skill, apply it. The cost of
an unnecessary pause is seconds. The cost of a missed hold point can be
years.
