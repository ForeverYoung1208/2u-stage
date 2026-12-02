# Звітність: sprawozdanie finansowe та декларації

## 1. Sprawozdanie finansowe (art. 45 UoR) — sp. z o.o.

Склад:
| Частина | Хто складає |
|---|---|
| **Bilans** | усі |
| **Rachunek zysków i strat (RZiS)** — wariant porównawczy або kalkulacyjny | усі |
| **Informacja dodatkowa** (wprowadzenie + dodatkowe informacje i objaśnienia) | усі (мікро — скорочена) |
| **Rachunek przepływów pieniężnych** (cash flow) | лише jednostki, що підлягають badaniu (art. 64) |
| **Zestawienie zmian w kapitale własnym** | лише jednostki, що підлягають badaniu |
| **Sprawozdanie z działalności** (zarząd) | обов'язкове; мікро / małe можуть не складати, якщо дані наведено в informacji dodatkowej (+ інформація про власні udziały) |

Формат — **XML за схемою MF** (e-Sprawozdania), підписи всіх членів zarządu та особи, якій
доручено ведення ksiąg (kwalifikowany podpis / profil zaufany / podpis osobisty).

## 2. Спрощені рівні

| Рівень | Норма | Умова (не перевищено 2 з 3 у попередньому році) | Форма |
|---|---|---|---|
| **Jednostka mikro** | art. 3 ust. 1a | сума aktywów ~1,5 mln zł; przychody netto ~3 mln zł; зайнятість 10 | **załącznik 4** — дуже стислий bilans і RZiS, інформація dodatkowa як додаткові дані під балансом |
| **Jednostka mała** | art. 3 ust. 1c | сума aktywów ~25,5 mln zł; przychody netto ~51 mln zł; зайнятість 50 | **załącznik 5** |
| **Pozostałe** | | понад | **załącznik 1** (повна форма) |

Рішення про застосування спрощень приймає zgromadzenie wspólników / kierownik (не може
застосувати мікро, якщо спółka — fundacja, емітент тощо). *Пороги в PLN — перевіряй (ЄС
директивою 2023/2775 підвищено ~25%, імплементація в PL — окремою нормалізацією).*

**Структура балансу (zał. 1, скорочено):**
- **Aktywa:** A. Aktywa trwałe (WNiP, rzeczowe aktywa trwałe, należności długoterminowe,
  inwestycje długoterminowe, RMK długoterminowe); B. Aktywa obrotowe (zapasy, należności
  krótkoterminowe, inwestycje krótkoterminowe — w tym środki pieniężne, RMK); C. Należne wpłaty
  na kapitał; D. Udziały własne.
- **Pasywa:** A. Kapitał własny (zakładowy, zapasowy, z aktualizacji wyceny, zysk/strata z lat
  ubiegłych, zysk/strata netto, odpisy z zysku netto w ciągu roku); B. Zobowiązania i rezerwy
  (rezerwy, zobowiązania długoterminowe, krótkoterminowe, RMK).

**RZiS porównawczy (скорочено):** A. Przychody netto ze sprzedaży → B. Koszty działalności
operacyjnej (amortyzacja, materiały i energia, usługi obce, podatki i opłaty, wynagrodzenia,
ubezpieczenia społeczne, pozostałe, wartość sprzedanych towarów) → C. Zysk ze sprzedaży →
D/E. Pozostałe przychody / koszty operacyjne → F. Zysk z działalności operacyjnej → G/H.
Przychody / koszty finansowe → I. Zysk brutto → J. Podatek dochodowy → K. Pozostałe
obowiązkowe zmniejszenia → L. Zysk netto.

Відповідність рахункам: A ← 700/730; B ← 400–409 + 731; D/E ← 760/761; G/H ← 750/751;
J ← 870; L = saldo 860.

## 3. Податкові декларації та звіти

| Декларація | Хто | Термін |
|---|---|---|
| **CIT-8** (+ CIT-8/O, CIT/TP) | sp. z o.o. | до кінця 3-го місяця після року (31.03) |
| **CIT-8E** | sp. z o.o. на estońskim CIT | до кінця 3-го місяця |
| **PIT-36 / PIT-36L / PIT-28** | JDG (skala / liniowy / ryczałt) | 30.04 |
| **PIT-4R, PIT-11** | роботодавець | 31.01 |
| **PIT-8AR** | płatnik від dywidend і т.п. | 31.01 |
| **JPK_V7M / V7K** | платники VAT | 25-те число |
| **VAT-UE** | при WDT / WNT / послугах ЄС | 25-те число |
| **ZUS DRA, RCA, RSA** | płatnicy składek | 20-те число |
| **IFT-2R** | płatnik — виплати нерезидентам | кінець 3-го місяця |
| **JPK_CIT / JPK_PKPIR** | поетапно (див. `pl-legal-framework.md` §4) | разом із декларацією |
| **GUS** (F-01/I-01, SP тощо) | за обов'язком від GUS | різні |

## 4. Що це означає для 2U

1. **Bilans і RZiS** — подання (view) над реєстром: сальдо рахунків, згруповані у статті
   форми. 2U має «Баланс компанії» і картки рахунків, але **не має формалізованих форм
   zał. 1/4/5** і генерації XML e-Sprawozdania.
2. **KPiR** для JDG — вже реалізована як книга профілю `pl/jdg-kpir` (див. `pl-jdg.md`).
3. Декларації (CIT-8, PIT-36, JPK) — **поза поточним обсягом**; можуть стати extension'ами.
