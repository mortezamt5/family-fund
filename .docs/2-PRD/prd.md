# Family Rotating Savings Fund PRD(Product Requirements Document)

**Status:** Version 0.1 draft  
**Date:** 2026-12-06  
**Reference:** [Business Rules](../1-Business%20Analysis/business-rules.md)

## Goal and scope

The manager dashboard and member portal use Persian (Farsi) with a right-to-left layout. Navigation, forms, validation messages, and status text are in Persian.

Replace manual tracking for one family fund with a lightweight application. The manager runs one cycle at a time and can trace each balance to its source. Members can check what they owe, report bank transfers, and see the status of their own prizes. The first release covers cycle setup, members and shares, installments, payment review, draws, prize payments, and settlement. Online payment and remote draws are future scope.

## Manager and member workflows

| Workflow | Manager | Member |
| --- | --- | --- |
| Cycle setup | Set Solar Hijri dates, monthly boundaries, fixed prize, and installment schedule | View the schedule for their cycle |
| Shares | Add members and shares, approve exceptions and transfers, and record settlement | View their own shares |
| Installments and payments | Review balances, approve or reject reports, and record confirmed payments directly | View total and per-share debt, report a transfer for a selected share, and see review status |
| Draws and prizes | Set eligibility, record in-person results or run a system draw, schedule prizes, revise results, and confirm payment | See their own results, scheduled payment date or month, and actual payment status |
| Settlement | Review liabilities, apply debt offsets, decide credit handling, and record payouts and shortage contributions | View their own settlement and any remaining balance |

## Functional requirements and acceptance criteria

### Cycle and installments

- The manager can set up one fund with successive cycles. The system prevents activation of a new cycle before full settlement of the prior cycle.
- The manager sets a common installment per month for every share. A new monthly period creates the obligations and locks the amount. Changing a future month leaves existing obligations intact.
- Adding a share during a cycle creates the current and prior monthly installment obligations for that share. The debt view reconciles with the outstanding balance of those obligations and subsequent payment allocations.

### Suggested installment schedule

- The planner takes share count, fixed prize per share, cycle length, first month's installment per share, and the total collection target. It proposes monthly amounts and shows which months increase and by how much. The manager can edit each future month's common amount and approve the schedule.
- As a proposed calculation baseline, multiply the share count by the sum of monthly per-share installments to estimate gross collections. Show any difference from the target and a separate prize funding estimate. Use integer Toman and disclose the assumption of full, timely collection when presenting projections.
- Show projected monthly collections and potential prize coverage so the manager can assess timing. A proposal leaves obligations unchanged until the manager approves it. The ranking of feasible schedules and payout assumptions remain open.

### Payments and balances

- An unconfirmed transfer report leaves cash and debt balances unchanged. On confirmation, apply the payment to due installments of the selected share and record any excess as member credit. Apply credit only to due installments or refund it. Oldest-first allocation is the proposed default.
- For a share with 2,000,000 Toman due, confirmation of a 1,500,000 Toman payment leaves 500,000 Toman due. The manager can trace the difference to the payment and its installment allocations. The member sees their updated debt total and per-share breakdown.

### Draws and prizes

- Both draw modes retain a snapshot of eligible and excluded shares. Each eligible share has one chance. A recorded win excludes the share from later draws while installment obligations continue.
- Store selection date, scheduled prize month or date, and actual payment date separately. Revising a result retains the earlier result, new result, reason, actor, and timestamp.
- A scheduled unpaid prize appears as an obligation. Confirming actual payment records the bank tracking number and financial transaction and reduces cash once. A draw relying on current funds waits if spendable cash cannot cover a full prize. Advance funding rules remain open.

### Exit, transfer, and final settlement

- Excluding a share from a draw leaves its installments due. A withdrawal or transfer requires manager approval and a recorded settlement. Withdrawn shares and previous owners remain visible in history.
- At cycle end, allocate the distributable balance by share count under the business rules. Apply each member's outstanding debt to their settlement. For a 500,000 Toman settlement and a 700,000 Toman debt, the cash payout is zero and 200,000 Toman remains due.
- Record the manager's decision on unused credit and any shortage contribution. The cycle cannot close with a negative balance.

## Access and financial controls

- Members access their own share and financial information. The manager can review all fund activity. A manager may also hold shares as a member.
- Track actual cash, receivables, credits, prize commitments and payments, and manager contributions separately. Financial transactions and allocations are traceable. Corrections use auditable adjustments or reversals. Repeating a confirmation cannot record a duplicate transaction.

## Decisions required before final acceptance

- Agree on how to reconcile changes to a result after actual prize payment and how to reserve funding for advance draws.
- Define mid-cycle exit valuation, payment timing, and inclusion in the final share count. Define transfer settlement and which owner receives each balance or prize.
- Confirm the final distribution formula and rounding, and whether residual debt blocks formal cycle closure and the next cycle.
- Confirm how the planner selects an increase pattern when multiple schedules achieve the target.
