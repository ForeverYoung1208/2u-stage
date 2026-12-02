# Ukrainian Accounting Basics for 2U — Overview

> Research snapshot for the 2U offline-first accounting core (Task 02 POC).
> Split by topic; each file is self-contained. Index below.

| File | What it covers |
|------|----------------|
| [`RESEARCH_PLAN.md`](./RESEARCH_PLAN.md) | Status of this research (what's done/todo, sources) |
| [`ukr-legal-framework.md`](./ukr-legal-framework.md) | Law 996-XIV, Instruction 291, НП(С)БО, PSBO, governing bodies, 2025 tax rates, accounting policy principles |
| [`ukr-chart-of-accounts.md`](./ukr-chart-of-accounts.md) | Full official План рахунків (classes 0–9, all subaccounts) + mapping to the Task-02 minimal chart (51/57/90/41) |
| [`ukr-typical-operations.md`](./ukr-typical-operations.md) | Дт/Кт проводки: payroll, purchases, sales, VAT, fixed assets, period close, profit → 441, income tax, dividends |
| [`ukr-multicurrency.md`](./ukr-multicurrency.md) | Functional/reporting currency, NBU rate, recognition & revaluation, курсові різниці 714/945/423, mapping to Task 02 |
| [`ukr-reporting.md`](./ukr-reporting.md) | Financial statements (balance, P&L, cash flow), small/micro simplified forms 1-м/2-м, 1-мс/2-мс, deadlines, why forms = views over the register |
| [`ukr-period-closing.md`](./ukr-period-closing.md) | End-of-day (FX revaluation), month (no close — reporting slice), year close (extra entries zeroing P&L accounts → 441), implications for 2U |

## 30-second summary for the 2U core

1. **Accounting = a double-entry register.** Every document is a set of (date, Дт account,
   Кт account, amount, currency, rate) lines; posting = insert into the register atomically.
   Register always balances: Σ Дт = Σ Кт.
2. **Ledger (реєстр) is the source of truth.** Balances, statements, reports are all
   *derived* (queries over the register). Unpost = atomically remove the document's rows.
3. **Accounts are coded.** Official chart = 2-digit synthetic + 3-digit subaccounts
   (Instruction 291). 2U POC uses a flat minimal chart (51 cash / 57 bank / 90 sales /
   41 cost of sales) — a deliberate simplification, mappable to official codes
   (301 / 311 / 702 / 902). See `ukr-chart-of-accounts.md` §4.
4. **Multi-currency is per-line data.** Each line: amount in its currency + rate at the
   document date → base-currency (UAH) amount. FX differences (714/945/423) are just
   more entry patterns, computed later if needed. Task 02 already models this.
5. **Taxes are configuration, not code.** Rates (VAT 20%, income 18%, ПДФО 18%,
   military levy 5%, ЄСВ 22% — 2025) change yearly; any tax math must read configured
   per-date rates, exactly like exchange rates. The POC engine does no tax computation.
6. **Statements are views.** Balance = register balance per account; P&L = class 7/8/9
   flow; simplified forms 1-мс/2-мс for small orgs (2U's target) are condensed versions.

## What this does NOT cover (deliberately)
- Tax filing / e-reporting (ДПС), tax accounting specifics beyond rates
- Payroll as a module (only проводки patterns)
- Year-end automation (period locking is Task-02's manual `document_date` field)
- Analytical dimensions / subconto (flat chart in POC)
