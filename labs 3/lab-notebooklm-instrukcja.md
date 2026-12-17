# Lab: NotebookLM, czyli podcast, mapa myśli i quiz z jednego dokumentu

Szkolenie AI · Q Securities · grudzień 2026 · narzędzie: NotebookLM (od lipca 2026 pod nazwą Gemini Notebook), wersja darmowa

> **Cel labu.** NotebookLM to narzędzie Google, które pracuje tylko na źródłach, które mu dasz. Z jednego dokumentu zrobisz rozmowę z przypisami, podcast po polsku z dwojgiem prowadzących, mapę myśli, fiszki, quiz, infografikę i prezentację. Na koniec sprawdzisz, czy prowadzący podcastu nie dopowiedzieli czegoś, czego w dokumencie nie ma.

> **Dane. Ważne.** NotebookLM działa na Twoim prywatnym koncie Google, a nie w narzędziu zatwierdzonym przez firmę. Dodawaj tylko dokumenty publiczne, np. te z linków poniżej. Nie wgrywaj procedur, maili ani danych Q Securities, klientów i kontrahentów.

> **Materiał.** Publiczne oświadczenie ESMA o AI w usługach inwestycyjnych (30.05.2024, po angielsku, 6 stron):
> https://www.esma.europa.eu/sites/default/files/2024-05/ESMA35-335435667-5924__Public_Statement_on_AI_and_investment_services.pdf
>
> Dokument jest po angielsku. Zobaczysz, że NotebookLM bez problemu zrobi z niego materiały po polsku.

Nazwy przycisków podajemy po polsku i po angielsku, bo NotebookLM pokazuje je w języku przeglądarki. Google często zmienia wygląd narzędzia, więc szukaj podobnych nazw.

## Krok 0. Wejdź do NotebookLM

1. Otwórz **notebooklm.google** w przeglądarce. Strona może nazywać się **Gemini Notebook**. To to samo narzędzie.
2. Zaloguj się prywatnym kontem Google (Gmail). NotebookLM wymaga ukończonych 18 lat.
3. Wybierz **Utwórz nowy** (Create new). Powstaje pusty notatnik.

## Krok 1. Dodaj źródło

1. W oknie dodawania źródeł wybierz **Strona internetowa** (Website) albo **Link**.
2. Wklej link do PDF z oświadczeniem ESMA i zatwierdź. Jeśli link nie zadziała, pobierz PDF na komputer i wgraj go jako plik.
3. Po chwili źródło pojawi się w panelu **Źródła** (Sources) po lewej. NotebookLM sam nada notatnikowi tytuł i zaproponuje pytania.

> **Dla ciekawych: Odkryj źródła.** W panelu źródeł jest wyszukiwarka (Discover lub Odkryj). Wpisz temat, np. „wykorzystanie AI przez firmy inwestycyjne w UE” i zobacz, jakie źródła proponuje NotebookLM. Dodawaj tylko strony instytucji, którym ufasz.

## Krok 2. Zapytaj dokument

W polu czatu na środku zadaj pytania:

```text
Jakie obowiązki ma firma inwestycyjna, która używa AI w kontaktach z klientami? Odpowiedz po polsku w 5 punktach.
```

```text
Co ESMA mówi o odpowiedzialności zarządu za narzędzia AI?
```

Przy zdaniach w odpowiedzi są numery w nawiasach. **Kliknij numer**. NotebookLM pokaże dokładny fragment dokumentu, z którego wziął informację. Sprawdź dwa przypisy: czy fragment naprawdę mówi to samo co odpowiedź?

Potem zadaj pytanie spoza dokumentu:

```text
Jaka jest kara za naruszenie AI Act?
```

Zobacz, co się stanie. NotebookLM odpowiada tylko na podstawie źródeł, więc powinien napisać, że dokument tego nie zawiera. To duża różnica wobec zwykłego czatu.

## Krok 3. Zamów podcast po polsku

Podcast powstaje kilka minut, więc zamów go teraz, a w tym czasie rób kolejne kroki.

1. Po prawej znajdź panel **Studio**.
2. Przy **Podsumowanie audio** (Audio Overview) kliknij ikonę ołówka albo **Dostosuj** (Customize).
3. Wybierz format:
   - **Szczegółowa analiza** (Deep Dive): rozmowa dwojga prowadzących,
   - **Krótkie podsumowanie** (Brief): kilka minut, sedno,
   - **Krytyka** (Critique): prowadzący oceniają dokument,
   - **Debata** (Debate): prowadzący spierają się o tezy.
4. Wybierz język **polski**.
5. W polu z instrukcją dla prowadzących wpisz:

```text
Słuchacze to pracownicy polskiego domu maklerskiego, którzy dopiero zaczynają korzystać z AI. Mów prosto, bez żargonu. Podaj 3 praktyczne wskazówki na koniec.
```

6. Wybierz **Wygeneruj** (Generate).

Jeśli wybierzesz Debatę, możesz dopisać: „Jeden prowadzący jest entuzjastą AI, drugi sceptycznym compliance officerem”.

## Krok 4. Mapa myśli

W panelu **Studio** wybierz **Mapa myśli** (Mind Map). Po chwili zobaczysz schemat dokumentu. Kliknij dowolny węzeł: NotebookLM zada w czacie pytanie o ten fragment i odpowie z przypisami.

Pomyśl: czy taka mapa pomogłaby nowemu pracownikowi szybko zrozumieć długą procedurę?

## Krok 5. Fiszki albo quiz

W panelu **Studio** wybierz **Fiszki** (Flashcards) albo **Test** (Quiz). Przy ołówku możesz ustawić liczbę pytań i poziom trudności. Rozwiąż kilka pytań. Przy błędnej odpowiedzi NotebookLM wyjaśnia, dlaczego, i odsyła do dokumentu.

Pomyśl: czy tak można sprawdzać, czy ktoś przeczytał nową procedurę?

## Krok 6. Infografika albo prezentacja

Wybierz jedno:

- **Infografika** (Infographic): przy ołówku wybierz styl, np. Profesjonalny (Professional) albo Szkic (Sketch Note), i język polski.
- **Prezentacja** (Slide Deck): NotebookLM przygotuje slajdy z dokumentu. Możesz poprosić o poprawki, np. „mniej tekstu, więcej schematów”, i pobrać wynik jako PDF albo PowerPoint.

Sprawdź jedną liczbę albo datę z infografiki lub slajdów w dokumencie źródłowym. Czy się zgadza?

## Krok 7. Posłuchaj podcastu i sprawdź go

1. Gdy podcast będzie gotowy, odtwórz go w panelu **Studio**. Możesz przyspieszyć odtwarzanie.
2. Słuchaj z jednym pytaniem w głowie: **czy prowadzący mówią coś, czego nie ma w dokumencie?** Prowadzący podcastu lubią dodawać przykłady i porównania od siebie. Zapisz jedno takie miejsce.
3. **Tryb interaktywny** (Interactive mode), jeśli jest dostępny: wybierz **Dołącz** (Join) i zadaj prowadzącym pytanie głosem, np. „A co to oznacza dla doradcy, który odpowiada klientowi przez czat?”. Potrzebujesz mikrofonu.

Na czat szkolenia wpisz: który format najbardziej Ci się przyda w pracy i jedno miejsce, gdzie podcast dodał coś od siebie.

## Dla chętnych

- **Podsumowanie wideo** (Video Overview): film z lektorem ze slajdami na podstawie dokumentu.
- **Raporty** (Reports): gotowe formaty, np. **Dokument informacyjny** (Briefing Doc) albo własny format: „notatka dla zarządu na 1 stronę”.
- **Drugie źródło**: dodaj do notatnika rekomendacje UKNF o modelach Frontier AI (link z labu KNF) i zapytaj: „Czym różnią się podejścia ESMA i UKNF?”.

## Limity wersji darmowej

Darmowy NotebookLM ma dzienne limity, a podcastów można zrobić tylko kilka dziennie. Najnowsze formaty, np. filmy kinowe (Cinematic Video Overviews), są tylko w płatnych planach Google. Jeśli zobaczysz komunikat o limicie, przejdź do kolejnego kroku albo dołącz do kogoś, kto skończył.

## Pamiętaj

- NotebookLM odpowiada na podstawie Twoich źródeł i pokazuje przypisy. To nie znaczy, że się nie myli. Klikaj przypisy i sprawdzaj.
- Podcast i infografika to interpretacja dokumentu, nie sam dokument. Do decyzji służy źródło.
- Na prywatnym koncie tylko dane publiczne. Dokumenty firmy wyłącznie w narzędziach, które firma zatwierdziła.
