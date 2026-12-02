# Research plan — Ukrainian accounting basics (for 2U)

Rule: each piece is saved to its own file as soon as it is figured out and
marked **[done]** here. Context-safe: re-reading files is cheap, lost context is not.

| # | Piece | Target file | Status |
|---|-------|-------------|--------|
| 0 | This plan | `RESEARCH_PLAN.md` | [done] |
| 1 | Full chart of accounts (classes 0–9 + off-balance), official codes | `ukr-chart-of-accounts.md` | [done] |
| 2 | Legal framework: Law 996-XIV, Instruction 291, PSBO, who governs, accounting policy | `ukr-legal-framework.md` | [done] |
| 3 | Current tax rates (2025): VAT 20%, income tax 18%, ПДФО 18%, military levy 5%, ЄСВ employer 22% | `ukr-legal-framework.md` | [done] |
| 4 | Проводки: payroll (accrual, withholdings, payment) | `ukr-typical-operations.md` | [done] |
| 5 | Проводки: period close → financial result (791/792/793), income tax (98/641/54/17), profit → 441 | `ukr-typical-operations.md` | [done] |
| 6 | Проводки: purchase + VAT input, sale + VAT output, depreciation (standard entries, codes verified) | `ukr-typical-operations.md` | [done] |
| 7 | Multi-currency basics (functional vs reporting currency, NBU rate, курсові різниці 714/945/423) | `ukr-multicurrency.md` | [done] |
| 8 | Financial reporting forms + simplified 1-мс/2-мс for small/micro entities | `ukr-reporting.md` | [done] |
| 9 | Mapping: Task-02 minimal chart (51/57/90/41) → official codes | `ukr-chart-of-accounts.md` §4 | [done] |
| 10 | Overview / index file tying everything together | `ukr-accounting-basics.md` | [done] |
| 11 | Period closing (end of day / month / year) + account-vs-register source-of-truth concept | `ukr-period-closing.md` | [done] |

## Sources used (verified working)
- `buhgalter911.com/uk/normativnaya-baza/instr-plan-rah/plan-rah/plan-schetov-buhgalterskogo-1021043.html` — full План рахунків (Instruction 291)
- `buhoblik.org.ua/uchet/organizacziya-buxgalterskogo-ucheta/388-plan-raxunkiv.html` — same plan, 2026 ed.
- `buhoblik.org.ua/uchet/zadolzhennosti/3725-oblik-zarplati.html` — payroll проводки
- `factor.academy/blog/yak-zakriti-rik-provodki/` — period-close проводки
- `factor.academy/blog/formuyemo-finansovij-rezultat-provodki/` — financial result conduct (not yet read in depth)
- smartcapital / ecofin / ifin — 2025 tax rates (ПДФО 18%, military levy 5%, ЄСВ 22%)
