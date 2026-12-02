# Закриття періоду: місяць, рік

## Головна ідея

Як і в Україні, **реєстр не «закривається»** — він безперервний і завжди збалансований.
Закриття = **додаткові записи** (перенесення przychodów / kosztów на 860, CIT, wycena) і
**контрольні процедури** (inwentaryzacja, zamknięcie ksiąg). Блокування закритого періоду —
окрема функція контролю.

## 1. Щомісячний календар (sp. z o.o. і JDG)

| Термін | Що |
|---|---|
| до **20-го** | ZUS (DRA / RCA, внески за попередній місяць — усі płatnicy крім budżetówek) |
| до **20-го** | zaliczka CIT / PIT за попередній місяць (mały podatnik — квартально); PIT-4 від зарплат; ryczałt |
| до **25-го** | JPK_V7M (або JPK_V7K щокварталу) + сплата VAT; VAT-UE (informacja podsumowująca) |
| щомісяця | amortyzacja, rozliczenia międzyokresowe, нарахування зарплати (до 10-го дня наступного місяця — виплата за Kodeksem pracy) |
| за потреби | wycena валютних позицій на кінець місяця (якщо передбачено polityką) |

## 2. Кінець року — sp. z o.o.

1. **Inwentaryzacja** (art. 26–27 UoR):
   - **spis z natury** — каса, запаси, ŚT (ŚT на огороженій території — раз на 4 роки);
   - **potwierdzenie sald** — банк, należności (крім фізосіб, спірних, публічноправних);
   - **weryfikacja** — WNiP, ŚT w budowie, rozrachunki publicznoprawne, z pracownikami.
   Термін: стан на останній день року, процедури — від 4-го кварталу до 15 січня.
2. **Wycena bilansowa**: валютні позиції (NBP 31.12, → 750/751), odpisy aktualizujące
   (należności 290 → 761; запаси), rezerwy (urlopy, odprawy, гарантії — 840), RMK (640 / 840).
3. **Amortyzacja** за грудень, завершення rozliczeń.
4. **Podatek dochodowy**: CIT bieżący (Wn 870 / Ma 222) і odroczony (KSR 2).
5. **Przeniesienie** przychodów і kosztów на 860; 870 → 860 (див. `pl-typical-operations.md` §8).
6. **Zamknięcie ksiąg rachunkowych** (art. 12 ust. 2) — не пізніше ніж через **3 місяці** після
   dnia bilansowego (31.03); після цього записи в закритий рік неможливі (лише виправлення до
   затвердження звіту — art. 12 ust. 2 pkt 1).
7. **Bilans otwarcia** наступного року = bilans zamknięcia (zasada ciągłości, art. 5);
   wynik переходить з 860 на 820 (rozliczenie wyniku finansowego) до затвердження.

## 3. Терміни звітності sp. z o.o. (рік = календарний)

| Термін | Дія | Норма |
|---|---|---|
| **31.03** | sporządzenie sprawozdania finansowego (XML), підпис усіма членами zarządu + особою, що вела księgi | art. 52 UoR |
| **31.03** | **CIT-8** (+ CIT-8/O, CIT/TP) і доплата CIT за рік | art. 27 CIT |
| до **30.06** | badanie biegłego rewidenta (якщо обов'язкове, art. 64) — до затвердження | |
| **30.06** | **zatwierdzenie** sprawozdania zwyczajnym zgromadzeniem wspólników + uchwała o podziale zysku / pokryciu straty | art. 53 UoR, art. 231 KSH |
| **+15 днів** від затвердження | подання до **KRS (RDF, eKRS)**: sprawozdanie, uchwała o zatwierdzeniu, uchwała o podziale zysku, sprawozdanie z działalności (якщо є), opinia biegłego | art. 69 UoR |
| **+10 днів** | для spółek поза KRS — до KAS; spółki в KRS — KAS бере з RDF | art. 27 ust. 2 CIT |

Badanie обов'язкове (art. 64), якщо в попередньому році перевищено 2 з 3 порогів: середня
зайнятість ≥ 50, сума aktywów, przychody netto (суми в PLN оновлювалися — перевіряй актуальні).

## 4. Кінець року — JDG

- **Spis z natury** на 31.12 (і на 1.01 / день початку діяльності) — вноситься до KPiR
  (кол. 17 / поле підсумків), впливає на dochód (`pl-jdg.md`).
- Нарахування й сплата zaliczki за грудень (до 20.01) — або включення в річну декларацію.
- **PIT-36** (skala) / **PIT-36L** (liniowy) / **PIT-28** (ryczałt) — до **30.04** наступного
  року; річне розрахування składki zdrowotnej — у тій же декларації / в ZUS DRA за квітень
  (до 20.05).
- Перевірка лімітів: 2 mln EUR (ryczałt, mały podatnik), 2,5 mln EUR (обов'язок ksiąg),
  240 000 zł (zwolnienie VAT).
- KPiR: підсумки місяців і року; 2026+ — нова форма (19 колонок).

## 5. Імплікації для 2U

- Закриття року в 2U = **звичайні документи** з записами вище (перенесення на 860, CIT,
  розподіл), через шаблони операцій; ніякого особливого режиму.
- Wycena bilansowa sp. z o.o. — механізм переоцінки 2U для рахунків «підлягає переоцінці»
  (101, 131, 201-2, 202-2) з курсовими рахунками 750 / 751.
- Для JDG (`pl/jdg-kpir`) переоцінки немає; spis z natury — записи на `SPIS-P` / `SPIS-K`
  проти `TECH`.
- Блокування закритого періоду (zamknięcie ksiąg) у 2U ще не реалізоване — попереджай
  користувача, що записи в закритий рік технічно можливі.
