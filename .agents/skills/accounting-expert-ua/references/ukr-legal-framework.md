# Ukrainian accounting legal framework (for 2U)

## 1. Core normative acts

| Act | What it is |
|-----|-----------|
| **Law of Ukraine "On Accounting and Financial Reporting" № 996-XIV, 16.07.1999** | The foundation: who must keep accounting (all enterprises, regardless of size or form; individuals on the general tax regime; budget institutions), reporting obligations, forms, state control, liability. |
| **Ministry of Finance Order № 291, 30.11.1999** — "План рахунків бухгалтерського обліку активів, капіталу, зобов'язань і господарських операцій підприємств і організацій" + Інструкція про його застосування | The mandatory official chart of accounts (see `ukr-chart-of-accounts.md`). Entities may add their own subaccounts but may not invent synthetic accounts outside the plan. |
| **National Pronouncements (Standards) of Accounting in the Business Sector — НП(С)БО** | ~40 standards issued by MoF (e.g. НП(С)БО 1 "General requirements", НП(С)БО 8 "Accounting in foreign currency", П(С)БО 10 "Financial statements", etc.). These are the measurement rules. |
| **Conceptual framework for financial reporting** ("Концептуальна база") | Approved by MoF; defines the accounting model (accrual basis, going concern, asset/liability/equity definitions). |
| **Tax Code of Ukraine (ПКУ), № 2755, 28.12.2004** | All direct and indirect taxes (VAT, income tax, ПДФО, military levy, ЄСВ rates & deadlines). |
| **Law "On the Application of Value-Added Tax"** (VAT law) | VAT registration, taxable operations, deduction rules. |
| **Law "On the Pension System"** (№ 1002-IX, 21.07.2023, in force 01.07.2025) | Reformed ЄСВ rates & pension accrual (rates below — check current year). |

## 2. Who governs / who reports to whom

- **Ministry of Finance (MoF)** — approves the chart of accounts, НП(С)БО, reporting forms; sets the official exchange rate via NBU.
- **National Bank of Ukraine (NBU)** — publishes the **official UAH/foreign-currency exchange rate** daily — the mandatory rate for revaluation of monetary items and for re-measurement of foreign-currency transactions in accounting (PSBO 8).
- **State Treasury** — for budget institutions (not relevant for 2U's small-org target).
- **Tax authorities (ДПС/ГНС)** — tax returns are built from the accounting records; accounting is the source of truth for the tax base (with tax-specific adjustments).

## 3. Key general principles (from Law 996-XIV + НП(С)БО 1)

1. **Accrual basis** (метод нарахування) — a transaction is recognized when it occurs, not when cash moves.
2. **Going concern** (безперервність) — the entity continues in the foreseeable future.
3. **Double-entry bookkeeping** — every transaction is a Дт/Кт pair; the ledger must always balance (Σ Дт = Σ Кт).
4. **Functional vs reporting currency** — an entity's accounting currency; for most UA entities it is **UAH**; financial statements are in UAH (see `ukr-multicurrency.md`).
5. **Accounting policy (облікова політика)** — a mandatory annual management decision (order of the owner) fixing: chart of accounts used, methods of valuation (depreciation method, inventory costing, impairment, provisions), FX accounting method, etc. Changes require a new policy for the next year (retrospective application for changes in accounting *estimates* is separate).
6. **Primary documents (первинні документи)** — every operation must be supported by a primary document (invoice, act, payroll calc, bank statement, etc.). Accounting records must be traceable to them.
7. **Records are permanent** — accounting books are kept at least 10 years (paper: 5, electronic: 10 per Law 996-XIV amendments).

## 4. Current tax rates (2025; verify before hard-coding)

| Tax | Rate | Base | Who pays |
|-----|------|------|----------|
| **VAT (ПДВ)** | **20%** | taxable sales + imports | the entity (recoverable input VAT reduces liability) |
| **Corporate income tax (податок на прибуток)** | **18%** | taxable profit (taxable income after adjustments) | the entity |
| **ПДФО (personal income tax)** | **18%** | employee income (wages, dividends 18%, real-estate sales 5%/9% etc.) | employee (withheld by employer) |
| **Military levy (військовий збір)** | **5%** (from 01.01.2025; was 1.5% before) | employee income incl. wages | employee (withheld by employer) |
| **Social insurance (ЄСВ)** | employer **22%** (was raised by pension law — verify per year; includes pension 20.5% + TDI 1.5%); employee **1.5%** | gross wages | employer + employee |

Total withheld from a regular employee in 2025: ПДФО 18% + military levy 5% = **23%** of gross (+ 1.5% social, check current legislation). Employer pays **+22%** ЄСВ on top.

> Rates change frequently in UA (military levy went 1.5% → 5% in 2025). The 2U POC must **not** hard-code rates; any tax calculation should read configured rates per date, like exchange rates do in Task 02.

## 5. What 2U is *not* required to implement for the POC (Task 02 scope)

- VAT accounting (200/315/641/644), tax returns, e-reporting to tax authorities
- Payroll module (only generic journal entries)
- Period locking / annual close automation (document date is the period key in POC)
- Analytical dimensions / subconto (flat chart)
- Full financial statements (register balance query only)

These exist in the legal framework above as the *context* the POC is simplified from.
