---
name: pm-cost
description: >
  Budget and cost management for large civil engineering projects. Triggers on
  any cost event: variation instruction, dayworks claim, price adjustment,
  invoice, cashflow update, or budget review. Also triggers when pm-orchestrator
  routes a COST-EVENT, or when aes-scope-check or pm-programme identifies a
  cost implication. Manages the contract sum, variation log, forecast final
  account, cashflow, and invoice register.
---

# PM Cost

Budget and cost control for civil engineering projects. Contract sum →
variation log → forecast final account → cashflow → invoice register.

---

## Cost Baseline

Establish at contract execution:

```
COST BASELINE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Original Contract Sum:        ₦/$ [amount]
Provisional Sums (if any):    ₦/$ [amount]
Contingency (if held by PM):  ₦/$ [amount]  ([N]%)
Total Approved Budget:         ₦/$ [amount]

Breakdown by WBS (if BOQ available):
  2.0 Civil/Structural:  ₦/$ [amount]  ([N]%)
  3.0 Architectural:     ₦/$ [amount]  ([N]%)
  4.0 MEP:               ₦/$ [amount]  ([N]%)
  1.0 PM / Prelims:      ₦/$ [amount]  ([N]%)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Variation Log

Every scope change, instruction, or claim is logged before pricing:

```
VARIATION RECORD
  ID:             VAR-[NNN]
  Date raised:    [date]
  Raised by:      [client / AES / contractor / site condition]
  Description:    [what changed]
  Type:           [ADDITION / OMISSION / SUBSTITUTION / ACCELERATION]
  Entitlement:    [AGREED / DISPUTED / UNDER REVIEW]
  Pricing basis:  [BOQ rates / dayworks / lump sum agreement / TBD]
  Estimated value: ₦/$ [amount]
  Agreed value:    ₦/$ [amount or TBD]
  Variation order ref: [VO-NNN or VERBAL — pending VO]
  Status:         [OPEN / PRICED / AGREED / INCORPORATED / DISPUTED]
```

**Alert:** Any variation performed without a signed variation order is a
commercial risk. Flag immediately and pursue written confirmation.
Route to `aes-careful` if [PM] sign-off required.

---

## Forecast Final Account

Update at each reporting period:

```
FORECAST FINAL ACCOUNT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Original Contract Sum:              ₦/$ [amount]
Agreed Variations to date:    +/−  ₦/$ [amount]
Pending Variations (estimated):    ₦/$ [amount]
Provisional Sums instructed:       ₦/$ [amount]
FORECAST FINAL ACCOUNT:             ₦/$ [amount]

Variance from original:        +/− ₦/$ [amount]  ([N]%)
Contingency remaining:              ₦/$ [amount]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Escalation threshold:** If forecast final account exceeds original
contract sum by >10% → notify client, route to `pm-report`.

---

## Invoice Register

Track all invoices:

| Inv No | Ref | Date Issued | Amount | Payment Terms | Due Date | Date Paid | Outstanding | Status |
|---|---|---|---|---|---|---|---|---|
| INV-001 | AES/INV/YYYY/001 | | ₦/$ | 30 days | | | | PAID/OUTSTANDING/OVERDUE |

**Payment monitoring:**
- 7 days before due: reminder
- On due date unpaid: flag in orchestrator proactive alerts
- 14 days overdue: escalate to [PM] — formal demand
- 30 days overdue: route to [PM] — consider suspension of services per contract

---

## Cashflow Forecast

Monthly cashflow projection:

```
CASHFLOW FORECAST
Month | Planned Expenditure | Planned Invoice | Forecast Receipt
[month] | ₦/$ | ₦/$ | ₦/$
```

Flag any month where receipts are projected to fall below expenditure —
cashflow risk to AES operations.

---

## Cost Report Summary (for pm-report)

```
COST SUMMARY FOR REPORT:
  Original contract sum:      ₦/$ [amount]
  Approved variations:        ₦/$ [amount]
  Forecast final account:     ₦/$ [amount]
  Variance:                   [+N% / −N%]
  Contingency consumed:       [N]%
  Invoiced to date:           ₦/$ [amount]  ([N]% of forecast)
  Collected to date:          ₦/$ [amount]
  Outstanding invoices:       ₦/$ [amount]
  Top cost risk this period:  [VAR-ID or risk description]
```
