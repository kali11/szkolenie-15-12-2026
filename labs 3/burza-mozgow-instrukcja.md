# Burza mózgów: jeden pomysł na AI w Twoim dziale

Szkolenie AI · Q Securities · grudzień 2026 · narzędzie: Microsoft 365 Copilot Chat

> **Cel.** Pracujecie w grupie. Każda grupa wybiera jedno żmudne zadanie ze swojej codziennej pracy i projektuje, jak AI może je przyspieszyć albo zautomatyzować. Na koniec każda grupa krótko prezentuje swój pomysł, a wszyscy głosują na najlepszy.

> **Dane.** Opisujcie zadania ogólnie, bez nazwisk klientów, numerów rachunków i treści prawdziwych dokumentów. Do Copilota wpisujecie opis procesu, a nie dane z procesu.

## Jak pracujemy

Pracujecie na dwa sposoby: rozmawiacie w grupie i na każdym etapie prosicie Copilota o pomoc. Copilot podsuwa pomysły, porządkuje i krytykuje, ale decyzje podejmuje grupa.

1. Prowadzący dzieli Was na grupy. Jeśli macie pokoje podgrup w Teams, przechodzicie do swojego pokoju. Jeśli nie, grupa dzwoni do siebie w Teams (czat grupowy, potem **Zadzwoń**) i wraca na szkolenie na sygnał prowadzącego.
2. Na początku podzielcie role:

| Rola | Co robi |
|---|---|
| Moderator | pilnuje czasu i tego, żeby każdy się wypowiedział |
| Pisarz | prowadzi rozmowę z Copilotem i wkleja kartę pomysłu na czat szkolenia |
| Adwokat diabła | szuka słabych punktów: dane, ryzyka, przepisy |
| Prezenter | przedstawia pomysł całej sali |

Mała grupa? Jedna osoba może mieć dwie role.

## Krok 1. Runda zadań

Każdy po kolei mówi jedno zadanie ze swojej pracy, które:

- powtarza się często (codziennie, co tydzień, co miesiąc),
- zabiera dużo czasu albo jest nudne,
- polega na czytaniu, pisaniu, porównywaniu albo przepisywaniu tekstu.

Pisarz zapisuje wszystkie zadania w jednej liście. Nie oceniajcie jeszcze pomysłów. Liczy się ilość.

Potem niech Copilot dorzuci pomysły, o których nie pomyśleliście. Pisarz otwiera Copilot Chat i wkleja:

```text
Pracujemy w domu maklerskim w dziale [DZIAŁ]. Nasze typowe zadania to: [LISTA Z RUNDY].
Zaproponuj 10 kolejnych zadań w takim dziale, które AI mogłoby przyspieszyć: czytanie, pisanie, porównywanie, streszczanie, przepisywanie. Każde w jednym zdaniu. Bez zadań, które wymagają podejmowania decyzji o klientach przez AI.
```

Przeczytajcie listę na głos. Dopiszcie do swojej listy te zadania, które naprawdę robicie.

Nadal mało pomysłów? Spróbujcie odwrotnie:

```text
Wymyśl 5 sposobów, jak najskuteczniej zmarnować czas pracownika działu [DZIAŁ] w domu maklerskim. Potem przy każdym napisz, jak AI mogłoby ten czas odzyskać.
```

Pomocny jest też bank inspiracji na końcu instrukcji.

## Krok 2. Wybierzcie jedno zadanie

Głosujcie w grupie. Pomoże Wam to pytanie: **„Gdyby AI zrobiło za nas pierwszą wersję tego zadania, ile czasu oszczędzilibyśmy w miesiącu?”** Wygrywa zadanie z największym zyskiem, które nie wymaga wklejania danych klientów do narzędzia spoza firmy.

Jeśli nie możecie się zdecydować, poproście Copilota. Pisarz wkleja listę z kroku 1:

```text
Pracujemy w domu maklerskim w dziale [DZIAŁ]. Oto lista zadań, które zabierają nam czas:
[LISTA Z KROKU 1]
Oceń każde zadanie w tabeli: jak często się powtarza, ile czasu AI może zaoszczędzić, jak wrażliwe dane wymaga (zielone, żółte, czerwone). Poleć jedno zadanie na pilotaż AI i uzasadnij w 2 zdaniach.
```

## Krok 3. Karta pomysłu z Copilotem

Pisarz otwiera **nową rozmowę** w Copilot Chat i wkleja prompt, a grupa uzupełnia pola razem:

```text
Jesteś doradcą ds. wdrażania AI w domu maklerskim pod nadzorem KNF.
Nasze zadanie: [OPIS ZADANIA, np. „co tydzień piszemy zestawienie reklamacji dla zarządu na podstawie maili od klientów”].
Kto je robi i jak często: [KTO, JAK CZĘSTO].
Jak wygląda dziś: [KROKI, 2–3 ZDANIA].
Przygotuj kartę pomysłu na wykorzystanie AI według wzoru:
1. Nazwa pomysłu (chwytliwa, najwyżej 5 słów).
2. Problem dziś (1 zdanie).
3. Jak AI pomoże (3 kroki: co robi człowiek, co robi AI).
4. Narzędzie: Copilot Chat, Copilot z licencją, agent albo automatyzacja w systemie firmy. Uzasadnij wybór.
5. Dane: jakie dane trafiają do AI i czy to zielone, żółte czy czerwone światło.
6. Szacowany zysk czasu w miesiącu (zaznacz, że to szacunek).
7. Ryzyka i kontrola człowieka: co może pójść źle i kto sprawdza wynik.
8. Pierwszy krok, który możemy zrobić jutro.
Pisz krótko, prostym językiem. Nie wymyślaj przepisów.
```

Jeśli nie wiecie, co wpisać w „Jak wygląda dziś”, poproście Copilota, żeby Was przepytał:

```text
Zanim zrobisz kartę, zadaj nam po kolei 5 krótkich pytań o to zadanie, żeby dobrze je zrozumieć. Czekaj na odpowiedź po każdym pytaniu.
```

Przeczytajcie kartę razem i poprawcie ją w rozmowie, np. „Zysk czasu jest za duży, my robimy to raz w tygodniu” albo „Dodaj, że wynik sprawdza kierownik działu”.

## Krok 4. Adwokat diabła

W tej samej rozmowie adwokat diabła prosi:

```text
Wciel się w sceptycznego członka działu compliance i działu IT. Znajdź 3 najsłabsze punkty tego pomysłu i przy każdym zaproponuj, jak go wzmocnić.
```

Wybierzcie jedną poprawkę i dopiszcie ją do karty.

## Krok 5. Przygotujcie prezentację

Poproście Copilota o wersję do powiedzenia na głos:

```text
Zamień kartę pomysłu w krótką wypowiedź dla prezentera: najwyżej 5 zdań, prostym językiem, zacznij od problemu, skończ zyskiem i pierwszym krokiem.
```

Chcecie, żeby prezentacja zapadła w pamięć? Dopiszcie:

```text
Zaproponuj 3 chwytliwe nazwy dla naszego pomysłu i jedno zdanie-hasło, które prezenter powie na koniec.
```

A żeby prezenter był gotowy na pytania z sali:

```text
Jakie 3 pytania najpewniej zada nam sala albo prowadzący? Do każdego podaj krótką odpowiedź na podstawie karty.
```

Pisarz wkleja kartę pomysłu na czat szkolenia z nazwą grupy, np. „Grupa 3: …”. Prezenter ćwiczy swoją wypowiedź.

## Prezentacje i głosowanie

Każdy prezenter mówi swoje 5 zdań, a potem odpowiada na jedno pytanie z sali. Po wszystkich prezentacjach głosujecie w trzech kategoriach:

- **Największy zysk**: pomysł, który oszczędzi najwięcej czasu,
- **Najłatwiejszy start**: pomysł, który można wdrożyć od jutra,
- **Najbezpieczniejszy**: pomysł z najlepiej przemyślanymi danymi i kontrolą człowieka.

Najlepsze pomysły prowadzący przekaże organizatorom szkolenia jako materiał do dalszych prac nad AI w firmie.

## Bank inspiracji

Gdy brakuje pomysłów, wybierzcie jeden z tych i dopasujcie do swojego działu:

| Dział | Pomysł |
|---|---|
| Obsługa klienta | szkice odpowiedzi na typowe pytania i reklamacje według wzoru firmy |
| AML i KYC | równoległy screening nazwisk i wstępna notatka do sprawy przed weryfikacją w Cascade |
| Compliance | notatka z nowego dokumentu KNF lub ESMA z cytatami i listą działań |
| Prawny | porównanie wzoru umowy dostawcy z wymogami DORA, lista brakujących zapisów |
| Operacje | zestawienie kwartalne dla klientów z danych w Excelu i komentarz do wyników |
| Ryzyko | pierwsza wersja oceny ryzyka dostawcy na podstawie odpowiedzi z ankiety |
| Wszystkie działy | notatka i zadania ze spotkania z transkryptu Teams |
| Wszystkie działy | asystent procedur: odpowiedzi na pytania nowych pracowników z cytatem z procedury |
| Kadry | plan wdrożenia nowego pracownika i quiz z obowiązkowych procedur |
| Zarząd i dyrektorzy | streszczenie długich materiałów na posiedzenie w 1 stronie |
