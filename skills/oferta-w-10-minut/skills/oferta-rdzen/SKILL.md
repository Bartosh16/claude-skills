---
name: oferta-rdzen
description: >-
  Krok 1 paczki „Oferta w 10 minut”. Prowadzi wywiad, z którego wychodzi rdzeń oferty usługowej:
  jeden segment klienta wybrany po rentowności i po tym, co lubisz robić, a do tego co robisz, dla kogo,
  za ile, w jakim czasie i z jaką gwarancją dowiezienia. Dokłada test nieporównywalności (mix
  doświadczeń, którego konkurent nie powie o sobie uczciwie) i kryteria kwalifikacji leadów dla
  kolejnych skilli. Zapisuje oferta/rdzen.md. Używaj, gdy ktoś mówi „ustaw mi ofertę”, „co właściwie
  sprzedaję”, „mam za dużo pakietów i cen”, „każdemu klientowi wyceniam inaczej”, „zbuduj rdzeń oferty”,
  „czym moja oferta różni się od konkurencji”, „oferta-rdzen”, albo gdy /oferta-research lub
  /oferta-propozycja nie znajdują pliku oferta/rdzen.md. Robisz to raz, potem tylko aktualizujesz.
---

# Rdzeń oferty

Rdzeń to jedna strona, z której potem powstaje każda oferta dla konkretnego klienta. Bez niego Claude zgaduje, co sprzedajesz i za ile, a każda wycena wychodzi inna. Z nim oferta dla nowego leada to kwestia minut, bo zmienia się tylko dopasowanie, nie fundament.

## Jak prowadzisz rozmowę

- Jedno pytanie naraz. Czekasz na odpowiedź, zanim zadasz następne.
- Podważasz ogólniki. „Robię content dla firm” to opis kategorii, nie oferta. Dopytujesz: dla jakich firm, jaki content, ile to kosztuje klienta, ile zajmuje Tobie.
- Jeśli w folderze projektu jest już `oferta/rdzen.md`, czytasz go najpierw i pytasz, co się zmieniło. Nie przechodzisz wywiadu od zera.
- Jeśli użytkownik ma cennik, stronę z ofertą albo stare oferty, prosisz o nie na starcie. Pytasz tylko o to, czego w nich nie ma.

## Etap 1. Co dziś sprzedajesz

Zbierz listę usług, które użytkownik faktycznie sprzedał w ostatnich 12 miesiącach. Dla każdej:

- dla kogo (branża, wielkość firmy, kto zamawiał),
- ile klient zapłacił,
- ile godzin to zajęło, **razem z obsługą**: maile, poprawki, spotkania, faktury,
- czy chciałby to robić dalej (tak / obojętnie / nie).

Policz stawkę efektywną: cena podzielona przez wszystkie godziny. To liczba, która zwykle otwiera oczy, bo „najlepiej płatne” zlecenie po doliczeniu obsługi bywa najgorsze. Brakuje godzin albo obsługi: dopytaj raz, a jeśli użytkownik nie wie, wpisz szacunek i oznacz go „(szacunek)”.

## Etap 2. Wybór segmentu

Pokaż tabelę segmentów (usługa × typ klienta) ze stawką efektywną, popytem (ilu klientów było, czy łatwo o kolejnych), powtarzalnością (jednorazowo / stała współpraca) i oceną „lubię”. Zaproponuj jeden segment, maksymalnie dwa, i powiedz wprost, dlaczego reszta odpada.

Jak rozstrzygasz:

- „Nie lubię” to weto. Segment, którego użytkownik nie lubi, odpada nawet przy dobrej stawce.
- Jeden klient to sygnał, nie segment. Segment ma popyt, czyli da się w nim znaleźć kolejnych klientów.
- Niska stawka w lubianym segmencie z dużym popytem to problem ceny i pakowania, nie segmentu. Wtedy segment zostaje, a w etapie 3 naprawiasz cenę (np. abonament zamiast ceny za sztukę).

Zasada: robienie wszystkiego dla wszystkich to droga donikąd. Każdy dodatkowy segment to osobny cennik, osobne argumenty i osobny język, czyli więcej czasu na każdą ofertę. Jeśli użytkownik upiera się przy pięciu segmentach, zapisz to i nazwij koszt: każda oferta będzie pisana od zera.

## Etap 3. Pięć elementów rdzenia

Dla wybranego segmentu ustal:

1. **Co robisz** – rezultat, który klient dostaje, nie lista czynności. „Artykuły, które ściągają ruch z Google na strony produktowe”, nie „piszę teksty SEO”.
2. **Dla kogo** – jeden opis klienta, po którym da się powiedzieć „to nie do mnie”.
3. **Za ile** – maksymalnie trzy warianty. Przy każdym pytasz osobno: co zawiera i ile kosztuje. Kwota albo widełki, nie „wycena indywidualna” (to też wariant, ale ostatni, z ceną „od”). Możesz zaproponować warianty i ceny z danych z etapu 1, ale do pliku trafiają dopiero po akceptacji użytkownika – kolejne skille biorą ceny tylko stąd.
   **Kontrola spójności:** zapytaj teraz o minimalny budżet od jednego klienta (trafi też do kryteriów w etapie 5). Każdy wariant musi być co najmniej mu równy (w tej samej walucie i tak samo netto albo brutto jak ceny). Sprawdź też ceny historyczne z etapu 1: jeśli większość dotychczasowych zleceń w wybranym segmencie leży poniżej minimum, to sygnał, że minimum albo cena wymaga decyzji. Jeśli typowe zamówienie (np. 4 teksty po 400 zł = 1600 zł) wypada poniżej minimum (np. 2000 zł miesięcznie), nazwij konflikt na głos i rozwiąż go z użytkownikiem: wyższa cena, większy pakiet albo niższe minimum. Gdy użytkownik nie chce teraz rozstrzygać, zapisz w rdzeniu „KONFLIKT, NIEROZWIĄZANY” z tymi trzema opcjami – `/oferta-propozycja` zatrzyma się na nim przed wyceną.
4. **W jakim czasie** – kiedy klient widzi pierwszy efekt i jak długo zwykle trwa współpraca. Minimalny czas współpracy wpisujesz tylko w kryteriach (etap 5), żeby nie było dwóch różnych liczb.
5. **Gwarancja dowiezienia** – co konkretnie się dzieje, jeśli nie dowieziesz. „Satysfakcja gwarantowana” nie jest gwarancją. Gwarancja to np. „jeśli tekst nie przejdzie akceptacji po dwóch rundach poprawek, klient nie płaci za ten tekst”, „termin albo 10% rabatu za każdy tydzień opóźnienia”. Gwarancja nie obiecuje wyniku, na który użytkownik nie ma wpływu (pozycje w Google, sprzedaż klienta). Zapisuj ją bezosobowo albo w trzeciej osobie („klient nie płaci”), żeby dało się ją wstawić do oferty na „Ty” i na „Państwo”. Przy ryczałcie miesięcznym gwarancja musi dać się policzyć, np. „nie płaci za ten tekst, czyli 1/4 kwoty miesięcznej”.

## Etap 4. Test nieporównywalności

Ofertę, którą da się porównać jeden do jednego z dziesięcioma innymi, klient porównuje ceną. Celem jest oferta jak wymagania przetargowe ustawione pod jeden model auta: spełnia je tylko jedna osoba.

1. Wypisz z użytkownikiem jego doświadczenia, kompetencje i fakty z życiorysu, które dotyczą tego segmentu. Także te „nie na temat” (poprzednia praca w branży klienta, pisanie prozy, prowadzenie kanału). Celuj w co najmniej 6 pozycji; jeśli użytkownik ma mniej, pracuj na tym, co jest, i niczego nie dopisuj.
2. Przy każdej oceń: ile osób na rynku też to ma (wiele / kilka / mało).
3. Złóż mix 3–5 pozycji, który razem ma prawdopodobnie tylko ten użytkownik.
4. **Test podstawienia:** wstaw konkurenta w zdanie z wyróżnikiem – konkretną firmę, jeśli użytkownik jakąś zna, albo typowego przedstawiciela („przeciętny copywriter SEO”, „agencja contentowa z pierwszej strony Google”). Jeśli zdanie nadal jest prawdziwe, to nie wyróżnik, tylko opis kategorii. Poprawiaj, aż test przejdzie.

Nie dopisuj użytkownikowi doświadczeń, których nie podał. Wyróżnik zbudowany na fikcji rozsypie się na pierwszej rozmowie.

## Etap 5. Kryteria kwalifikacji

Ustal, po czym użytkownik pozna lead, którego nie chce. Te kryteria czyta potem `/oferta-research`.

- minimalny budżet (miesięcznie albo za projekt),
- minimalny czas współpracy albo „jednorazówki tak/nie”,
- branże i tematy, których nie bierze,
- czerwone flagi (np. „zobaczymy, ile wyjdzie”, praca bez umowy, prośba o darmową próbkę),
- komu oddaje leady spoza działki (jeśli ma takie osoby) – wystarczy rola, np. „znajomy grafik”.

Kluczowe kryteria to budżet, temat i czas współpracy. Brak danych w którymś z nich oznacza w researchu werdykt DOPYTAJ. Pozostałe są drugorzędne.

## Etap 6. Dane do każdej oferty

Na koniec zbierz to, czego potrzebuje dokument oferty, żeby nie zostawały w nim dziury:

- imię i nazwisko (albo nazwa firmy) i kontakt, który ma być w ofercie,
- jak użytkownik pisze o sobie: „zrozumiałem” czy „zrozumiałam”, „ja” czy „my”,
- czy ceny są netto czy brutto (czy użytkownik jest płatnikiem VAT),
- warunki płatności (np. z góry za miesiąc, termin faktury, zaliczka),
- ważność oferty – domyślnie 14 dni od wysyłki, żeby zmieścił się cały follow-up.

## Zapis

Zapisz `oferta/rdzen.md` w folderze projektu według szablonu z `references/szablon-rdzenia.md`. Pokaż użytkownikowi całość i zapytaj, czy coś poprawić. Na koniec powiedz, co dalej: przy pierwszym zapytaniu od klienta `/oferta-research`.
