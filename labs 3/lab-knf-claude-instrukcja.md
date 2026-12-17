# Lab: notatka ze stanowiska KNF w Claude

Szkolenie AI · Q Securities · grudzień 2026 · narzędzie: claude.ai (plan darmowy)

> **Cel labu.** Wgrasz do Claude dwa gotowe skille. Pierwszy robi z dokumentu KNF krótką notatkę: co się zmienia, kogo dotyczy, jakie działania, z cytatami do sprawdzenia. Drugi zamienia notatkę w plan wdrożenia z działami, terminami i priorytetami oraz mail do działów. Sprawdzisz, czy cytaty naprawdę są w dokumencie.

> **Dane. Ważne.** Claude w tym labie działa na Twoim prywatnym koncie, a nie na narzędziu zatwierdzonym przez firmę. Wgrywaj tylko publiczne dokumenty KNF z linków poniżej. Nie wklejaj żadnych dokumentów, maili ani danych Q Securities, klientów i kontrahentów. To ta sama zasada co przy shadow AI z dnia 1.

> **Materiał.** Publiczne dokumenty KNF:
> - „Rekomendacje dla podmiotów rynku finansowego dot. wpływu modeli Frontier AI na cyberbezpieczeństwo” (UKNF, 4 strony): https://www.knf.gov.pl/knf/pl/komponenty/img/Rekomendacje_dla_podmiotow_rynku_finansowego_dot_wplywu_modeli_Frontier_AI_na_cyberbezpieczenstwo_99167.pdf
> - „Wpływ rozwoju modeli AI na dynamikę zagrożeń – obserwacje i dobre praktyki” (CSIRT KNF, 23.07.2026, 9 stron): https://www.knf.gov.pl/knf/pl/komponenty/img/Wplyw_rozwoju_modeli_AI_na_dynamike_zagrozen_99198.pdf
>
> Skille od prowadzącego: `knf-notatka.zip` i `plan-wdrozenia.zip`. Pobierzesz je stąd:
- https://github.com/kali11/szkolenie-15-12-2026/blob/main/labs%203/plan-wdrozenia.zip[https://github.com/kali11/szkolenie-15-12-2026/blob/main/labs%203/plan-wdrozenia.zip]
- https://github.com/kali11/szkolenie-15-12-2026/blob/main/labs%203/knf-notatka.zip[https://github.com/kali11/szkolenie-15-12-2026/blob/main/labs%203/knf-notatka.zip]

## Krok 0. Konto i prywatność

1. Wejdź na **claude.ai** i zaloguj się prywatnym adresem e-mail albo kontem Google. Jeśli nie masz konta, załóż je, to chwila.
2. Kliknij swoje imię w lewym dolnym rogu, potem **Settings**.
3. Wybierz **Privacy** i wyłącz przełącznik **Help improve Claude**. Na kontach prywatnych jest domyślnie włączony. Wtedy Twoje rozmowy mogą posłużyć do trenowania modeli.
4. Wybierz **Capabilities** i włącz **Code execution and file creation** (w nowszym układzie: **Create and edit files**). Bez tego skille nie działają.

> **Zapamiętaj.** Firmowy Copilot ma ochronę danych firmy. Prywatne konto w Claude jej nie ma, nawet z wyłączonym trenowaniem. Dlatego tylko dokumenty publiczne.

## Krok 1. Co to jest skill

Skill to instrukcja wielokrotnego użytku zapisana w pliku `SKILL.md`. Plik ma dwie części:

- **nagłówek** między liniami `---`: `name` (nazwa małymi literami, z myślnikami) i `description` (kiedy Claude ma użyć skilla),
- **treść**: kroki, wzór wyniku i zasady.

Claude czyta opis i sam decyduje, kiedy użyć skilla. Nie musisz go wywoływać po nazwie. Dlatego opis zaczyna się od „Używaj, gdy…”.

Tak wygląda pierwszy skill, który zaraz wgrasz:

````text
---
name: knf-notatka
description: Używaj, gdy użytkownik wkleja lub załącza komunikat, pismo, rekomendację, stanowisko albo analizę KNF lub UKNF i prosi o notatkę, streszczenie albo informację, co się zmienia i kogo to dotyczy.
---

# Notatka ze stanowiska KNF

Z dokumentu KNF przygotuj krótką notatkę dla domu maklerskiego. Notatka pomaga przeczytać obszerny dokument i napisać streszczenie. Każda ważna teza ma cytat, który człowiek sprawdzi w źródle.

## Kroki

1. Przeczytaj cały dokument. Opieraj się tylko na nim.
2. Ustal metryczkę: tytuł, wydawca, data, rodzaj dokumentu (rekomendacja, komunikat, stanowisko, analiza, pismo). Jeśli czegoś nie ma w tekście, napisz „brak w tekście”.
3. Napisz notatkę według wzoru poniżej. Maksymalnie jedna strona.

## Wzór notatki

**Metryczka:** tytuł, wydawca, data, rodzaj dokumentu.

**W skrócie:** 3 zdania prostym językiem.

**Co się zmienia:** 3–6 punktów. Nowe oczekiwania, obowiązki albo zmiany podejścia KNF.

**Kogo dotyczy:** podmioty wskazane w dokumencie. Potem działy domu maklerskiego, których to dotyczy, z dopiskiem „(propozycja)”.

**Jakie działania:** lista działań, które wynikają z dokumentu. Przy każdym numer cytatu, np. [C2].

**Terminy:** tylko terminy podane w dokumencie. Jeśli ich nie ma, napisz „dokument nie podaje terminów”.

**Cytaty do weryfikacji:** tabela

| Nr | Teza z notatki | Cytat dosłowny | Gdzie w dokumencie |
|---|---|---|---|

**Do sprawdzenia:** czego dokument nie wyjaśnia albo co wymaga decyzji człowieka.

## Zasady

- Cytaty przepisuj dosłownie, w cudzysłowie, najwyżej 2 zdania. Nie poprawiaj ich i nie skracaj w środku.
- Jeśli tezy nie da się poprzeć cytatem, nie umieszczaj jej w notatce.
- Nie dodawaj przepisów, faktów ani terminów spoza dokumentu. Przepisy przywołuj tylko wtedy, gdy wymienia je dokument.
- Nie oceniaj, czy dokument jest wiążący, chyba że dokument sam to mówi.
- Na końcu dodaj zdanie: „Notatka przygotowana z pomocą AI. Przed wysłaniem sprawdź cytaty w dokumencie źródłowym.”
````

## Krok 2. Wgraj skill knf-notatka

1. W lewym panelu wybierz **Customize**, potem **Skills**.
2. Kliknij **+**, potem **Create skill** i **Upload a skill**.
3. Wskaż plik `knf-notatka.zip`.
4. Skill pojawi się na liście Twoich skilli. Sprawdź, czy przełącznik przy nim jest włączony.

> **Jeśli w panelu widzisz Plugins zamiast Customize.** Wybierz **Plugins**, potem **Add** i **Upload plugin**, a następnie wskaż ten sam plik zip.

> **Jeśli wgrywanie się nie udaje.** Otwórz nową rozmowę i jako pierwszą wiadomość wklej całą treść skilla z kroku 1 z dopiskiem: „Stosuj tę instrukcję w całej rozmowie. Potwierdź jednym zdaniem”. Efekt będzie podobny, tylko Claude nie zapamięta skilla na później.

## Krok 3. Notatka z rekomendacji KNF

1. Pobierz PDF z rekomendacjami KNF (pierwszy link z materiałów) na swój komputer.
2. Otwórz **nową rozmowę** w claude.ai.
3. Dodaj plik przyciskiem **+** pod polem wiadomości (albo przeciągnij PDF do okna).
4. Napisz:

```text
Zrób notatkę z tego dokumentu KNF.
```

5. Zwróć uwagę, czy Claude sięga po skill. Zwykle widać to w odpowiedzi, np. jako krok z nazwą **knf-notatka**. Wynik powinien mieć układ z kroku 1: metryczkę, „W skrócie”, „Co się zmienia” i tabelę cytatów.

Sprawdź notatkę:

- Czy w „Jakich działaniach” są odwołania do DORA (art. 6–15 i art. 24–27) i cztery priorytety krótkoterminowe?
- Czy metryczka nie zawiera daty ani tytułu, których nie ma w tekście? Porównaj z PDF.
- Wybierz 2 cytaty z tabeli i znajdź je w PDF (Ctrl+F). Czy są dosłowne?

Na czat wpisz: ile cytatów udało Ci się sprawdzić i czy któryś był niedokładny.

## Krok 4. Wgraj drugi skill

Wgraj `plan-wdrozenia.zip` tak samo jak w kroku 2. Ten skill zamienia notatkę w tabelę planu wdrożenia (działanie, dział, priorytet, termin, podstawa w cytacie, dowód wykonania) i mail do działów. Terminy, których nie ma w dokumencie, oznacza „[propozycja]”.

## Krok 5. Cały przepływ na drugim dokumencie

1. Pobierz PDF z analizą CSIRT KNF (drugi link).
2. Otwórz **nową rozmowę**, dodaj PDF i napisz:

```text
Zrób notatkę z tego dokumentu KNF, a potem plan wdrożenia i mail do działów.
```

3. Sprawdź, czy Claude użył obu skilli po kolei: najpierw notatka, potem plan.
4. Sprawdź plan:
   - Czy każde działanie ma podstawę w cytacie z notatki?
   - Czy terminy bez źródła są oznaczone „[propozycja]”?
   - Ten dokument sam zaznacza, że nie jest katalogiem wymagań nadzorczych. Czy Claude nie przedstawia dobrych praktyk jako obowiązków i czy daje im niski priorytet?

Na czat wpisz jedno zdanie: co Claude zrobił dobrze, a co trzeba by poprawić przed wysłaniem planu.

## Dla chętnych: Claude kontra Copilot

1. Otwórz firmowy Copilot Chat. Dokumenty KNF są publiczne, więc możesz ich tam użyć.
2. W nowej rozmowie wklej treść skilla z kroku 1, a pod nią tekst z PDF z rekomendacjami (Ctrl+A, Ctrl+C w PDF).
3. Porównaj notatkę z Copilota z notatką z Claude: czy cytaty są dosłowne, która jest krótsza, która ma mniej dopisków spoza dokumentu?

Wniosek: dobra instrukcja działa w różnych narzędziach. Skill to tylko wygodny sposób, żeby nie wklejać jej za każdym razem.

## Limity planu darmowego

Darmowy Claude ma limit wiadomości liczony w kilkugodzinnym oknie i tygodniowo. Długie PDF-y zużywają go szybciej. Jeśli zobaczysz komunikat o limicie, dokończ lab w Copilot Chat sposobem z części „Dla chętnych”.

## Pamiętaj

- AI pomaga przeczytać obszerny dokument i napisać pierwszą wersję notatki i planu. Cytaty sprawdzasz w PDF, a plan zatwierdza właściciel tematu.
- Na prywatnym koncie AI tylko dane publiczne. Dokumenty firmy wyłącznie w narzędziach, które firma zatwierdziła.
