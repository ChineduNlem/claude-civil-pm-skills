---
name: pm-output
description: >
  Output integration layer for the AES PM skill suite. Connects PM workflow
  skills to actual file deliverables — Word documents via aes-docx and Excel
  workbooks via the xlsx skill. Triggers whenever a PM skill has produced
  structured content that needs to become a sendable file: progress reports,
  risk registers, NCR logs, RFI registers, cost trackers, ITPs, meeting
  minutes, or any other PM deliverable. Also triggers on phrases like "make
  this a document", "export to Excel", "generate the report file", "produce
  the register", "I need to send this to the client", or "create the
  spreadsheet". Without this skill, PM outputs are text in the chat. With
  it, they are files the client can receive.
---

# PM Output

Output integration layer for the AES PM skill suite. Routes structured
PM content to the correct file format and produces sendable deliverables.

**Reads before writing:**
- For Word documents: read `/mnt/skills/user/aes-docx/SKILL.md`
- For Excel workbooks: read `/mnt/skills/public/xlsx/SKILL.md`
Always read the relevant skill before generating any file.

---

## Output Routing Table

Every PM deliverable maps to a format and a template:

| Source skill | Deliverable | Format | Template type |
|---|---|---|---|
| pm-report | Monthly Progress Report | aes-docx | Report |
| pm-report | Weekly Progress Report | aes-docx | Report |
| pm-report | Meeting Minutes | aes-docx | Letter/Minutes |
| pm-report | Formal Correspondence | aes-docx | Letter |
| pm-risk | Risk Register | xlsx | Multi-sheet register |
| pm-quality | ITP | xlsx | Multi-sheet register |
| pm-quality | NCR Register | xlsx | Multi-sheet register |
| pm-rfi | RFI Register | xlsx | Multi-sheet register |
| pm-rfi | Drawing Register | xlsx | Simple register |
| pm-cost | Cost Tracker / Forecast Final Account | xlsx | Financial model |
| pm-cost | Variation Register | xlsx | Simple register |
| pm-programme | Programme (Gantt) | xlsx | Gantt template |
| pm-hse | HSE Incident Register | xlsx | Simple register |
| pm-hse | MSRA Register | xlsx | Simple register |
| aes-investigate | Investigation Note | aes-docx | Report |
| aes-careful | Sign-off Record | aes-docx | Letter |

---

## WORD DOCUMENT OUTPUTS (via aes-docx)

### Monthly / Weekly Progress Report

Reference number format: `AES/RPT/YYYY/NNN`

Structure (populate from pm-report output):
```
Cover page:
  Project name, client, report number, period, date, AES branding

Section 1: Executive Summary
  Project status (GREEN/AMBER/RED), key achievement, key issue, outlook

Section 2: Progress This Period
  Activities completed, percentage complete table by WBS section

Section 3: Programme Status
  Milestone table (baseline vs forecast vs actual)
  Critical path narrative
  Forecast completion date

Section 4: Cost Status
  Contract sum, variations to date, forecast final account
  Invoice summary

Section 5: Risk Summary
  Top 3 risks table (ID, description, score, mitigation)

Section 6: Quality
  Hold points, open NCRs summary

Section 7: HSE
  Incident summary, LTI status, toolbox talks

Section 8: Issues and Decisions Required
  Numbered list — each with deadline

Section 9: Programme for Next Period
  Planned activities table

Attachments list
```

AES document conventions to apply:
- Reference number in header
- Revision history table on page 2
- "Prepared by: [Engineer Name], [Registration No], Principal Engineer"
- AES branding: navy header, sky blue footer, red square accent
- RC: 1793435

---

### Meeting Minutes

Reference number format: `AES/MOM/YYYY/NNN`

Structure:
```
Header: project, meeting type, date, location, ref
Attendees table: name, organisation, role
Agenda items: numbered, with decision noted for each
Actions arising: ACT-ID, description, owner, due date
Next meeting: date
Distribution: list
Footer: "Prepared by [PM] — circulate within 24 hours for comment"
```

---

### Investigation Note / Technical Letter

Reference number format: `AES/INV/YYYY/NNN` or `AES/LTR/YYYY/NNN`

Single-document format. Pull from aes-investigate output.
Apply aes-careful pre-issue checklist before finalising.

---

## EXCEL OUTPUTS (via xlsx skill)

Read `/mnt/skills/public/xlsx/SKILL.md` before generating any xlsx file.
Apply AES colour scheme where possible:
- Header rows: Navy `#1B2A4A` fill, white text, bold
- Alternating rows: light grey `#F2F2F2` and white
- Status cells: green `#00B050` / amber `#FFC000` / red `#FF0000`
- Totals rows: sky blue `#4A90D9` fill, white text

---

### Risk Register Workbook

Sheets:
1. **SUMMARY** — Dashboard: total risks by rating, top 5 risks table,
   risk heat map (5×5 matrix coloured by score)
2. **REGISTER** — Full register with all fields from pm-risk records
3. **CLOSED** — Archived closed risks (reference only)

Key columns on REGISTER sheet:
`ID | Category | Description | Probability | Impact | Score | Rating |
 Owner | Status | Mitigation | Residual Score | Last Reviewed`

Formulas:
- Score = `=D{row}*E{row}` (P × I)
- Rating = `=IF(F{row}>=20,"CRITICAL",IF(F{row}>=13,"HIGH",IF(F{row}>=7,"MEDIUM","LOW")))`
- Conditional formatting on Rating column: CRITICAL=red, HIGH=orange,
  MEDIUM=yellow, LOW=green

---

### NCR Register Workbook

Sheets:
1. **DASHBOARD** — Open NCRs by severity, average days open, trend chart
2. **REGISTER** — Full NCR lifecycle register
3. **CLOSED** — Closed NCRs for reference

Key columns on REGISTER sheet:
`ID | Date Raised | Location | Severity | Description | ITP Ref |
 Disposition | Root Cause | Corrective Action | Owner | Due Date |
 Verification | Status | Close Date | Days Open`

Formula: Days Open = `=IF(M{row}="CLOSED",N{row}-B{row},TODAY()-B{row})`
Conditional formatting on Days Open: >30 days = red, 15–30 = amber, <15 = green

---

### RFI Register Workbook

Sheets:
1. **REGISTER** — Full RFI log
2. **DRAWING REGISTER** — Current drawing revisions

Key columns on REGISTER sheet:
`ID | Date Raised | Priority | Description | Drawing Ref |
 Routed To | Date Routed | Response Due | Date Received |
 Response Summary | EOT Implication | Cost Implication |
 Status | Days Outstanding`

Formula: Days Outstanding = `=IF(N{row}<>"",N{row}-G{row},TODAY()-G{row})`
Conditional formatting: Overdue URGENT = red, Overdue NORMAL = amber

---

### Cost Tracker Workbook

Sheets:
1. **SUMMARY** — Dashboard: contract sum, variations, forecast, invoiced,
   collected, variance gauge
2. **VARIATION LOG** — Full variation register
3. **INVOICE REGISTER** — All invoices with payment status
4. **CASHFLOW** — Monthly cashflow forecast vs actual

Key formulas on SUMMARY sheet:
- Forecast Final Account = `=B3+B4+B5` (contract + agreed vars + pending vars)
- Variance % = `=(B6-B3)/B3`
- Contingency remaining = `=B8-B9`

Colour-code status cells:
- Budget variance within 5% = green
- 5–10% = amber
- >10% = red

---

### ITP Workbook

Sheets:
1. **ITP** — Full inspection and test plan
2. **HOLD POINT LOG** — Record of all hold points (reached, signed off, pending)

Key columns on ITP sheet:
`Activity | WBS Ref | Inspection Type | H/W/R | Standard |
 Acceptance Criterion | Inspector | Date Scheduled | Date Inspected |
 Result | Sign-off | Comments`

H/W/R key: H = Hold point, W = Witness, R = Review only
Colour-code H/W/R column: H = red, W = amber, R = blue

---

### Programme / Gantt Workbook

Gantt chart approach in Excel (no external tools needed):

Sheets:
1. **GANTT** — Bar chart Gantt using conditional formatting
2. **MILESTONES** — Milestone register with baseline/forecast/actual

Gantt construction:
- Column A: WBS ID
- Column B: Activity name
- Column C: Duration (days)
- Column D: Start (baseline)
- Column E: Finish (baseline)
- Column F: Start (forecast)
- Column G: Finish (forecast)
- Column H: % Complete
- Columns I onward: Date columns (one column per week)

Gantt bar formula (in date columns):
`=IF(AND(I$1>=$F{row},I$1<=$G{row}),1,"")`
Apply conditional formatting: if cell = 1, fill navy for baseline,
sky blue for forecast, green for complete.

---

## Output Checklist (run before every file)

Before generating any PM output file:

- [ ] Reference number confirmed (AES/[TYPE]/YYYY/NNN)
- [ ] Date correct
- [ ] Client and project name confirmed
- [ ] Content pulled from the relevant PM skill output (not invented)
- [ ] For Word: aes-docx SKILL.md read
- [ ] For Excel: xlsx SKILL.md read
- [ ] AES branding applied
- [ ] Revision history table present (Word) or version cell present (Excel)
- [ ] Route to `aes-careful` if this document requires [PM] professional sign-off

---

## File Naming Convention

All PM output files follow this naming pattern:

```
AES_[TYPE]_[CLIENT-SHORT]_[PROJECT-SHORT]_[REF]_Rev[N]_[YYYYMMDD].[ext]

Examples:
AES_RPT_Anwukah_TransEgbu_AES-RPT-2026-004_Rev1_20260513.docx
AES_RISK_Blueveld_QITJetty_AES-RISK-2026-001_Rev2_20260513.xlsx
AES_MOM_Iwuagwu_Duplex_AES-MOM-2026-007_Rev0_20260513.docx
```

Save all outputs to `/mnt/user-data/outputs/` and present via `present_files`.
