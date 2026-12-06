# Family Rotating Savings Fund

## Business Rules Baseline

**Document status:** Business Analysis baseline for the draft PRD  
**Last updated:** 2026-12-06  
**Scope:** Confirmed rules captured from the project brief. Unresolved decisions remain in the open-questions section.

## 1. Members and shares

- A member may own one or more shares.
- A share is an independent business entity with its own identity and participates independently in installments and draws.
- Each eligible share has one chance in each draw.
- A share may win only once during a fund cycle. After winning, it is excluded from later draws.
- Winning does not stop installment obligations. A winning share continues paying until the cycle ends.
- New members and shares may be added during an active cycle.
- When a share is added during an active cycle, installment obligations for all prior cycle months are created as outstanding debt.
- A share normally remains active until cycle completion. Exceptional withdrawal requires manager approval and historical records are retained.
- A manager may exclude a share from a draw while its installments continue. Approved withdrawal requires settlement and stops future installment obligations.
- Share transfer requires manager approval and a recorded settlement. Preserve the share identity and ownership history.

## 2. Fund cycles and installments

- Cycle duration is configurable and may be 12, 13, 14, or another number of months.
- Version one manages one fund. A new cycle may start only after the previous cycle is fully settled.
- Dates follow the Solar Hijri calendar. The manager sets the cycle start and end and chooses calendar months or custom monthly boundaries.
- The prize amount per share is set at cycle start and remains fixed for that cycle.
- The manager defines the installment schedule before the cycle starts or at the beginning of the cycle.
- The system may propose an installment schedule using the share count, fixed prize amount, cycle duration, first month's installment per share, and total collection target. The manager supplies no fixed increase rate or step, minimum, or maximum installment.
- A system proposal is advisory. The manager reviews and approves the final amount for each month.
- The manager may change the common amount for any future month. Once the month begins, its amount is locked. Preserve generated obligations and their audit history.
- All shares use the same installment amount for a given month.
- An installment becomes due when its cycle month begins.
- Unpaid installments remain outstanding and carry forward.
- Members may pay multiple old installments together. Future installments cannot be paid before they become due.
- Partial payments are allowed. Any unpaid remainder remains debt.
- Each generated installment keeps the amount due at creation time. Later rule changes must not rewrite historical obligations.

## 3. Payments, allocation, and credits

- Supported payment methods are card-to-card transfer and bank transfer via IBAN/Sheba. Cash is not currently supported. An online gateway may be added later.
- A member-reported payment remains unconfirmed until manager verification.
- A manager may record and confirm a payment directly.
- A payment records the member, target share, amount, payment date, method, reference when available, and notes.
- For members with multiple shares, the target share is selected explicitly.
- The recommended allocation order is oldest outstanding installments first.
- A payment may settle multiple installments, and an installment may be settled by multiple payments.
- An amount above the share's outstanding debt becomes member credit. Credit is distinct from advance payment of future installments.
- The manager may later apply credit when an installment becomes due or refund it.
- Payment records and allocations are auditable. Financial corrections use reversal or adjustment entries instead of deleting history.
- The manager can view each member's total debt and its breakdown by share. Members can see the same breakdown for their own accounts.

## 4. Draws and prizes

- At least one draw is normally expected each month.
- Draws may be recorded as Manual Draws after an in-person event or run as System Draws using random selection.
- A share that has won is ineligible for later draws.
- Debt does not automatically disqualify a share. The manager decides whether an indebted share is eligible.
- The manager may exclude individual shares from a draw.
- Every draw preserves a snapshot of participating and excluded shares.
- Multiple shares may win in one month. The number of winners depends on available fund balance.
- If available balance cannot cover at least one full prize, the draw waits for sufficient funds.
- Draw date, scheduled prize month/date, and actual prize payment date are separate facts.
- Future months may be drawn in advance. A future draw result may be changed at any time, including after its scheduled month, provided the manager records a reason, preserves the previous result, and the full change is retained in Audit History.
- A selected prize is an outstanding obligation until the manager confirms payment. Cash balance is reduced only after payment confirmation.
- Confirmed prize payments record a financial transaction and bank tracking number.
- Prize amount is fixed for the cycle.

## 5. End-of-cycle settlement

- At cycle end, the remaining distributable balance is allocated proportionally to the number of shares registered during the cycle.
- Shares that previously won remain included in the share count.
- Outstanding member debts are deducted from settlement amounts.
- If debt exceeds the settlement amount, apply the entire amount to debt and retain the unpaid remainder against the originating cycle. The manager decides how to handle any remaining member credit at settlement.
- The cycle cannot close with a negative balance. Any shortage is covered by the manager and recorded as an independent auditable transaction.
- The distributable-balance formula must account for cash, receivables, credits, liabilities, scheduled or confirmed unpaid prizes, and other obligations. It must not be reduced to collections minus prizes alone.

## 6. Exceptional share withdrawal

- A share may be withdrawn during the cycle only through manager approval.
- The refund basis is the amount remaining for distribution per share at the final month of the cycle, subject to the withdrawal calculation defined by the fund.
- Previously received prizes do not affect the withdrawal refund calculation.
- Outstanding debts are deducted from the calculated refund.
- Manager approval is mandatory for every withdrawal.
- No automatic adjustment is required. The manager may make a manual adjustment when necessary, and the adjustment, reason, and approver must be auditable.
- Withdrawn shares are never deleted from history.

## 7. Financial integrity requirements

- The system distinguishes actual cash/bank balance, installment receivables, member credits, liabilities, reserved or scheduled prize obligations, confirmed unpaid prizes, and manager shortage contributions.
- Monetary values are recorded as integer Toman amounts.
- Financial history is immutable and traceable.
- The implementation should use double-entry accounting or an auditable ledger with journal entries and journal lines.
- Financial operations and draw processing use database transactions and idempotency controls to prevent duplicate payments, winners, or spending of the same funds.

## 8. Roles and capabilities

The manager can configure cycles, members, shares, installment rules, payments, payment verification, draw eligibility, manual and system draws, future schedules, result changes, prize payment confirmation, credits and refunds, withdrawals, settlement, reports, and audit history. A manager may also be a member.

## 9. Open business decisions

1. Define how a changed result affects a prize already paid and any later draw eligibility. Preserve the previous and new results, reason, actor, timestamp, and actual payment.
2. Define when and how to value and pay a mid-cycle withdrawal based on a final-month balance, including its treatment in final distribution.
3. Define transfer settlement, including debt, credits, scheduled prizes, the effective ownership date, and final settlement entitlement.
4. Define the distributable-balance formula, integer rounding, and whether a recorded residual debt must be collected before the previous cycle counts as fully settled.
5. Define how advance draws use projected collections and how prize obligations affect spendable cash.
6. Confirm proposal ranking and payout-timing assumptions when several installment schedules meet the same target.

## 10. Current phase decision

The confirmed rules provide the baseline for the version-one PRD. The open decisions above affect acceptance of the corresponding workflows.
