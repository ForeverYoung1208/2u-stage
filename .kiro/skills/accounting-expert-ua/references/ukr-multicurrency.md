# Multi-currency accounting in Ukraine (PSBO 8 / PSBO 21 — essentials)

Verified: buhgalter911.com consultation (PSBO 21 rules), Instruction 291 codes.

## 1. Currencies

- **Functional currency** — the currency in which the entity's operations mainly occur and in
  which it measures its financial results. For most UA entities: **UAH**.
- **Reporting currency** — the currency of the financial statements: **UAH** for UA entities.
- A UA entity with significant foreign operations may choose a foreign functional currency,
  but then reporting must still be in UAH.

## 2. Initial recognition (the "recognition rate")

- Every FX transaction is **initially re-measured at the exchange rate on the date of the
  transaction** into the functional currency, and booked in the *functional currency*
  (amount in base currency).
- Foreign-currency **balances** (302 cash F/C, 312 bank F/C) are kept separately in their own
  currency and additionally valued in the functional currency.
- Rate used: the rate published by the **National Bank of Ukraine (NBU)** for that date.
  For **receiving** F/C the purchase rate (курс НБУ) applies; for **paying out** F/C the
  selling rate (курс продажу НБУ) — in practice the NBU official rate of the transaction date.
- 2U Task 02 already models exactly this: each document line carries `rate`, and the base-currency
  amount is computed on posting (`amount × rate`).

## 3. Revaluation and курсові різниці (exchange differences)

- **Monetary items** (PSBO 21): fixed-amount receivables/payables, cash, bank accounts —
  re-measured at the NBU rate:
  - **on the date of the transaction** (intra-period), and
  - **on each balance-sheet date** (period close).
- The method (within the transaction sum vs the whole account balance) is fixed by the
  **accounting policy**.
- **Recognition:**
  - Positive (gain) difference → **Кт 714** «Дохід від операційної курсової різниці»
  - Negative (loss) difference → **Дт 945** «Втрати від операційної курсової різниці»
- **Non-operational FX differences** (changes in the value of equity-denominated and
  non-monetary items, e.g. capital, reserves) accumulate in equity:
  - **Кт 423** «Накопичені курсові різниці» (non-operational FX differences, equity account).
- FX differences have **no separate tax-accounting corrections** — booked per accounting rules
  (they flow into financial result through 791/792 at period close).

## 4. Typical проводки (FX operations)

| Operation | Дт | Кт |
|---|---|---|
| Buy F/C in cash (at selling rate) | 302 (F/C cash, at transaction rate) | 301 (UAH cash) |
| Sell F/C from cash (at buying rate) | 301 | 302 |
| Deposit F/C to bank | 312 | 302 |
| Transfer F/C between own accounts | 312 | 312 |
| FX gain (intra-period, monetary items) | 302/312/36… (revaluation Δ) | 714 |
| FX loss (intra-period, monetary items) | 945 | 302/312/36… (revaluation Δ) |
| Accumulated non-operational FX difference | 423 (debit for loss) / 423 (credit for gain) | — |

Notes:
- Accounts 714 and 945 are P&L accounts (closed to 791/792 at period end, per
  `ukr-typical-operations.md` §2.2).
- 423 is an **equity** account — it does not flow through the P&L; it is part of the 42
  "Додатковий капітал" class.
- In 2U POC: FX rate is per-line user data (Task 02). Revaluation entries are *not* automatic
  in the POC; if added later they become just more journal entries following the pattern above.

## 5. Mapping to 2U Task 02

| Task 02 element | Official mechanism |
|---|---|
| `journal_entry_line.currency` = UAH/USD + `rate` | recognition at transaction-date NBU rate (PSBO 8) |
| base-currency amount computed on posting | re-measurement into functional currency |
| 2-digit chart only has 51 (cash) and 57 (bank) | full plan: 301/302 (cash UAH/F/C), 311/312 (bank UAH/F/C) |
| register balance per account, per currency | the "own currency balance" kept separately |
| (later) FX gain/loss lines | 714 / 945 entries |
| (later) capital FX difference | 423 equity entry |
