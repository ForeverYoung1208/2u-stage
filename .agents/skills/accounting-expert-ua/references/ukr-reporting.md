# Financial reporting in Ukraine (for 2U)

Sources: Law 996-XIV, Instruction 291/P(С)БО 10, buhoblik.org.ua (forms 1-м, 1-мс).

## 1. Who reports

All entities keeping accounting per Law 996-XIV prepare financial statements:
- **Large entities** — full set, quarterly (big enterprises: quarterly).
- **Other entities** — full set, annually.
- **Small enterprises (малі підприємства)** — the "small" forms **1-м (balance) and 2-м (income statement)**.
- **Micro/small** — the **simplified report forms 1-мс / 2-мс** ("спрощений фінансовий звіт").

Criteria (simplified/small): annual revenue below the statutory threshold (in the millions of UAH, updated yearly) **or** number of employees below 20 (exact limits are set annually — do not hard-code).

**2U's target audience (small orgs, POC) → the 1-мс/2-мс level is the right reference.**

## 2. Statement set (full set per P(С)БО 10)

| Statement | What it shows |
|---|---|
| **Баланс** (Statement of financial position) | Assets = Liabilities + Equity, at a date |
| **Звіт про фінансові результати** (P&L) | Income − expenses → profit/loss, for a period |
| **Звіт про рух грошових коштів** (Cash flow) | Cash inflow/outflow by operating/investing/financing |
| **Звіт про зміни власного капіталу** (Equity changes) | Δ equity by line |
| **Звіт про виконання грошових зобов'язань** (Cash obligations, for debtors) |
| **Примітки** (Notes) | accounting policy, valuations, breakdowns |

The simplified (1-мс) balance is a **condensed balance**: a handful of asset lines
(cash, bank, receivables, inventories, non-current assets), a handful of liability lines
(payables, taxes, wages, loans, capital), total equity. 2-мс P&L: gross revenue,
COGS, operating income/loss, finance income/loss, net result, tax.

## 3. What this means for 2U

1. **Balance is derivable from the register** (sum of Дт/Кт per account) — Task 02's
   "register balance query" is the seed of the full balance statement.
2. **P&L is derivable** if we later add class 7/8/9 accounts: income accounts credit
   balance − expense accounts debit balance = financial result (791/792/793 → 441,
   per `ukr-typical-operations.md` §2).
3. **Cash flow** requires class 3 accounts (301/311) + categorization by flow type
   (operating/investing/financing) — not in Task 02 scope.
4. **Forms are documents, not ledgers.** The engine's job is the *register*; any form
   (balance, P&L, 1-мс) is a **view over the register** (+ closing entries). No special
   storage needed.

## 4. Deadlines & filing (context, not POC scope)

- Annual financial statements: filed by **March 31** of the following year (Law 996-XIV;
  extended for tax-registered entities in practice).
- Quarterly for large entities (per Law 996-XIV + MoF instructions).
- Submission format: electronic (EAS / MoF portal) for registered entities.
- 2U POC does not file; it only needs the *data model* that makes these statements
  derivable.
