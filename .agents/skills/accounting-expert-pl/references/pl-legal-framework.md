# Правова база польського обліку та оподаткування

## 1. Основні акти

| Акт | Що регулює |
|-----|-----------|
| **Ustawa z 29 września 1994 r. o rachunkowości (UoR)** | Хто веде księgi rachunkowe (art. 2), polityka rachunkowości (art. 10), dowody księgowe (art. 20–22), inwentaryzacja (art. 26–27), wycena (art. 28–30), sprawozdanie finansowe (art. 45 і далі), badanie (art. 64), przechowywanie (art. 71–76). Додатки: zał. 1 (jednostki pozostałe), zał. 4 (mikro), zał. 5 (małe). |
| **Krajowe Standardy Rachunkowości (KSR)** | Видає Komitet Standardów Rachunkowości; деталізують UoR (KSR 1 RPP, KSR 2 podatek dochodowy, KSR 4 utrata wartości, KSR 6 rezerwy, KSR 11 ŚT тощо). Якщо UoR і KSR мовчать — можна застосувати MSR / MSSF (art. 10 ust. 3). |
| **MSSF / MSR (IFRS)** | Обов'язкові для консолідованих звітів емітентів; для інших — за рішенням zgromadzenia (art. 45 ust. 1a–1c). |
| **Ustawa o podatku dochodowym od osób prawnych (CIT)**, 15.02.1992 | Податок спółek. Przychody (art. 12), koszty (art. 15), різниці курсові (art. 15a), mały podatnik і 9% (art. 19), estoński CIT (art. 28c–28t). |
| **Ustawa o podatku dochodowym od osób fizycznych (PIT)**, 26.07.1991 | Податок JDG: skala (art. 27), liniowy (art. 30c), курс (art. 11a), різниці курсові (art. 24c), ŚT і амортизація (art. 22a–22o), metoda kasowa (art. 14c). |
| **Ustawa o zryczałtowanym podatku dochodowym**, 20.11.1998 | Ryczałt od przychodów ewidencjonowanych (JDG), karta podatkowa (закрита для нових з 2022). |
| **Ustawa o podatku od towarów i usług (VAT)**, 11.03.2004 | Ставки, obowiązek podatkowy (art. 19a), курс (art. 31a), zwolnienie podmiotowe (art. 113), odwrotne obciążenie, import usług (art. 28b), JPK_V7, KSeF. |
| **Ordynacja podatkowa**, 29.08.1997 | Процедури, przedawnienie (5 років від кінця року, в якому минув термін сплати, art. 70), обов'язок зберігання документів (art. 86). |
| **Ustawa o systemie ubezpieczeń społecznych**, 13.10.1998 | ZUS: внески, бази, терміни. |
| **Ustawa o świadczeniach opieki zdrowotnej**, 27.08.2004 | Składka zdrowotna (для JDG — залежить від форми оподаткування). |
| **Kodeks spółek handlowych (KSH)** | sp. z o.o.: kapitał zakładowy мін. 5 000 zł (art. 154), zgromadzenie wspólników, затвердження звіту, podział zysku, dywidenda. |
| **Rozporządzenie MFiG z 6.09.2025 w sprawie KPiR (Dz.U. 2025 poz. 1299)** | Нова KPiR з 1.01.2026: 19 колонок, колонка номера KSeF (див. `pl-jdg.md`). |

## 2. Органи та реєстри

- **Ministerstwo Finansów (MF)** — законодавство, wzory deklaracji, JPK, KSeF.
- **Krajowa Administracja Skarbowa (KAS)** / **urząd skarbowy (US)** — податки; e-Urząd Skarbowy.
- **ZUS** — соціальне страхування та składka zdrowotna (збирає ZUS для NFZ).
- **NBP** — **kursy średnie walut obcych, Tabela A** (публікується в робочі дні); основа
  для всіх податкових перерахунків.
- **KRS** + **Repozytorium Dokumentów Finansowych (RDF, eKRS)** — sp. z o.o. подає туди
  sprawozdanie finansowe.
- **CEIDG** — реєстр JDG (там же вибір форми оподаткування при реєстрації).
- **GUS** — REGON, статистичні звіти (F-01/I-01, SP).
- Ідентифікатори: **NIP** (податковий, 10 цифр), **REGON**, **KRS**, **PESEL** (фізособа);
  у ЄС — NIP з префіксом `PL` (VAT-UE, VIES).

## 3. Ставки 2026 (перевіряй щороку)

### VAT
| Ставка | Застосування |
|---|---|
| **23%** | основна |
| **8%** | частина харчових, будівництво житла, послуги транспорту, громадське харчування тощо |
| **5%** | базові продукти, книжки, деякі періодичні видання |
| **0%** | WDT (wewnątrzwspólnotowa dostawa towarów), eksport towarów, міжнародний транспорт |
| **zw** | zwolnione (art. 43 — фінансові, медичні, освітні послуги тощо) |
| **np** | nie podlega — напр. послуги B2B іноземцю (art. 28b, місце надання — країна покупця) |
| **oo** | odwrotne obciążenie — внутрішнє (обмежене) та import usług / WNT |

- **Zwolnienie podmiotowe** (art. 113): з 1.01.2026 — **240 000 zł** sprzedaży netto за
  рік (раніше 200 000 zł); для тих, хто починає посеред року — пропорційно. Не для всіх видів
  діяльності (art. 113 ust. 13 — напр. юридичні, консультаційні послуги, деякі товари).
- **MPP (mechanizm podzielonej płatności)** — обов'язковий для faktur > 15 000 zł brutto на
  товари / послуги з załącznika 15; оплата на rachunek VAT.
- **Biała lista podatników VAT** — платіж > 15 000 zł на рахунок не з білого списку → не
  можна віднести до kosztów (CIT art. 15d, PIT art. 22p) + солідарна відповідальність за VAT.

### Податки на дохід
| Податок | Ставка |
|---|---|
| **CIT** | **19%**; **9%** — mały podatnik (sprzedaż brutto з VAT за попередній рік ≤ 2 mln EUR; 2026: 8 517 000 zł) і в році започаткування; 9% лише від доходів не з zysków kapitałowych |
| **Estoński CIT** (ryczałt od dochodów spółek) | податок при розподілі прибутку: **10%** (mały podatnik / start) або **20%**; + PIT від дивіденду з частковим заліком; умови: власники — фізособи, ≥ 3 працівники (або 2 для малих), пасивні доходи ≤ 50% |
| **Dywidenda** | **19%** PIT zryczałtowany, утримує spółka (płatnik) |
| **PIT skala** (JDG) | **12%** до 120 000 zł, **32%** понад; kwota wolna 30 000 zł (kwota zmniejszająca podatek 3 600 zł); можливе спільне розрахування з чоловіком/дружиною |
| **PIT liniowy** (JDG) | **19%**, без kwoty wolnej і без спільного розрахунку |
| **Ryczałt** (JDG) | 2%, 3%, 5,5%, 8,5% (12,5% — найм > 100 000 zł), 10%, **12%** (ІТ / програмування), 14% (напр. частина медичних / інженерних послуг), 15%, 17% — від przychodu, без витрат |
| **Danina solidarnościowa** | 4% від доходу понад 1 000 000 zł (skala / liniowy) |

### Пороги, прив'язані до EUR (2026, у PLN — за курсом NBP на перший робочий день жовтня 2025)
- **2 mln EUR** — mały podatnik (CIT / PIT), ліміт ryczałtu: ≈ **8 517 000 zł**.
- **2,5 mln EUR** — обов'язок ksiąg rachunkowych для фізосіб / спółek osobowych osób
  fizycznych (з 2025, було 2 mln): **10 646 500 zł** на 2026.

> Анонсовано (не чинне право станом на листопад 2026): з 2027 зниження ліміту ryczałtu до
> 250 тис. EUR. Перевіряй перед порадою на 2027 рік.

## 4. Цифрова звітність

- **KSeF** (Krajowy System e-Faktur, faktury ustrukturyzowane FA(3)):
  - **отримання** через KSeF — усі з 1.02.2026;
  - **виставлення**: великі (sprzedaż 2024 > 200 mln zł) — з **1.02.2026**, решта — з
    **1.04.2026**, мікро (sprzedaż ≤ 10 000 zł на місяць) — з **1.01.2027**;
  - 2026 — перехідний період без санкцій; кари (до 100% VAT з фактури / 18,7% brutto для
    faktur без VAT) — з 2027 (є повідомлення про відтермінування — перевіряй);
  - номер KSeF фактури — окрема колонка KPiR (кол. 3) і поле в документі.
- **JPK_V7M / JPK_V7K** — VAT-декларація + ewidencja: щомісяця (або квартально для małych
  podatników) до **25-го** числа наступного місяця.
- **JPK_CIT** (JPK_KR_PD + JPK_ST_KR) — книги CIT-платників щорічно: великі — з 2025,
  решта CIT-платників, що ведуть księgi електронно, — з 2026; **PIT-платники** (JPK_PKPIR,
  JPK_EWP, JPK_KR_PD) — з 2027. *Перевіряй — терміни переносились.*
- **e-Sprawozdania** — фінзвіт у структурі XML (схеми MF) з електронним підписом.

## 5. Загальні принципи (UoR art. 4–7)

1. **Memoriał** (нарахування) і **współmierność** przychodów i kosztów.
2. **Kontynuacja działalności** (going concern), **ciągłość** (bilans zamknięcia = bilans
   otwarcia наступного року, art. 5).
3. **Ostrożna wycena** (обачність), **istotność** (суттєвість), **wyższość treści nad formą**.
4. **Polityka rachunkowości** (art. 10) — письмове рішення kierownika jednostki (zarząd):
   рік обліковий, методи wyceny і визначення wyniku (wariant porównawczy / kalkulacyjny),
   спосіб ведення ksiąg (ZPK, перелік ksiąg, system informatyczny), система захисту даних.
   Спрощення для małych jednostek — якщо не впливають суттєво (art. 4 ust. 4).
5. **Dowód księgowy** (art. 21): сторони, опис, кількість/вартість, дата операції та
   виставлення, підпис; запис — у звітному періоді, до якого операція належить.
6. **Księgi**: dziennik, księga główna, księgi pomocnicze, zestawienia obrotów i sald,
   inwentarz (art. 13). Електронні księgi — дозволені, вимоги art. 13 ust. 5 і art. 71–72.
7. **Przechowywanie** (art. 74): затверджені sprawozdania — **постійно**; księgi та dowody —
   **5 років** від початку року, наступного за роком закінчення obrachunkowego; податково —
   до przedawnienia (Ordynacja art. 70, 86).

## 6. Відповідальність

- **Kierownik jednostki** (zarząd sp. z o.o.) відповідає за облік (art. 4a UoR) навіть при
  аутсорсингу до biura rachunkowego.
- **Kodeks karny skarbowy (KKS)** — за податкові порушення; UoR art. 77 — кримінальна
  відповідальність за неведення ksiąg / нескладання звіту.
