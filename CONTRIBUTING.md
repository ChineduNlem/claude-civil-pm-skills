# Contributing to civil-pm-skills

Thank you for contributing. This project is built by practising engineers for practising engineers. All contributions are welcome, especially those grounded in real project experience.

## What we need most

### High priority gaps
- **Contract administration** — FIDIC Red Book / Yellow Book clause navigation, NEC4 workflows, JCT workflows, claims quantification (EOT, loss and expense)
- **Offshore / marine overlay** — weather window scheduling, marine warranty surveyor coordination, DNV/ABS interface, vessel mobilisation
- **Procurement and tendering** — BOQ review, tender evaluation, contractor prequalification
- **Regional regulatory contexts** — UK CDM 2015, US OSHA 1926, Australian WHS, South African OHS Act

### Always welcome
- Bug fixes in existing skill logic
- Better routing rules in the orchestrator
- Additional project type templates (roads, bridges, water infrastructure, industrial)
- Improved Excel/Word output templates
- Translation of skills to other languages

---

## How to contribute

### 1. Fork and clone
```bash
git clone https://github.com/[your-fork]/civil-pm-skills.git
cd civil-pm-skills
```

### 2. Skill structure
Every skill follows this structure:
```
skills/
  skill-name/
    SKILL.md        ← required (uppercase)
    references/     ← optional: supporting documents loaded on demand
    examples/       ← optional: worked examples
```

### 3. SKILL.md format
```markdown
---
name: skill-name
description: >
  When to use this skill (be specific — this drives auto-triggering).
  Include: trigger phrases, contexts, what it does, when NOT to use it.
---

# Skill Name

Brief description.

## Phase 1 — ...
## Phase 2 — ...
## Output — ...
```

### 4. Principles for good skills

**Be prescriptive, not general.** "Check for scope drift" is useless. "Compare the scope of work as stated in the proposal against what was issued in the final report and flag any discrepancy as ADDITION, OMISSION, or SUBSTITUTION" is useful.

**Include the output format.** Every skill ends with a structured output block. Engineers need to send things to clients — the skill should produce something sendable.

**Name the standard.** If your skill refers to a method or criterion, name the standard and clause. "Check bearing capacity" is weak. "Calculate net allowable bearing pressure per BS 8004:2015 Table 1 and compare against net applied foundation pressure" is strong.

**One skill, one job.** Skills that try to do everything do nothing well. If you find yourself writing a skill that covers four different topics, split it.

### 5. Submitting

1. Create a branch: `git checkout -b skill/your-skill-name`
2. Add your skill in `skills/your-skill-name/SKILL.md`
3. Update the skill list in `README.md`
4. Open a pull request with a brief description of what the skill does and what real-world scenario it was built for

---

## Code of conduct

This is a professional engineering community. Contributions should be technically accurate. If you are not sure whether something is correct, say so — a skill that acknowledges its limitations is more useful than one that overstates its confidence.

Do not include client-specific or confidential project data in contributions. All examples should use generic or anonymised project details.

---

## Questions

Open an issue. Tag it `question` if you are unsure whether something belongs here, or `enhancement` if you have an idea for an improvement.
