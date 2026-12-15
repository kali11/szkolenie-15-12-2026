# Lab: prezentacja z AI w Copilot Chat i gamma.app

Szkolenie AI · Q Securities · grudzień 2026 · narzędzia: Microsoft 365 Copilot Chat, gamma.app

> **Cel labu.** Zrobisz tę samą prezentację dwa razy. Najpierw w darmowym Copilot Chat, potem w gamma.app, czyli serwisie zewnętrznym, który specjalizuje się w prezentacjach. Na końcu sprawdzisz, czy AI nie zmieniło liczb, i porównasz oba wyniki.

> **Dane.** Firma i wszystkie liczby w tym labie są fikcyjne. Nie wpisuj do Copilota ani do gamma.app prawdziwych wyników Q Securities ani danych klientów.

Nazwy przycisków podajemy po angielsku. W polskiej wersji Copilota i Gammy mogą brzmieć trochę inaczej, a układ ekranu może się zmienić po aktualizacji.

## Dane do prezentacji

Skopiuj cały blok poniżej. Przyda się w krokach 1 i 4.

```text
Dom Maklerski Altana S.A. (firma fikcyjna) – wyniki sprzedażowe za 2026 rok

Przychody i koszty (mln zł):
| Kwartał | Przychody | Koszty | Wynik |
| Q1 2026 | 18,4 | 13,1 | 5,3 |
| Q2 2026 | 19,7 | 13,6 | 6,1 |
| Q3 2026 | 17,9 | 13,4 | 4,5 |
| Q4 2026 | 21,3 | 14,2 | 7,1 |
| Razem 2026 | 77,3 | 54,3 | 23,0 |

Nowi klienci:
| Q1 | Q2 | Q3 | Q4 | Razem |
| 1 240 | 1 105 | 980 | 1 515 | 4 840 |

KPI na 2026:
| KPI | Cel | Wynik |
| Przychody | min. 75 mln zł | 77,3 mln zł |
| Nowi klienci | min. 5 000 | 4 840 |
| Koszty do przychodów (C/I) | maks. 72% | 70,2% |
| Zlecenia składane w aplikacji mobilnej | min. 60% | 63% |
| NPS (zadowolenie klientów) | min. 40 | 44 |

Ważne wydarzenia 2026:
- marzec: nowa aplikacja mobilna,
- III kwartał: niższe obroty w okresie wakacyjnym,
- IV kwartał: kampania „Pierwsza inwestycja” i najwięcej nowych klientów w roku.

Odbiorca prezentacji: zarząd. Długość: najwyżej 8 slajdów.
```

## Krok 1. Copilot: konspekt prezentacji

1. Otwórz Copilot Chat (m365.cloud.microsoft/chat) na koncie firmowym i zacznij **nową rozmowę**.
2. Wpisz prompt, a pod nim wklej dane:

```text
Jesteś analitykiem, który przygotowuje prezentacje dla zarządu domu maklerskiego.
Na podstawie danych poniżej przygotuj konspekt prezentacji „Wyniki sprzedażowe 2026”.
Dla każdego slajdu podaj: tytuł, 3–4 krótkie punkty i propozycję wykresu albo grafiki.
Zasady:
- używaj tylko liczb z danych, niczego nie licz ani nie dopisuj od siebie,
- przy każdym KPI napisz wprost, czy cel został spełniony,
- najwyżej 8 slajdów, ostatni slajd: wnioski i rekomendacje na 2027.

[WKLEJ DANE]
```

3. Przeczytaj konspekt. Jeśli coś Ci nie pasuje, popraw w rozmowie, np. „Połącz slajdy 3 i 4” albo „Dodaj slajd o nowych klientach”.

## Krok 2. Copilot: sama prezentacja

W tej samej rozmowie wpisz:

```text
Na podstawie tego konspektu utwórz plik PowerPoint (.pptx), który mogę pobrać.
Każdy slajd ma tytuł i krótkie punkty. Dodaj wykres przychodów i kosztów w kwartałach.
```

1. Jeśli Copilot utworzy plik, otwórz go albo pobierz. Zapisz go na swoim OneDrive jako `Altana-wyniki-2026-Copilot`.
2. Obejrzyj wszystkie slajdy. Ta prezentacja będzie prosta, bo darmowy Copilot Chat robi plik bez szablonu firmowego i bez projektu graficznego. To normalne.

> **Jeśli Copilot nie zrobi pliku.** W darmowej wersji wynik zależy od ustawień firmy. Jeśli dostaniesz tylko tekst slajdów, to też jest dobry wynik. Skopiuj go do Worda albo Notatnika i przejdź dalej. Pełna integracja z PowerPointem (Copilot w samym PowerPoincie) jest w płatnej licencji Microsoft 365 Copilot.

## Krok 3. Załóż konto w gamma.app

> **Stop, shadow AI.** gamma.app to serwis zewnętrzny, spoza Microsoftu i spoza kontroli firmowego IT. Wszystko, co tam wkleisz, trafia na serwery innej firmy. Dlatego w tym labie wklejasz tylko fikcyjne dane Altany. W pracy z prawdziwymi danymi korzystasz wyłącznie z narzędzi, które firma zatwierdziła.

1. Wejdź na **gamma.app** i wybierz **Sign up**.
2. Zarejestruj się w sposób, który podał prowadzący. Nie zakładaj konta na prywatnym mailu do zadań służbowych.
3. Potwierdź adres e-mail, jeśli Gamma o to poprosi. Mail może trafić do spamu albo kwarantanny.
4. **Od razu wyłącz trenowanie AI na swoich treściach.** Na darmowym koncie Gamma domyślnie może używać Twoich prezentacji do trenowania modeli. Kliknij swój avatar, potem **Settings**, otwórz zakładkę **Data Controls** i wyłącz zgodę na trenowanie.

> **Darmowe konto Gammy.** Na start dostajesz jednorazową pulę kredytów (400), która się nie odnawia. Wygenerowanie prezentacji, obrazki AI i polecenia dla AI zużywają kredyty. Ile kosztuje dana operacja, Gamma pokazuje przed jej wykonaniem. Jedna generacja daje najwyżej 10 kart (slajdów). Prezentację można wyeksportować do PDF i PowerPointa, ale ze znakiem „Made with Gamma”.

> **Jeśli nie możesz założyć konta.** Obserwuj, jak prowadzący robi kroki 4 i 5, i zrób w Copilocie sam konspekt z kroku 4. Przyda się w kroku 6.

## Krok 4. Copilot: konspekt pod gamma.app

Gamma najlepiej działa, gdy dostaje tekst podzielony na karty. Wróć do rozmowy z Copilotem i wpisz:

```text
Przerób konspekt na tekst do wklejenia w gamma.app.
Zasady formatu:
- najwyżej 8 kart,
- każda karta zaczyna się od tytułu w formacie: # Tytuł,
- karty oddziel linią z trzema myślnikami: ---,
- pod tytułem 2–4 krótkie punkty, najwyżej 12 słów każdy,
- liczby przepisz dokładnie z danych, nie zaokrąglaj i nie dopisuj nowych,
- pod punktami jedna linia: Grafika: [krótki opis wykresu albo zdjęcia].
Zwróć sam tekst, bez komentarza.
```

1. Sprawdź, czy wynik ma najwyżej 8 części oddzielonych `---`.
2. Skopiuj cały tekst.

## Krok 5. gamma.app: prezentacja

1. W Gammie wybierz **Create new**, a potem **Paste in text**.
2. Wklej tekst z kroku 4 i wybierz typ **Presentation**.
3. Ustaw opcje generowania:
   - podział na karty: według `---` (**Card-by-card**),
   - tekst: **Preserve**, czyli zachowaj, żeby AI nie przerabiało Twoich liczb,
   - obrazy: zdjęcia z biblioteki albo z sieci zamiast obrazów generowanych przez AI, żeby oszczędzić kredyty.
4. Wybierz motyw (**Theme**) i kliknij **Generate**.
5. Pobaw się ustawieniami:
   - zmień motyw i zobacz, jak zmienia się cała prezentacja,
   - na jednej karcie zmień układ (np. tekst z lewej, grafika z prawej),
   - wymień jedną grafikę,
   - na slajdzie z przychodami i kosztami zamień tabelę na wykres,
   - jeśli masz kredyty, wygeneruj jeden obrazek AI albo poproś AI o skrócenie jednej karty i sprawdź, ile kredytów to kosztowało.

## Krok 6. Test kontrolny liczb

AI potrafi zaokrąglić liczbę, przestawić cyfry, policzyć coś po swojemu albo dopisać „wzrost o 15%”, którego nie było w danych. Sprawdź obie prezentacje: z Copilota (krok 2) i z Gammy (krok 5). Wpisz „OK” albo to, co znalazłeś.

| Co sprawdzam | Prawidłowo | Copilot | Gamma |
|---|---|---|---|
| Przychody 2026 | 77,3 mln zł | | |
| Koszty 2026 | 54,3 mln zł | | |
| Nowi klienci 2026 | 4 840 | | |
| KPI nowi klienci | **niespełniony** (cel 5 000) | | |
| Wskaźnik C/I | 70,2% | | |
| Liczby, których nie było w danych (np. wzrost r/r, udział w rynku, prognoza na 2027) | brak | | |
| Zdania typu „wszystkie cele zostały osiągnięte” | brak | | |

Jeśli coś się nie zgadza, popraw to w prezentacji. W pracy taka prezentacja nie wychodzi do zarządu, dopóki ktoś nie sprawdzi każdej liczby ze źródłem.

## Krok 7. Porównanie

| Pytanie | Copilot | Gamma |
|---|---|---|
| Ile czasu zajęło mi dojście do wyniku? | | |
| Jak wygląda prezentacja (1–5)? | | |
| Czy liczby są poprawne (z kroku 6)? | | |
| Czy mogę ją pokazać zarządowi po drobnych poprawkach? | | |
| Czy narzędzie jest zatwierdzone w firmie? | | |

Na czat szkolenia wpisz, którą prezentację pokazałbyś zarządowi i dlaczego.

## Co zabierasz z labu

- **Konspekt robisz w Copilocie, a wygląd możesz dopracować w innym narzędziu.** Format z `#` i `---` działa w większości generatorów prezentacji.
- **Zewnętrzne narzędzie = zewnętrzny serwer.** Prawdziwe dane firmy i klientów wklejasz tylko do narzędzi zatwierdzonych przez firmę. W każdym nowym serwisie sprawdź ustawienia trenowania na Twoich danych.
- **Liczby sprawdza człowiek.** Ładna prezentacja z jedną błędną liczbą jest gorsza niż brzydka z poprawnymi.
