# Валютні операції та різниці курсові

## 1. Валюта ksiąg

- Księgi ведуться **у PLN** (art. 9 ust. 1 UoR). Валютні суми зберігаються на kontach
  walutowych (101, 131, 201-2, 202-2) паралельно — у валюті та в PLN.
- Курс — **kurs średni NBP, Tabela A** (EUR, USD, GBP …), публікується в робочі дні.

## 2. Курс на дату операції

### Бухгалтерія (art. 30 ust. 2 UoR)
- **Купівля / продаж валюти та оплата należności / zobowiązań** — **kurs faktycznie
  zastosowany** (курс банку, через який проходить операція).
- **Інші операції** (напр. faktura) — **kurs średni NBP z dnia poprzedzającego** дату операції
  (якщо інший курс не встановлено в митному документі).
- На практиці більшість фірм для faktur бере kurs NBP з **останнього робочого дня перед**
  датою — щоб збігалося з податками.

### Податки
- **PIT** art. 11a / **CIT** art. 12 ust. 2 і art. 15 ust. 1: przychody і koszty у валюті —
  за **kursem średnim NBP z ostatniego dnia roboczego poprzedzającego** день отримання
  przychodu / poniesienia kosztu.
- **VAT** art. 31a: база в валюті — kurs średni NBP з останнього робочого дня перед днем
  **powstania obowiązku podatkowego** (art. 19a); якщо faktura виставлена до obowiązku —
  день перед датою faktury. Альтернатива — курс ЄЦБ (за вибором, art. 31a ust. 2a).
- **Zaliczka (аванс) у валюті** — немонетарна: przychód / VAT від авансу — за курсом дня
  перед отриманням авансу; на частину, покриту авансом, курс не перераховується.

> У 2U це правило компанії `previous_business_day` (профілі `pl/*`): поле «kurs NBP»
> заповнюється автоматично курсом попереднього робочого дня.

## 3. Wycena bilansowa (art. 30 ust. 1 UoR) — лише sp. z o.o. / księgi rachunkowe

- **На dzień bilansowy** aktywa i pasywa pieniężne у валюті (каса, банк, należności,
  zobowiązania, кредити) — за **kursem średnim NBP z tego dnia**.
- Różnice kursowe з wyceny і з realizacji: **dodatnie → 750 Przychody finansowe**,
  **ujemne → 751 Koszty finansowe** (art. 30 ust. 4); виняток — капіталізація в ціні ŚT в
  будові / запасів.
- Можна (polityka rachunkowości) коригувати wycenę також на кінець місяця / кварталу.
- **Немонетарні** статті (ŚT, запаси, отримані / сплачені аванси) — за історичним курсом, не
  переоцінюються.

## 4. Різниці курсові в податку на дохід

| Метод | Що визнається | Де |
|---|---|---|
| **Metoda podatkowa** (CIT art. 15a, PIT art. 24c) — за замовчуванням | **лише zrealizowane** różnice: між курсом визнання (przychód / koszt) і фактичним курсом оплати; nie zrealizowane (з wyceny) — **податково нейтральні** → różnice przejściowe | облік: 750/751 з wyceny виключаються з податкової бази |
| **Metoda rachunkowa** (CIT art. 9b ust. 1 pkt 2, PIT art. 14b) | różnice як в обліку (включно з wyceną bilansową) | вибір повідомляється в CIT-8 / PIT; застосовується ≥ 3 роки |

- Для власних валютних коштів (рахунок у банку) різниці виникають і при виплаті з рахунку
  — для визначення курсу «вибуття» зазвичай FIFO (art. 15a ust. 4 / art. 24c ust. 4).
- Купівля / продаж валюти в банку: різниця між курсом банку та курсом NBP / історичним
  курсом — różnica kursowa.

## 5. JDG на KPiR

- Немає wyceny bilansowej. Należności / zobowiązania і валютний рахунок ведуться за
  **історичним курсом** (курс дня перед подією).
- **Dodatnie zrealizowane różnice → KPiR kol. 10 (pozostałe przychody)**,
  **ujemne → kol. 15 (pozostałe wydatki)**.
- Типові події: оплата клієнтом faktury в USD (курс дня перед оплатою vs курс дня перед
  датою przychodu); обмін USD → PLN у банку (курс банку vs історичний курс); витрата з
  валютного рахунку (курс NBP дня перед витратою vs історичний).
- У 2U (`pl/jdg-kpir`) ці різниці **обчислюють самі операції** (`receipt_usd`,
  `usd_exchange`, `usd_expense`), нічого не переоцінюється (рахунки не позначені як такі, що
  підлягають переоцінці).

## 6. Приклад (sp. z o.o.)

Faktura за послуги 1 000 USD, дата 2026-03-10, NBP за 2026-03-09 = 3,90 → 3 900,00 zł.
Оплата 2026-03-25, банк зарахував по курсу 3,95 → 3 950,00 zł.

| Операція | Wn | Ma | PLN |
|---|---|---|---|
| Faktura | 201-2 | 700 | 3 900,00 |
| Wpływ | 131 | 201-2 | 3 950,00 (USD 1 000) |
| Різниця курсова (zrealizowana) | 201-2 | 750 | 50,00 |

На 31.12 залишок 131 у USD переоцінюється за NBP 31.12 → Wn 131 / Ma 750 або Wn 751 / Ma 131
(податково — лише при metodzie rachunkowej).
