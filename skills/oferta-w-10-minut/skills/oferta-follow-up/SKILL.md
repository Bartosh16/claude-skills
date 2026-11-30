---
name: oferta-follow-up
description: >-
  Krok 6 paczki „Oferta w 10 minut”. Po wysłaniu oferty ustawia follow-up: zapisuje datę wysyłki,
  pisze trzy wiadomości przypominające na 48 godzin, 7 dni i 14 dni (każda wnosi coś nowego, ostatnia
  uprzejmie zamyka temat) i ustawia przypomnienia w kalendarzu albo zadaniach, jeśli są dostępne
  narzędzia, a jeśli nie, podaje gotowe daty. Zapisuje oferta/leady/[firma]/follow-up.md. Używaj, gdy
  ktoś mówi „wysłałem ofertę”, „oferta poszła”, „ustaw follow-up”, „klient nie odpisuje na ofertę”,
  „przypomnij się klientowi”, „napisz przypomnienie o ofercie”, „oferta-follow-up” – także wtedy, gdy
  użytkownik tylko wspomina, że wysłał ofertę, bez prośby o follow-up.
---

# Follow-up po ofercie

Większość ofert nie przepada przez cenę, tylko przez ciszę: klient przeczytał, odłożył, zapomniał. Follow-up to nie natręctwo, tylko część oferty. Ustawiasz go tego samego dnia, w którym oferta wychodzi.

## Wejście

- data wysyłki oferty (jeśli użytkownik nie poda, przyjmij dzisiejszą i powiedz to),
- `oferta/leady/[firma]/propozycja.md` i `research.md`, jeśli są – z nich bierzesz treść wiadomości.

## Trzy wiadomości

Każda jest krótka (3–5 zdań), odnosi się do problemu klienta i **dokłada coś nowego**. „Czy miał Pan okazję zapoznać się z ofertą?” nie dokłada niczego. Forma („Ty” / „Państwo”) taka jak w ofercie.

1. **Po 48 godzinach** – upewnienie się, że oferta dotarła, plus jedna rzecz, która ułatwia decyzję: odpowiedź na pytanie, które klient prawdopodobnie ma, albo propozycja 15-minutowej rozmowy o zakresie.
2. **Po 7 dniach** – nowa wartość: krótka obserwacja z researchu, której nie było w ofercie, pomysł na pierwszy temat albo pierwszy krok, przykład z sekcji „Dowody” w rdzeniu. Żadnych wymyślonych case'ów ani „podobnych firm”, których nie ma w plikach. Pytanie zamknięte na koniec („Startujemy od [data] czy wracamy do tematu w nowym kwartale?”).
3. **Po 14 dniach** – zamknięcie tematu: „rozumiem, że to nie jest teraz priorytet, zamykam ofertę, wróćcie, gdy będzie”. Bez pretensji. Ta wiadomość często dostaje najwięcej odpowiedzi, bo zdejmuje presję.

Sprawdź daty z ofertą: ostatnia wiadomość ma wyjść najpóźniej w dniu ważności oferty. Jeśli oferta jest ważna krócej niż 14 dni, przesuń trzecią wiadomość na dzień przed końcem ważności i powiedz o tym.

Jeśli klient odpowie w międzyczasie, kolejne wiadomości przestają obowiązywać – zaznacz to w pliku.

## Przypomnienia

1. Policz trzy daty od daty wysyłki. Jeśli wypada sobota albo niedziela, przesuń na poniedziałek.
2. Jeśli w sesji jest narzędzie kalendarza, zadań albo zaplanowanych zadań, zaproponuj utworzenie trzech przypomnień z treścią wiadomości w opisie i utwórz je po zgodzie użytkownika.
3. Jeśli nie ma, podaj trzy daty gotowe do wpisania w kalendarz.

Nigdy nie wysyłasz wiadomości do klienta sam. Piszesz szkice, wysyła użytkownik.

## Zapis

Zapisz `oferta/leady/[firma]/follow-up.md`: data wysyłki oferty, tabela (data, wiadomość, status: czeka / wysłane / niepotrzebne), trzy treści wiadomości.

## Reguła na stałe

Jeśli w `CLAUDE.md` projektu nie ma reguły o follow-upie, zaproponuj dopisanie (po zgodzie użytkownika):

```markdown
## Follow-up po ofercie
Gdy wysyłam ofertę albo mówię, że oferta poszła – tego samego dnia uruchom /oferta-follow-up:
trzy przypomnienia na 48 godzin, 7 dni i 14 dni od wysyłki.
```

Dzięki temu follow-up ustawia się sam, nawet gdy użytkownik zapomni o niego poprosić.
