# Типові записи (Wn / Ma) — sp. z o.o. на pełnej księgowości

Формат: `Wn X / Ma Y`. Номери — за зразковим планом (`pl-chart-of-accounts.md`); у дужках —
коди профілю 2U `pl/sp-zoo`, де вони відрізняються. Варіант: tylko zespół 4, VAT-платник.

## 1. Заснування spółki

| Операція | Wn | Ma |
|---|---|---|
| Зареєстровано kapitał zakładowy (umowa spółki) | 246 Rozrachunki z udziałowcami z tytułu wkładów (2U: 240) | 800 Kapitał zakładowy |
| Wspólnik вніс гроші | 130 | 246 (240) |
| Aport (wkład niepieniężny), напр. автомобіль | 010 | 246 (240) |
| Koszty założenia (notariusz, PCC 0,5%, KRS) | 403 / 402 | 130 / 202 |

PCC (podatek od czynności cywilnoprawnych) від umowy spółki — 0,5% від kapitału zakładowego.

## 2. Закупівля (VAT-платник)

| Операція | Wn | Ma |
|---|---|---|
| Faktura за послуги: netto | 402 Usługi obce (або інший 40x) | 202 (202-1) brutto |
| VAT naliczony до odliczenia | 221 VAT naliczony (221-2) | 202 (202-1) |
| Оплата постачальнику | 202 (202-1) | 130 |
| Оплата в MPP: частина VAT — з rachunku VAT | 202 | 135 |
| Закупівля towarów (облік за цінами закупу) | 330 netto + 221 VAT | 202 brutto |
| VAT, що не підлягає відрахуванню (напр. 50% від авто osobowego в змішаному використанні) | 40x (koszt) | 202 |
| Передплата постачальнику (zaliczka) | 202 (або 240) | 130 |

**Import usług (art. 28b, odwrotne obciążenie)** — постачальник з-за кордону:
| Операція | Wn | Ma |
|---|---|---|
| Послуга netto (за курсом NBP з дня перед obowiązkiem podatkowym) | 402 | 202-2 |
| VAT należny самонарахований | 221 naliczony (221-2) | 222 należny (221-1) |
Нетто-ефект на VAT = 0, якщо право на повне відрахування.

**WNT (nabycie wewnątrzwspólnotowe towarów)** — аналогічно: Wn 330 / Ma 202-2 + VAT należny і naliczony.

## 3. Продаж

| Операція | Wn | Ma |
|---|---|---|
| Faktura за послуги: brutto | 201 (201-1) | 700 netto |
| VAT należny | 201 (201-1) | 222 VAT należny (221-1) |
| Оплата від покупця | 130 | 201 (201-1) |
| Продаж towarów: przychód | 201 | 730 netto + 222 VAT |
| Собівартість проданих towarów | 731 | 330 |
| Faktura korygująca зменшує продаж | 201 (червоним / сторно) | 700 / 222 (сторно) |
| Zaliczka від покупця (faktura zaliczkowa) | 130 | 201 (saldo Ma = отриманий аванс) |
| VAT należny від zaliczki | 201 | 222 (221-1) |

**Eksport usług B2B (art. 28b, NP — nie podlega VAT w PL):** Wn 201-2 / Ma 700, без VAT; у
JPK_V7 — у полі «poza terytorium kraju». Курс — NBP з робочого дня перед датою przychodu.

**WDT (0%)**: Wn 201-2 / Ma 730, VAT 0% за умови VIES і документів вивозу.

## 4. Розрахунок VAT за місяць

| Операція | Wn | Ma |
|---|---|---|
| Перенесення VAT należny на розрахунок | 222 (221-1) | 225 Rozliczenie VAT z US (221-3) |
| Перенесення VAT naliczony | 225 (221-3) | 221 (221-2) |
| Сплата різниці до US (до 25-го) | 225 (221-3) | 130 / 135 |
| Nadwyżka naliczonego — до повернення або перенесення | залишається на 225 (221-3) Wn |

## 5. Środki trwałe

| Операція | Wn | Ma |
|---|---|---|
| Закупівля (інвестиція, якщо потрібен монтаж) | 080 netto + 221 VAT | 202 |
| Przyjęcie do używania (dokument OT) | 010 | 080 (або прямо 202) |
| Amortyzacja щомісяця (wariant porównawczy) | 400 | 070 |
| Likwidacja (dokument LT): списання umorzenia | 070 | 010 |
| Likwidacja: нeзамортизована частина | 761 | 010 |
| Продаж ŚT: przychód | 201 | 760 + 222 VAT |
| Продаж ŚT: wartość netto | 761 + 070 | 010 |

- Податкові пороги: **≤ 10 000 zł netto** — можна одразу в koszty (ewidencja wyposażenia
  понад 1 500 zł для JDG за правилами PIT); понад — ŚT з amortyzacją за Wykazem stawek
  (KŚT). Jednorazowa amortyzacja de minimis (mały podatnik, start) — до 50 000 EUR на рік.
- Бухгалтерські правила (art. 28, 32 UoR) можуть відрізнятися від податкових → różnice
  przejściowe (KSR 2).

## 6. Wynagrodzenia (umowa o pracę)

| Операція | Wn | Ma |
|---|---|---|
| Lista płac: brutto | 404 | 230 |
| ZUS pracownika (13,71%: emerytalne 9,76 + rentowe 1,5 + chorobowe 2,45) | 230 | 229 |
| Składka zdrowotna 9% (від brutto − ZUS pracownika) | 230 | 229 |
| Zaliczka PIT (12% з kosztami 250 zł і kwotą zmniejszającą 300 zł/міс. за PIT-2) | 230 | 223 (2U: окремий 22x) |
| ZUS pracodawcy (emerytalne 9,76 + rentowe 6,5 + wypadkowe 0,67–3,33 (типово 1,67) + FP 2,45 + FGŚP 0,10) | 405 | 229 |
| PPK (якщо є): pracodawca 1,5% | 405 | 231 / 240 |
| Виплата netto | 230 | 130 |
| Сплата ZUS (до 20-го) | 229 | 130 |
| Сплата PIT-4 (до 20-го) | 223 | 130 |

Річні: PIT-11 працівникам і PIT-4R до 31 січня. Umowa zlecenie / o dzieło — інші ставки ZUS
і PIT (koszty 20% / 50%).

## 7. Касові та інші

| Операція | Wn | Ma |
|---|---|---|
| Готівка з банку в касу | 100 (через 139) | 130 |
| Здача готівки в банк | 130 (через 139) | 100 |
| Банківська комісія | 402 (або 751) | 130 |
| Позика від wspólnika | 130 | 249 / 240 |
| Odsetki від кредиту | 751 | 134 / 130 |
| Rozliczenie międzyokresowe (страховка на рік) | 640 | 130 → щомісяця Wn 409 / Ma 640 |

## 8. Закриття року → wynik finansowy

| Операція | Wn | Ma |
|---|---|---|
| Przeniesienie przychodów | 700, 730, 750, 760 | 860 |
| Przeniesienie kosztów (wariant porównawczy) | 860 | 400–409, 731, 751, 761 |
| (зі зміною stanu produktów — коригування через 490 / 600) | | |
| CIT за рік (донарахування понад zaliczki) | 870 | 222 (CIT) |
| Перенесення CIT на wynik | 860 | 870 |
| Відстрочений податок (KSR 2): rezerwa / aktywo | 870 / 640 | 840 / 870 |

Після цього **saldo Ma 860 = zysk netto**, saldo Wn = strata.

## 9. Podział zysku (після затвердження zgromadzeniem wspólników)

| Операція | Wn | Ma |
|---|---|---|
| Наступного року: перенесення wyniku | 860 | 820 |
| Відрахування на kapitał zapasowy (для sp. z o.o. не обов'язкове, за umową) | 820 | 810 |
| Dywidenda нарахована | 820 | 245 Rozrachunki z udziałowcami (2U: 240) |
| Утримано 19% PIT від dywidendy (płatnik — spółka) | 245 | 220 / 223 |
| Виплата dywidendy netto | 245 | 130 |
| Strata: покриття з kapitału zapasowego | 810 | 820 |

PIT від dywidendy сплачується до 20-го числа наступного місяця, річний PIT-8AR. Для
**estońskiego CIT** податок (10/20%) нараховується при розподілі: Wn 870 (або 820) / Ma 222.
