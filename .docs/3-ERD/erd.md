# Family Rotating Savings Fund ERD (Entity Relationships Diagram)

Draft relational model for [Business Rules](../1-Business%20Analysis/business-rules.md) and [PRD](../2-PRD/prd.md). Each table has an ID unless a composite key is specified. Financial amounts are integer Toman. Dates are presented in Solar Hijri. Cycle periods store explicit start and end dates.

## Members, cycle, and installments

```mermaid
erDiagram
    MEMBER o|--o| USER_ACCOUNT : links
    FUND ||--o{ CYCLE : contains
    CYCLE ||--o{ CYCLE_PERIOD : defines
    CYCLE ||--o{ SHARE : contains
    SHARE ||--|{ SHARE_OWNERSHIP : records
    MEMBER ||--o{ SHARE_OWNERSHIP : holds
    SHARE ||--o{ INSTALLMENT : owes
    CYCLE_PERIOD ||--o{ INSTALLMENT : generates
    SHARE_OWNERSHIP ||--o{ INSTALLMENT : identifies_debtor
```

| Table | Main columns and rules |
| --- | --- |
| `member`, `user_account` | Member profile and login are separate. Account has optional unique `member_id` and role. A manager can also have a member profile. |
| `fund`, `cycle` | One fund. Cycle stores `fund_id`, dates, fixed prize amount and status. Activation checks prior-cycle settlement. |
| `cycle_period` | `cycle_id`, sequence, start, end, common installment amount. Unique sequence per cycle. Periods do not overlap. |
| `share` | `cycle_id`, name, status. Keeps its identity through transfers. |
| `share_ownership` | `share_id`, `member_id`, effective interval. Intervals for a share cannot overlap. |
| `installment` | `share_id`, `period_id`, `debtor_ownership_id`, amount due. Unique per share and period. Amounts are locked when the period begins. |

## Payments, credit, and ledger

```mermaid
erDiagram
    MEMBER ||--o{ PAYMENT : reports_or_owes
    SHARE ||--o{ PAYMENT : receives
    PAYMENT ||--o{ PAYMENT_ALLOCATION : funds
    INSTALLMENT ||--o{ PAYMENT_ALLOCATION : receives
    PAYMENT ||--o| MEMBER_CREDIT : creates
    MEMBER_CREDIT ||--o{ CREDIT_MOVEMENT : tracks
    INSTALLMENT o|--o{ CREDIT_MOVEMENT : receives
    CYCLE ||--o{ JOURNAL_ENTRY : records
    JOURNAL_ENTRY ||--|{ JOURNAL_LINE : contains
    LEDGER_ACCOUNT ||--o{ JOURNAL_LINE : classifies
```

- `payment` records member, target share, amount, bank date, method, reference, status and reviewer. The member on the record is the account to which the payment is attributed. Track who submitted it separately. Pending and rejected reports have no financial effect.
- `payment_allocation` links a confirmed payment to a due installment with an allocated amount. Both rows must refer to the same share. The review operation records allocations, excess credit and ledger entries atomically. Oldest-first allocation is proposed in the PRD.
- `member_credit` identifies the originating confirmed payment and credited member. `credit_movement` records application, refund, or reversal. An application links to a due installment. Never allocate the same money through both payment and credit movement.
- `journal_entry` links to its business event through a stable, unique posting reference and optionally to the entry it reverses. `journal_line` records the account, debit or credit, and relevant member or share. Entries balance and are append-only.
- Calculate debt by share from installments less net allocations, credit applications and settlement offsets. Aggregate by debtor for the member view. Treat any cached balance as derived.

## Draws, payouts, and settlement

```mermaid
erDiagram
    CYCLE ||--o{ DRAW : runs
    DRAW ||--|{ DRAW_REVISION : versions
    DRAW_REVISION ||--o{ DRAW_ENTRY : snapshots
    SHARE ||--o{ DRAW_ENTRY : appears
    DRAW_ENTRY ||--o| DRAW_RESULT : wins
    DRAW_RESULT ||--o| PRIZE_PAYMENT : receives
    CYCLE ||--o{ SETTLEMENT : records
    SHARE o|--o{ SETTLEMENT : concerns
    SETTLEMENT ||--|{ SETTLEMENT_ITEM : contains
    MEMBER ||--o{ SETTLEMENT_ITEM : concerns
    SETTLEMENT_ITEM ||--o{ SETTLEMENT_OFFSET : applies
    INSTALLMENT ||--o{ SETTLEMENT_OFFSET : offsets
```

| Table | Main columns and rules |
| --- | --- |
| `draw`, `draw_revision` | Cycle, active revision, draw mode and selection date. Each revision records actor, timestamp, reason for a change, and previous revision. |
| `draw_entry`, `draw_result` | Entry snapshots share eligibility and exclusion reason, unique by revision and share. An eligible entry can produce one result with scheduled date or period and prize amount. Prevent multiple effective wins for the same share in a cycle. |
| `prize_payment` | Result, actual recipient, actual bank date, amount, tracking number and journal entry. Payment stays linked to the paid result if the draw is revised. |
| `settlement`, `settlement_item` | Cycle, type (cycle close, withdrawal, transfer), optional subject share, manager approval, status, and item-level member, calculation inputs, gross amount, adjustments and payout. Transfer settlement links to the old and new ownership records or to the effective ownership change event. |
| `settlement_offset` | Links a settlement item to the installment reduced and records the amount applied. Keeps residual debt visible. |
| `audit_event` | Actor, time, action, affected record and change details. Used for approvals, exclusions, ownership changes and financial actions. |

## Constraints across the model

- Every period, share, installment, draw and settlement linked by an operation must belong to the same cycle. The share, ownership and installment links must agree.
- Snapshot eligibility and confirm winners atomically. Prize payment confirmation and ledger posting form one operation. Prevent duplicate confirmations with unique business-event references.
- Keep any installment schedule proposal outside financial records. Approval sets future period amounts. Generate installments only when due or when backfilling for a newly added share.
- Keep draw revisions, historical ownership and recorded financial events after a change. Apply accounting corrections through linked reversals or adjustments.

## Pending financial rules

| Decision | Model affected |
| --- | --- |
| Handle a revised result after payout and determine subsequent eligibility | Effective wins and any recovery or replacement obligation |
| Fund an advance draw and compute spendable cash | Prize reservation and release |
| Value and pay mid-cycle withdrawals, and allocate balances and prizes on transfer | Settlement items and effective ownership |
| Define distributable cash, rounding, credit handling, and whether residual debt blocks closure | Settlement posting and cycle activation |
