---
name: oferta-propozycja
description: >-
  Krok 5 paczki „Oferta w 10 minut”. Składa gotową propozycję dla konkretnego klienta z rdzenia
  oferty, researchu firmy i odpowiedzi na pytania: najpierw 3–5 argumentów wartości (problem klienta
  z dowodem → co robisz → efekt), potem dokument oferty dopasowany do niszy klienta (co zrozumiałem,
  co proponuję, dlaczego ja, zakres i terminy, cena, gwarancja, jeden następny krok) i krótki mail,
  z którym ofertę wysyłasz. Opcjonalnie wersja HTML do wydruku jako PDF. Zapisuje
  oferta/leady/[firma]/propozycja.md. Używaj, gdy ktoś mówi „napisz ofertę dla klienta”, „złóż
  propozycję”, „przygotuj ofertę do wysłania”, „zrób PDF z ofertą”, „dopasuj ofertę do tej firmy”,
  „propozycje wartości dla klienta”, „dlaczego mają kupić ode mnie”, „oferta-propozycja”.
---

# Propozycja dla klienta

Dobra oferta zaczyna się od problemu klienta opisanego jego słowami, a nie od Twojej listy usług. Klient czyta ją, żeby sprawdzić, czy go zrozumiałeś. Dopiero potem patrzy na cenę.

## Wejście

Czytasz z folderu `oferta/`:

- `rdzen.md` – co sprzedajesz, warianty, ceny, gwarancja, wyróżnik,
- `leady/[firma]/zapytanie.md`, `research.md`, `pytania.md` (jeśli są).

Brakuje rdzenia: zatrzymaj się i zaproponuj `/oferta-rdzen`. Rdzeń ma wpis „KONFLIKT, NIEROZWIĄZANY” przy cenach: zatrzymaj się i poproś o decyzję, zanim wycenisz. Brakuje researchu albo odpowiedzi: możesz iść dalej, ale powiedz, które sekcje oferty będą słabsze i dlaczego. Werdykt ODMÓW albo ODDAJ w researchu: zapytaj, czy na pewno piszemy ofertę.

## Etap 1. Argumenty wartości

Ułóż 3–5 argumentów. Każdy to trójka:

- **Problem klienta** – konkretny, z dowodem: cytat z zapytania albo odpowiedzi, fakt z researchu z adresem. Problem bez dowodu to Twój domysł i wylatuje.
- **Co robisz** – element Twojej oferty z rdzenia, który ten problem rozwiązuje. Konkretnie, nie „kompleksowo wspieramy”.
- **Efekt** – co klient ma po fakcie. Liczba, jeśli masz z czego ją policzyć. Bez obietnic wyniku, na który nie masz wpływu.

Uszereguj argumenty od najmocniejszego: najwyżej ten, którego problem klient sam nazwał i którego konsekwencje opisał. Pokaż je użytkownikowi razem z rekomendowanym wariantem (etap 2) i formą wysyłki (PDF, mail, dokument). To jedyny przystanek – jedno pytanie z trzema rzeczami do akceptacji. Reszta idzie z marszu.

## Etap 2. Wybór wariantu

Z wariantów w rdzeniu wybierz jeden rekomendowany pod tego klienta, z uzasadnieniem z researchu. Maksymalnie dwa warianty dodatkowe jako alternatywa. Ceny bierzesz z rdzenia, z dopiskiem netto albo brutto – nie wymyślasz nowych. Jeśli zakres klienta nie pasuje do żadnego wariantu, w przystanku zapytaj użytkownika o cenę.

## Etap 3. Dokument oferty

Struktura w tej kolejności:

1. **Co zrozumiałem** – sytuacja i problem klienta jego słowami, 3–5 zdań. Konsekwencje, które sam opisał.
2. **Co proponuję** – rekomendowany wariant, opisany jako rezultat. Argumenty wartości z etapu 1, wplecione w tekst albo jako krótka lista.
3. **Dlaczego ja** – jeden akapit z wyróżnikiem z rdzenia, przełożonym na korzyść tego klienta. Jeden dowód (case, liczba), jeśli jest w rdzeniu.
4. **Zakres i harmonogram** – co dokładnie i kiedy, z pierwszym efektem w kalendarzu.
5. **Inwestycja** – cena rekomendowanego wariantu, alternatywy, netto/brutto, warunki płatności z rdzenia.
6. **Gwarancja** – warunki dokładnie jak w rdzeniu; zmieniasz tylko formę gramatyczną pod klienta.
7. **Następny krok** – jeden, z datą: „odpisz »startujemy« do [data], a zarezerwuję termin od [data]”. Plus ważność oferty z rdzenia, domyślnie 14 dni od wysyłki – tak, żeby ostatni follow-up wypadał przed jej końcem.

Zasady pisania:

- Do klienta na „Ty” albo „Państwo” – według formy zapisanej w `research.md` (brak formy = „Państwo”).
- O sobie piszesz w formie z rdzenia („zrozumiałem” / „zrozumiałam”, „ja” / „my”). Nagłówek sekcji 1 dopasuj do tej formy.
- Rozbieżności z researchu nie rozstrzygasz w ofercie. Piszesz „jak Pani pisze...” albo zostawiasz to na rozmowę.
- Dane autora i kontakt z rdzenia. Brak w rdzeniu – zostaw widoczne „[DO UZUPEŁNIENIA]” i powiedz o tym użytkownikowi.
- Maksymalnie dwie strony. Klient nie czyta ofert, tylko je skanuje.
- Język klienta z jego branży, bez Twojego żargonu.
- Zero ogólników typu „wieloletnie doświadczenie”, „kompleksowa obsługa”, „indywidualne podejście”. Każde takie zdanie zastąp faktem albo usuń.
- Nic, czego nie ma w plikach wejściowych: żadnych wymyślonych case'ów, liczb ani opinii.

## Etap 4. Mail z ofertą

Krótki mail: jedno zdanie nawiązania do problemu klienta, jedno zdanie o tym, co jest w załączniku, następny krok z datą. Bez streszczania oferty w mailu.

## Zapis i forma

Zapisz `oferta/leady/[firma]/propozycja.md` z sekcjami: argumenty wartości, dokument oferty, mail.

Forma wysyłki (ustalona w przystanku):

- **PDF** – wypełnij `assets/propozycja.html` treścią oferty, zapisz jako `oferta/leady/[firma]/propozycja.html` i powiedz, że PDF powstaje przez „Drukuj → Zapisz jako PDF” w przeglądarce. Wiersze tabel i punkty list dodajesz albo usuwasz według potrzeby – szablon pokazuje układ, nie liczbę. Przed oddaniem sprawdź, że w pliku nie został żaden znacznik `{{...}}`. Jeśli w sesji jest dostępne narzędzie do generowania PDF, użyj go i sprawdź, że wyszły najwyżej dwie strony.
- **Mail albo dokument** – treść z `propozycja.md` gotowa do wklejenia.
- **Animacja, grafika, wideo** – jeśli użytkownik ma skill do animacji albo grafik, przekaż mu dokument oferty jako scenariusz. Ten skill sam animacji nie robi.

Na koniec przypomnij: po wysłaniu `/oferta-follow-up`, żeby ustawić przypomnienia.
