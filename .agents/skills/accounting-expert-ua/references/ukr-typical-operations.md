# Типові бухгалтерські проводки (typical Дт/Кт entries)

Verified sources: buhoblik.org.ua (зарплата), factor.academy (закриття року), Instruction 291.
Format: `Дт X — Кт Y`. Accounts per `ukr-chart-of-accounts.md`.

## 1. Payroll (зарахування, утримання, виплата)

### 1.1 Accrual (accrue wages as an expense)
The debit side depends on which function the employee performs:

| Employee function | Дт | Кт |
|---|---|---|
| Administrative staff | 92 (Адм. витрати) | 661 |
| Sales staff | 93 (Витрати на збут) | 661 |
| General production | 91 (Загальновиробничі) | 661 |
| Capital construction | 15 (Капітальні інвестиції) | 661 |
| Production (if class 8 used in policy) | 81 (Витрати на оплату праці) | 661 |

### 1.2 Employer social contribution (ЄСВ 22%, on top of gross)
| Дт | Кт |
|---|---|
| 92 (or 91/93 per function) | 651 (Загальнообов'язкове держ. соцстрахування) |

### 1.3 Withholdings from the employee (deducted from 661)
| Operation | Дт | Кт |
|---|---|---|
| ПДФО 18% | 661 | 641 (Розрахунки за податками) |
| Військовий збір 5% | 661 | 642 (Розрахунки за обов'язкими платежами) |
| Employee social contribution 1.5% (check current) | 661 | 642 (or 651 — depends on legislation version) |

### 1.4 Payment of wages
| Operation | Дт | Кт |
|---|---|---|
| Paid from cash | 661 | 301 |
| Paid to bank cards | 661 | 311 |

### 1.5 Payment of withheld taxes to budget
| Operation | Дт | Кт |
|---|---|---|
| ПДФО | 641 | 311 |
| Військовий збір / ЄСВ | 642 / 651 | 311 |

### 1.6 Sick leave from the social fund
| Дт | Кт |
|---|---|
| 65 (Розрахунки за страхуванням) | 661 |

### 1.7 Vacation from the vacation reserve
- Reserving the reserve: Дт 92 — Кт 471
- Granting vacation: Дт 471 — Кт 661

## 2. Period close → financial result → profit (annual/quarterly)

### 2.1 Accrue current-year taxes before closing
- Tax on expenses (e.g. land tax, ЄПО): Дт 92 (91/93 per nature) — Кт 641
- Mandatory fees: Кт 642
- Deferred to future periods (declared for the year): accrue Дт 39 — Кт 641/642, then write off Дт 9x — Кт 39 in the periods.

### 2.2 Close income and expense accounts to financial result
- **Incomes:** Дт 70, 71, 72, 73, 74 — Кт 791, 792, 793 (70/71 → 791, 72/73 → 792, 74 → 793)
- **Expenses:** Дт 791, 792, 793 — Кт 90, 91, 92, 93, 94, 95, 96, 97 (90–94 → 791, 95/96 → 792, 97 → 793)

After this: credit balance of 791/792/793 = profit of the respective activity; debit = loss.

### 2.3 Corporate income tax (18%)
Simplified payers (no tax-difference corrections, shortened reporting) — **the 2U POC case**:
- Accrue/pay: **Дт 98 — Кт 641** (that's all; expense line "податок на прибуток" = this sum)

Full reporters (correcting for tax differences):
- Δ deferred tax liability: Дт 98 — Кт 54 (increase) / Дт 54 — Кт 641 (decrease)
- Δ deferred tax asset: Дт 17 — Кт 641 (increase) / Дт 98 — Кт 17 (decrease)
- Then write the total income-tax expense to result: **Дт 791 — Кт 98** (or Дт 98 — Кт 791 for income)

### 2.4 Close account 79 to retained earnings
- Profit: **Дт 791, 792, 793 — Кт 441** (increases unallocated profit)
- Loss: **Дт 441, 442 — Кт 791, 792, 793** (increases uncovered losses on 442)
- Afterwards 441/442 are consolidated into a single net balance of 44.

### 2.5 Dividends (optional)
- Declare dividend: Дт 443 — Кт **671** ¹
- Pay dividend: Дт **671** ¹ — Кт 311 (ПДФО 18% withheld: Дт 671 — Кт 641)

¹ Account 671 (Settlements with participants) carries the mandatory субконто **Контрагент**
(founder/shareholder). In 2U (Task 02E) this is the `counterparty_id` column on
`journal_entry_lines` with the counterparty type `founder`.

## 3. Purchase of goods/materials (ВТЗ — transport procurement costs noted)

| Operation | Дт | Кт |
|---|---|---|
| Purchase of materials/goods (net of VAT) | 201 / 281 | **631** ¹ |
| VAT input (20%) on purchase | **200 (ПДВ по товарах)** | 641 |
| Prepayment to supplier | 371 | 311 |
| Settlement of 631 (payment) | **631** ¹ | 311 |

¹ Account 631 (Payables to suppliers) carries the mandatory субконто **Контрагент**
(Counterparty) + **Договір** (Contract). Without these dimensions the account balance is
correct in total but unanswerable per-supplier: "how much do we owe Car Dealer Ltd under
contract #CAR-2026-001?" requires the subconto. In 2U (Task 02E) these are the
`counterparty_id` / `contract_id` columns on `journal_entry_lines`, propagated from the
document at posting time.

## 4. Sale of goods

| Operation | Дт | Кт |
|---|---|---|
| Revenue (gross incl. VAT) | **361** ¹ | 702 |
| VAT output (20% portion of gross) | 702 | 641 |
| Cost of goods sold | 902 | 281 |
| Receivable settlement (buyer pays) | 311 | **361** ¹ |
| VAT payment to budget | 641 | 311 |

¹ Account 361 (Receivables from customers) carries the mandatory субконто **Контрагент**
(Counterparty) + **Договір** (Contract) — the mirror of 631 on the asset side. Without these
dimensions you cannot answer "how much does Customer Ltd owe us under contract #INV-2026-007?"

Net VAT payable = output (702→641) − input (200→641). 643 "податкові зобов'язання" / 644 "податковий кредит" used when VAT is filed via the tax office account (315 special VAT bank account).

## 5. Fixed assets & depreciation

| Operation | Дт | Кт |
|---|---|---|
| Acquisition (net) | 103/104/105… | **631** ¹ (+ 200 VAT) |
| Monthly depreciation accrual | 92 (or 91/93) | **131** (Знос ОС) |
| Disposal (to operating result) | 976 (Списання НМА) | 10x − 131 (net book value) |

¹ The same 631 субконто rule applies (see §3): the acquisition entry must carry
Counterparty + Contract on the 631 line. In the "buy a car" 2U scenario (Task 02D/02E)
this is `Car Dealer Ltd` / `#CAR-2026-001`.

## 6. Cash ↔ bank and FX (brief)

| Operation | Дт | Кт |
|---|---|---|
| Cash to bank | 311 | 301 |
| Buy FX (cash) | 302 | 301 (+ 942 expense / 711 income) |
| Operational FX difference (revaluation of monetary items at NBU rate) | 714 (gain) / 945 (loss) | 311/302 (revaluation side, net) |
| Accumulated non-operational FX difference | — | **423** (equity, revaluation of equity-denominated items) |

Detailed rules → `ukr-multicurrency.md`.

---

### Notes for 2U implementation

- The POC engine records the *structure* of these entries (Дт account, Кт account, amount,
  currency, date, counterparty, contract) — no tax computation is done by the engine (For now).
- **Task 02D** introduced OperationTemplates that encode the typical проводки for
  `initial_capital_injection`, `asset_acquisition`, and `payment`. Executing a template
  creates a `manual_journal` document; the user supplies amounts.
- **Task 02E** adds Counterparty and Contract as subconto dimensions on `journal_entry_lines`.
  The accounts that carry these dimensions in Ukrainian practice are marked with ¹ above.
  The implementation propagates the document's counterparty/contract to all its register
  lines (a POC simplification; per-account subconto configuration is a later task).
- The engine invariants: sum(Дт in base) == sum(Кт in base) per document; register is the
  source of truth for balances; unpost = delete register rows (atomic). Subconto columns are
  nullable and do not participate in the balance check.
