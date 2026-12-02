# Period "closing" in Ukrainian accounting (end of day / month / year)

## The one idea to remember

**The register (ledger) is never closed.** It is a continuous, always-balanced stream of
entries (ΣДт = ΣКт after every posted document — the "end of day" is guaranteed by this
invariant, not by a procedure). "Closing" exists only for **temporary (income/expense)
accounts** and is done by posting *more entries* — never by deletion, never by a special
mode.

## End of day

- No formal close. The register is continuously balanced by construction.
- The only real daily procedure: **FX revaluation** of monetary items (cash 30x, bank 31x,
  receivables 36…) at the NBU closing rate → difference booked as a normal entry:
  - gain → **Кт 714** (operational FX difference income)
  - loss → **Дт 945** (operational FX difference loss)
- (PSBO 21: revaluation is required on each transaction date and on each balance-sheet date.)

## End of month

- **No close at all.** The ledger keeps accumulating.
- Month/quarter/year boundaries are **reporting concepts**: slice the register by date,
  produce the statement. Nothing in the ledger changes.
- "Period lock" (refuse entries dated in a closed period) is a *control* feature — separate
  from closing. In 2U it is deferred (DESIGN 2.9, Task 02 out of scope).

## End of year — the only true close

A set of **extra journal entries** (all regular Дт/Кt, same register):

1. **Accrue income tax** (before closing): Дт 98 — Кт 641
2. **Zero the income accounts**: Дт 70, 71, 72, 73, 74 — Кт 791, 792, 793
3. **Zero the expense accounts**: Дт 791, 792, 793 — Кт 90, 91, 92, 93, 94, 95, 96, 97
4. **Close the result to equity**: Дт 791, 792, 793 — Кт 441 (profit)
   (or loss: Дт 441/442 — Кт 791, 792, 793)

### Why only P&L accounts close

- Accounts **70–98 are temporary**: they measure *this period's* activity and are designed
  to restart from zero every year.
- Balance-sheet accounts (cash, bank, fixed assets, capital) are **permanent**: their
  balance carries forward automatically — nothing is deleted, only the temporary accounts
  are zeroed by offsetting entries.
- The net result of the year lands in **441 (equity, permanent)**: that's how profit
  "survives" into the next year.

Full period-close проводки → `ukr-typical-operations.md` §2.

## Implications for 2U

- "Year close" in 2U = a **system-generated document** whose lines are exactly the entries
  above. Same engine, same `journal_entries` table, no close mode, no special storage.
- FX revaluation documents = ordinary documents with Кт 714 / Дт 945 lines.
- Period slicing for reports = date filter over the register (Task 02 already keys periods
  by `documents.date`).
- Task 02 flat chart (51/57/90/41): 90/41 are temporary (P&L-like) accounts — their balances
  accumulate; closing is out of POC scope but mechanically identical later.
