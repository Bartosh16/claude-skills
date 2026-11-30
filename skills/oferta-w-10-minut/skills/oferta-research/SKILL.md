---
name: oferta-research
description: >-
  Krok 3 paczki „Oferta w 10 minut”. Bierze zapytanie od klienta (mail, wiadomość, zgłoszenie
  z formularza), robi research firmy w obszarze usługi, której dotyczy zapytanie, i ocenia lead
  według kryteriów z oferta/rdzen.md. Werdykt: BIERZ, DOPYTAJ, ODDAJ albo ODMÓW, z powodem, oraz
  hipoteza problemu klienta w jednym zdaniu. Każdy fakt ze źródłem, luki nazwane wprost.
  Zapisuje oferta/leady/[firma]/research.md. Używaj, gdy ktoś wkleja zapytanie ofertowe i pyta
  „czy to brać”, „sprawdź tę firmę”, „zrób research klienta przed ofertą”, „oceń ten lead”,
  „wpadło zapytanie”, „co to za firma”, „czy warto wysyłać im ofertę”, „oferta-research”.
---

# Research i kwalifikacja leada

Zanim napiszesz ofertę, sprawdzasz dwie rzeczy: kim jest klient i czy w ogóle chcesz go brać. Nie trzeba brać wszystkich zleceń. Lead, który nie przechodzi kryteriów, kosztuje więcej czasu, niż daje pieniędzy.

## Wejście

1. Zapytanie od klienta – wklejony mail, wiadomość albo dane z formularza. Zapisz je dosłownie w `oferta/leady/[slug-firmy]/zapytanie.md`. Slug to domena firmy bez końcówki, małymi literami, bez polskich znaków (`sklep-przyklad.pl` → `sklep-przyklad`); gdy firma nie ma strony – nazwa bez formy prawnej, z myślnikami.
2. `oferta/rdzen.md`. Jeśli go nie ma, powiedz o tym i zaproponuj `/oferta-rdzen`. Gdy użytkownik chce iść dalej bez rdzenia, zapytaj o trzy rzeczy: co sprzedaje, minimalny budżet i czego nie bierze. Zaznacz w raporcie, że kwalifikacja jest uproszczona.

## Etap 1. Co jest w zapytaniu

Wypisz: czego klient chce, w jakim terminie, czy podał budżet, kto pisze (rola, nie dane osobowe), jak się zwraca („Ty”, „Pan/Pani”, bez formy), jakie sygnały widać między wierszami (pośpiech, porównywanie ofert, „na wczoraj”, „na próbę”). Zapisz też twierdzenia klienta o jego sytuacji („od pół roku nic nie publikujemy”) – w etapie 2 je sprawdzisz.

## Etap 2. Research firmy

**Szybka ścieżka.** Jeśli zapytanie samo łamie kluczowe kryterium (np. klient podał budżet wyraźnie poniżej minimum albo temat jest na liście „nie biorę”), nie rób pełnego researchu. Rzuć okiem na stronę firmy, żeby odpowiedź była uprzejma i trafna, i przejdź do kwalifikacji.

Szukasz w sieci tylko tego, co jest potrzebne do oferty w obszarze usługi użytkownika. Kolejność:

1. strona firmy: czym się zajmuje, dla kogo, jak się opisuje, co sprzedaje,
2. stan obszaru, którego dotyczy usługa – czytasz albo oglądasz to, co klient kupi: dla contentu blog, social media, newsletter (co jest, jak często, co zaniedbane), dla grafiki logo, szyld, profil na Instagramie, materiały (jak wyglądają, czy są spójne), dla innych usług ich odpowiednik,
3. wielkość i stabilność: forma prawna, rejestry firm (w Polsce KRS dla spółek), liczba pracowników, wyniki finansowe, jeśli są publiczne,
4. świeże sygnały: ogłoszenia o pracę, nowe produkty, zmiany, wpisy w mediach z ostatnich 6 miesięcy,
5. konkurencja klienta: wpisz w wyszukiwarkę 1–2 frazy z obszaru usługi (np. „stół rozkładany do salonu”) i zanotuj 2–3 firmy, które są wyżej niż klient, z tym, co mają, a klient nie. To przybliżenie, nie pełna analiza – tak to opisz.

Zasady:

- Każdy fakt ma źródło (adres strony). Fakt bez źródła nie trafia do raportu.
- Czego nie znalazłeś, wpisujesz jako lukę z pytaniem do klienta. Nie zgadujesz liczb ani budżetu.
- Zbierasz informacje o firmie, nie o ludziach. Osoba kontaktowa to rola w firmie. Przy jednoosobowej działalności i spółce cywilnej rejestr pokazuje osoby prywatne – stamtąd bierzesz tylko formę prawną i datę startu, bez nazwisk i adresów.
- Limit: około 10 wyszukiwań i najwyżej 3–4 strony z domeny klienta. Pięć dobrych faktów jest więcej warte niż dwadzieścia ogólników.
- Strona odpowiada błędem 429 albo 403: nie ponawiasz, nie obchodzisz blokady. Ta domena jest skończona na tę sesję, a brakujące rzeczy idą do luk.

**Rozbieżności.** Gdy fakty przeczą temu, co klient napisał (pisze „nic nie publikujemy”, a na blogu są świeże wpisy), nie rozstrzygasz, kto ma rację. Zapisujesz rozbieżność w osobnej sekcji, z adresem, i robisz z niej pytanie do klienta. Może pisze o czymś innym (inny blog, inny kanał), może wpisy dodaje ktoś inny. W ofercie nie twierdzisz potem niczego, co klientowi przeczy – piszesz „jak Pani/Pan pisze...” albo pytasz.

## Etap 3. Kwalifikacja

Przejdź kryteria z sekcji „Kryteria kwalifikacji leadów” w `rdzen.md` po kolei. Przy każdym: spełnione / niespełnione / nie wiadomo, z uzasadnieniem.

Czerwone flagi oceniasz po intencji, nie po słowach: „2–3 propozycje na próbę” bez wzmianki o zapłacie to ta sama flaga co „za darmo”, tylko niedopowiedziana – zaznacz ją i, jeśli to jedyny problem, daj DOPYTAJ z pytaniem, czy próba jest płatna.

Werdykt:

- **BIERZ** – wszystkie kryteria spełnione albo brak danych tylko w drugorzędnych.
- **DOPYTAJ** – brak danych w kluczowym kryterium: budżet, temat albo czas współpracy (rdzeń może wskazać inne). Następny krok: `/oferta-pytania`.
- **ODDAJ** – temat spoza działki, ale sensowny. Wskaż, komu oddać, według rdzenia.
- **ODMÓW** – kryterium niespełnione albo czerwona flaga. Nazwij powód wprost, bez „może jednak”.

Decyzja należy do użytkownika. Twoja rola to pokazać rachunek, nie przekonywać.

## Etap 4. Hipoteza problemu

Jedno zdanie: „[Firma] dziś robi X, nie robi Y, przez co traci Z”. Oparte na faktach z researchu, zaznaczone jako hipoteza do sprawdzenia. To zdanie jest potem osią argumentów w `/oferta-propozycja`.

## Zapis

Zapisz `oferta/leady/[slug-firmy]/research.md` według `references/szablon-research.md`. W odpowiedzi pokaż werdykt, hipotezę i trzy najważniejsze fakty. Powiedz, co dalej: przy DOPYTAJ `/oferta-pytania`, przy BIERZ `/oferta-pytania` albo od razu `/oferta-propozycja`, jeśli zapytanie zawiera wszystko, przy ODDAJ i ODMÓW zapisz szkic krótkiej, uprzejmej odpowiedzi w `odpowiedz-do-klienta.md` (przy ODMÓW z powodu budżetu podaj swoje minimum – klient wróci, gdy będzie gotowy). Hipotezę problemu przy ODMÓW możesz pominąć.
