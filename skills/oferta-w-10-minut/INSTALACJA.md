# Paczka „Oferta w 10 minut”: instalacja i użycie

Pięć skilli do Claude Code, po jednym na każdy krok z filmu. Pierwszy robisz raz, cztery kolejne przy każdym nowym zapytaniu od klienta. Każdy skill czyta pliki poprzedniego, więc nie wklejasz tego samego dwa razy.

## Co jest w środku

| Krok w filmie | Skill | Co robi | Plik wynikowy |
|---|---|---|---|
| 1. Oferta | `/oferta-rdzen` | wywiad: segment, co, dla kogo, za ile, w jakim czasie, gwarancja, test nieporównywalności, kryteria kwalifikacji | `oferta/rdzen.md` |
| 2. Szybka reakcja | – | automat na formularzu (np. n8n): powiadomienie dla Ciebie i potwierdzenie dla klienta; poza paczką | – |
| 3. Research firmy | `/oferta-research` | research firmy w obszarze Twojej usługi i werdykt BIERZ / DOPYTAJ / ODDAJ / ODMÓW | `oferta/leady/[firma]/research.md` |
| 4. Preferencje i kwalifikacja | `/oferta-pytania` | do 10 pytań do klienta: mail i pola formularza; potem dopisuje odpowiedzi | `oferta/leady/[firma]/pytania.md` |
| 5. Finalizacja | `/oferta-propozycja` | argumenty wartości, dokument oferty, mail; opcjonalnie HTML do PDF | `oferta/leady/[firma]/propozycja.md` |
| 6. Follow-up | `/oferta-follow-up` | trzy wiadomości na 48 h, 7 dni i 14 dni plus przypomnienia | `oferta/leady/[firma]/follow-up.md` |

## Instalacja

1. Skopiuj pięć folderów z `skills/` do `~/.claude/skills/` (wszystkie projekty) albo do `.claude/skills/` w folderze projektu (tylko ten projekt).
2. Uruchom Claude Code od nowa w folderze, w którym trzymasz sprawy firmy.
3. Wpisz `/oferta-rdzen`.

Na Windowsie `~/.claude` to `C:\Users\[Twoja nazwa]\.claude`.

## Jak tego używać

**Raz:** `/oferta-rdzen`. Odpowiadasz na pytania, Claude zapisuje `oferta/rdzen.md`. Wracasz do niego, gdy zmieniasz ceny albo segment.

**Przy każdym zapytaniu:**

1. Wklejasz mail od klienta i wpisujesz `/oferta-research`. Dostajesz werdykt i hipotezę problemu.
2. `/oferta-pytania` – wysyłasz klientowi pytania. Gdy odpisze, wklejasz odpowiedzi i znów `/oferta-pytania`.
3. `/oferta-propozycja` – akceptujesz argumenty wartości, dostajesz ofertę i mail.
4. Wysyłasz ofertę i od razu `/oferta-follow-up`.

Jeśli zapytanie ma już wszystko (zakres, budżet, termin), krok 2 możesz pominąć.

## Reguła follow-upu w CLAUDE.md

Dopisz do `CLAUDE.md` swojego projektu:

```markdown
## Follow-up po ofercie
Gdy wysyłam ofertę albo mówię, że oferta poszła – tego samego dnia uruchom /oferta-follow-up:
trzy przypomnienia na 48 godzin, 7 dni i 14 dni od wysyłki.
```

## Co zostaje po Twojej stronie

Wysyłka i decyzja. Skille piszą szkice maili i oferty, ale do klienta wysyłasz je Ty. Werdykt „BIERZ” albo „ODMÓW” to rachunek do przejrzenia, a czy bierzesz zlecenie, rozstrzygasz Ty.

Ceny, case'y i liczby skille biorą tylko z `rdzen.md` i z researchu ze źródłami. Pustego pola nie zgadują, tylko zostawiają „[DO UZUPEŁNIENIA]”.
