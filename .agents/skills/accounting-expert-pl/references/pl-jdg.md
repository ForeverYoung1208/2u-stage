# JDG — jednoosobowa działalność gospodarcza

## 1. Форми оподаткування (PIT)

| Форма | Ставка | База | Облік | Декларація | Składka zdrowotna 2026 |
|---|---|---|---|---|---|
| **Skala podatkowa** (zasady ogólne) | 12% / 32% (поріг 120 000 zł), kwota wolna 30 000 zł | dochód = przychód − koszty | KPiR | PIT-36 | **9% dochodu**, мін. **432,54 zł/міс.**; не відраховується |
| **Podatek liniowy** | 19% | dochód | KPiR | PIT-36L | **4,9% dochodu**, мін. **432,54 zł**; відраховується до річного ліміту (оновлюється щороку — перевіряй) |
| **Ryczałt od przychodów ewidencjonowanych** | 2–17% (ІТ 12%, багато послуг 8,5% / 15%) | przychód (без витрат) | ewidencja przychodów | PIT-28 | фіксована за порогами przychodu: ≤ 60 000 zł — **498,35 zł**; 60–300 тис. — **830,58 zł**; > 300 000 — **1 495,04 zł**; 50% сплаченої відраховується від przychodu |
| **Karta podatkowa** | фіксована | — | — | PIT-16A | лише ті, хто мав її до 2022 |

- **Вибір / зміна форми**: заява до US (або в CEIDG) до **20-го числа місяця після** першого
  przychodu в році (для грудня — до кінця року); діє на весь рік і продовжується, якщо не
  змінено.
- Ліміт ryczałtu та статус mały podatnik — **2 mln EUR** przychodu (2026: ≈ 8 517 000 zł).
- **Zaliczki**: щомісяця до 20-го; mały podatnik і ті, хто починає, — можуть квартально.
  Zaliczki uproszczone (від доходу позаминулого року) — за вибором.
- **Metoda kasowa** (art. 14c PIT) — przychód у день оплати для małych podatników, що
  ведуть KPiR (лише якщо обрано).
- Виключення: skala та liniowy не можна обрати для доходів від колишнього роботодавця за
  тими ж діями в тому ж / попередньому році (art. 9a ust. 3); ryczałt — аналогічні обмеження.

## 2. ZUS власника (2026)

Бази: мінімальна зарплата 2026 — **4 806 zł**; prognozowane przeciętne wynagrodzenie —
**9 420 zł**.

| Етап | Тривалість | Соціальні внески |
|---|---|---|
| **Ulga na start** | 6 повних місяців | 0 (лише zdrowotna) |
| **Preferencyjny ZUS** («mały ZUS») | 24 місяці | база **1 441,80 zł** (30% мін. зарплати), без FP |
| **Mały ZUS Plus** | 36 міс. у межах 60 | база залежить від доходу минулого року (між 30% мін. зарплати та 60% прогн. середньої); przychód за попередній рік ≤ 120 000 zł |
| **Pełny ZUS** | далі | база **5 652 zł** (60% × 9 420) |

Pełny ZUS 2026 (на базі 5 652 zł):
| Внесок | Ставка | Сума |
|---|---|---|
| emerytalne | 19,52% | 1 103,27 zł |
| rentowe | 8,00% | 452,16 zł |
| chorobowe (dobrowolne) | 2,45% | 138,47 zł |
| wypadkowe | 1,67% | 94,39 zł |
| Fundusz Pracy (+ FS) | 2,45% | 138,47 zł |
| **Разом społeczne** | | **1 926,76 zł** |
| + składka zdrowotna (мін.) | | 432,54 zł → **2 359,30 zł** |

- Сплата — до **20-го** числа за попередній місяць.
- Społeczne składki: **відраховуються від dochodu** (у PIT-36/36L) або можуть бути
  kosztem у KPiR (кол. 15) — але не і там, і там. У 2U (`pl/jdg-kpir`) — окремий рахунок
  `ODL-ZUS`, відрахування в PIT-36, не колонка KPiR.
- Składka zdrowotna рахується щомісяця від доходу попереднього місяця (skala / liniowy) і
  уточнюється річно; при ryczałcie — від річного przychodu.

## 3. KPiR — podatkowa księga przychodów i rozchodów

**Підстава:** Rozporządzenie MFiG z 6.09.2025 (**Dz.U. 2025 poz. 1299**), чинне з
**1.01.2026** (замінило регуляцію 2019). Ведеться польською, у PLN, у хронологічному порядку,
**електронно** (програмою) — під майбутній JPK_PKPIR (обов'язок електронної форми з 2026 —
перевіряй актуальний стан).

**19 колонок форми:**
| Кол. | Зміст |
|---|---|
| 1 | Lp. |
| 2 | Data zdarzenia gospodarczego |
| 3 | **Numer identyfikujący fakturę w KSeF** |
| 4 | Numer dowodu księgowego |
| 5 | Kontrahent — identyfikator podatkowy (NIP, з кодом країни для іноземців) |
| 6 | Kontrahent — imię i nazwisko (nazwa firmy) — *лише якщо кол. 5 порожня* |
| 7 | Kontrahent — adres — *лише якщо кол. 5 порожня* |
| 8 | Opis zdarzenia gospodarczego |
| 9 | Przychód — wartość sprzedanych towarów i usług |
| 10 | Przychód — pozostałe przychody (продаж ŚT, **dodatnie różnice kursowe**, відсотки тощо) |
| 11 | Razem przychód (9 + 10) |
| 12 | Zakup towarów handlowych i materiałów wg cen zakupu |
| 13 | Koszty uboczne zakupu (транспорт, страхування в дорозі) |
| 14 | Wydatki — wynagrodzenia w gotówce i w naturze |
| 15 | Wydatki — pozostałe wydatki (оренда, послуги, **amortyzacja**, ZUS pracodawcy, **ujemne różnice kursowe**) |
| 16 | Razem wydatki (14 + 15) |
| 17 | (wolna) — інші події (напр. spis z natury) |
| 18 | Koszty działalności badawczo-rozwojowej (art. 26e) — opis, wartość |
| 19 | Uwagi |

**Правила:**
- Коригування, що зменшують przychód / koszt, — **зі знаком мінус** (§ 6 ust. 2 pkt 2).
- Підсумки кол. 9–16 — помісячно; можна перенесення і наростаючим підсумком з початку року.
- **Spis z natury** на 1.01 (або день початку) і на 31.12 / день ліквідації — вноситься в
  книгу (§ 20).
- **Dochód** (objaśnienia pt 22): `кол. 11 − (spis na początek + кол. 12 + кол. 13 − spis na
  koniec + кол. 16 − wynagrodzenia w naturze ujęte w innych kolumnach)`.
- **Koszty — за датою poniesienia** (дата faktury / dowodu), не оплати (крім metody kasowej).
  Koszty pośrednie — в даті poniesienia; bezpośrednie — у році przychodu (art. 22 ust. 5–6d PIT).
- VAT-платник записує **netto**; zwolniony z VAT — **brutto**.
- Платіж > 15 000 zł поза Białą listą або готівкою (B2B > 15 000 zł) — не koszt.

**Додаткові ewidencje JDG на KPiR:** ewidencja środków trwałych i WNiP (amortyzacja за
Wykazem stawek, ŚT ≤ 10 000 zł — можна відразу в koszty), ewidencja wyposażenia
(> 1 500 zł), ewidencja przebiegu pojazdu (при 100% VAT від авто), rejestry VAT (у JPK_V7),
karty przychodów pracowników.

## 4. Ewidencja przychodów (ryczałt)

Колонки: lp., data wpisu, data uzyskania przychodu, numer dowodu, kwoty przychodu за кожною
ставкою ryczałtu, ogółem przychód, uwagi. Витрати не ведуться (лише ŚT для VAT / продажу).
Ставка залежить від PKWiU послуги — помилка в класифікації = недоплата.

## 5. Як це влаштовано в 2U (`pl/jdg-kpir`)

- **KPiR — однозаписна, 2U — подвійний запис.** KPiR рендериться як **подання (view)**
  реєстру: кожна грошова колонка = рахунок `KPIR-09`, `KPIR-10`, `KPIR-12`, `KPIR-13`,
  `KPIR-14`, `KPIR-15`; книга читає їхні обороти на нормальній стороні (тому коригування
  виходять з мінусом). Кожен рядок книги — проведений документ.
- Реальні рахунки дають залишки, яких KPiR не має: 100 kasa, 130 / 131 bank (PLN / USD за
  історичним курсом), 201-1 / 201-2 / 202-1 rozrachunki, 221-x VAT (лише VAT-платник), 225
  zaliczki PIT, 226 PIT-4, 229 ZUS, 010 / 070 ŚT, **`WL`** — wpłaty / wypłaty prywatne власника
  і витрати, що не є kosztem (напр. zdrowotna на skali), **`ODL-ZUS`** — społeczne ZUS до
  відрахування в PIT-36, **`SPIS-P` / `SPIS-K` проти `TECH`** — spis z natury (кол. 17).
- Профіль питає `vat_payer` (так — netto + VAT на 221-x; ні — brutto, без VAT-рахунків).
- Курс — NBP попереднього робочого дня (автозаповнення ↻); різниці курсові **рахують самі
  операції** (receipt_usd, usd_exchange, usd_expense) → кол. 10 / 15; переоцінки немає.
- Книга: вибір року / кварталу / місяця, lp у межах року, «Suma okresu / Przeniesienie /
  Razem od początku roku», підсумок доходу; старт посеред року — перенесені підсумки старої
  книги (opening), lp продовжується.
- **Не реалізовано:** розрахунок zaliczek і річного PIT-36, JPK_PKPIR, metoda kasowa,
  ewidencja ŚT як друкований реєстр, rejestry VAT / JPK_V7, іноземні податкові
  ідентифікатори контрагентів (кол. 5 з кодом країни).
