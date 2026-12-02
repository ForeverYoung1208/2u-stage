# Основи польського обліку — огляд (sp. z o.o. та JDG)

> Довідник скіла `accounting-expert-pl`. Мова — українська, терміни — польські (як їх
> вживає польський księgowy). Стан на листопад 2026. Ставки, ліміти й терміни змінюються
> щороку — перед застосуванням до конкретного року перевіряй.

| Файл | Що містить |
|------|------------|
| [`pl-legal-framework.md`](./pl-legal-framework.md) | Ustawa o rachunkowości, KSR, податкові закони, органи, ставки VAT / CIT / PIT 2026, KSeF, JPK, Biała lista, MPP |
| [`pl-chart-of-accounts.md`](./pl-chart-of-accounts.md) | Zakładowy plan kont (ZPK): зразковий план zespoły 0–9, warianty RZiS, відповідність профілю 2U `pl/sp-zoo` |
| [`pl-typical-operations.md`](./pl-typical-operations.md) | Типові записи Wn / Ma для sp. z o.o.: заснування, закупівля, продаж, VAT, ŚT, wynagrodzenia, wynik, dywidenda |
| [`pl-multicurrency.md`](./pl-multicurrency.md) | Kursy NBP, art. 30 UoR, wycena bilansowa, різниці курсові: облікові vs податкові (CIT art. 15a / PIT art. 24c), VAT art. 31a |
| [`pl-period-closing.md`](./pl-period-closing.md) | Місяць (VAT, ZUS, zaliczki), рік: inwentaryzacja, zamknięcie ksiąg, терміни sprawozdania, CIT-8 / PIT |
| [`pl-reporting.md`](./pl-reporting.md) | Sprawozdanie finansowe (jednostki mikro / małe / pozostałe), e-Sprawozdania, KRS, декларації |
| [`pl-jdg.md`](./pl-jdg.md) | JDG: форми оподаткування, KPiR (19 колонок, Dz.U. 2025 poz. 1299), ewidencja przychodów, ZUS і składka zdrowotna 2026 |

## Дві форми, два світи обліку

| | **sp. z o.o.** (spółka z ograniczoną odpowiedzialnością, ≈ ТОВ) | **JDG** (jednoosobowa działalność gospodarcza, ≈ ФОП) |
|---|---|---|
| Реєстр | KRS (Krajowy Rejestr Sądowy) | CEIDG |
| Облік | **pełna księgowość** — księgi rachunkowe за UoR, подвійний запис (Wn / Ma) завжди | **uproszczona**: KPiR (skala / liniowy) або ewidencja przychodów (ryczałt); księgi rachunkowe — лише з порогу 2,5 mln EUR przychodów netto (2026: 10 646 500 zł) або добровільно |
| Податок на дохід | CIT 19% або 9% (mały podatnik / start); або estoński CIT | PIT: skala 12/32%, liniowy 19%, ryczałt 2–17% |
| Соцвнески власника | — (wspólnik не платить ZUS як wspólnik; jedyny wspólnik — платить ZUS як особа, що веде діяльність) | ZUS społeczny + składka zdrowotna |
| Фінзвітність | sprawozdanie finansowe щороку, до KRS (RDF) | немає (лише декларації PIT, VAT, ZUS) |
| Розподіл прибутку | dywidenda (19% PIT zryczałtowany) | весь дохід — дохід власника |

## Ключові ідеї за 30 секунд

1. **Księgi rachunkowe = подвійний запис у PLN, польською мовою** (art. 9 UoR). Кожна операція
   має dowód księgowy; запис у dzienniku і на kontach księgi głównej + pomocniczych.
2. **Обов'язкового плану рахунків немає.** Кожна jednostka приймає свій *zakładowy plan kont*
   у polityce rachunkowości (art. 10 UoR). Зразковий план (zespoły 0–9) — загальноприйнята
   практика, номери можуть відрізнятися.
3. **Податковий облік ≠ бухгалтерський.** Przychody i koszty podatkowe рахуються за
   ustawą o CIT / PIT; різниці (różnice przejściowe / trwałe) ведуться окремо.
4. **Курс — середній курс NBP з останнього робочого дня перед подією** (податки: PIT art. 11a,
   CIT art. 15a, VAT art. 31a). Бухгалтерія (art. 30 UoR) дозволяє фактичний курс банку для
   купівлі / продажу валюти та платежів.
5. **JDG на KPiR — однозаписний облік.** У 2U KPiR є *поданням* (view) подвійного реєстру:
   кожна колонка KPiR = рахунок, книга читає їхні обороти. Валютні залишки JDG не
   переоцінюються — податково визнаються лише zrealizowane różnice kursowe (art. 24c PIT).
6. **Цифровізація:** KSeF (e-faktury) обов'язковий з 2026; JPK_V7 щомісяця; JPK_CIT /
   JPK_PKPIR — поетапно.
