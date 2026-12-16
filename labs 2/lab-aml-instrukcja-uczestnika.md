# Lab: AI w procesach AML: screening i monitorowanie transakcji

Szkolenie AI · Q Securities · grudzień 2026 · narzędzie: Copilot Chat na koncie firmowym

> **Cel labu.** Przejdziesz z AI przez dwa etapy pracy AML. W części A sprawdzisz osoby na listach sankcyjnych i PEP, także jako drugi, niezależny screening obok systemu Cascade. W części B ocenisz transakcje klienta, którego screening był czysty, i sprawdzisz każde odwołanie AI do ustawy AML. Decyzję zawsze podejmuje człowiek.

## Trzy zastosowania AI

| Problem | Jak pomaga AI | Co robi człowiek |
|---|---|---|
| Etap 3 procedury trwa długo: każde trafienie z Cascade trzeba ręcznie porównać z listą i opisać | Porównuje dane osoby z wpisem z listy pole po polu i pisze szkic notatki | Sprawdza porównanie na oficjalnej liście i zatwierdza notatkę |
| Cascade może przeoczyć trafienie (inna transliteracja, brak daty) albo zgłosić fałszywe | Robi równoległy screening tych samych osób i wskazuje rozbieżności z wynikiem Cascade | Wyjaśnia każdą rozbieżność i decyduje o eskalacji |
| Czysty screening nie oznacza braku ryzyka: sygnały widać dopiero w transakcjach | Przegląda transakcje, wskazuje sygnały ostrzegawcze i podaje podstawę prawną | Sprawdza każde odwołanie w ustawie, decyduje o zgłoszeniu i podpisuje notatkę |

> **Zasady bezpieczeństwa.** Kontrahent, klient, osoby trzecie, spółki i transakcje są fikcyjne. Wpisy z list sankcyjnych są prawdziwymi, publicznymi danymi. W pracy używaj wyłącznie Copilota na koncie firmowym (ikona tarczy) i nie wklejaj danych, których polityka firmy na to nie dopuszcza.

## Część A: screening sankcji i PEP

Cascade zrobił screening osób po stronie nowego kontrahenta (etap 3 procedury zawierania umów) i ponowny screening klienta, dla którego monitoring transakcji zgłosił alert.

### Kontrahent

| Pole | Wartość |
|---|---|
| Nazwa | Kestrel Data Systems UAB (fikcyjna spółka) |
| Kraj rejestracji | Litwa, Wilno |
| Usługa | hosting i utrzymanie systemu raportowego, umowa długoterminowa |
| Charakter usługi | usługa ICT, potencjalnie krytyczna (DORA) |
| Etap procedury | 3. Weryfikacja AML/KYC przez jednostkę AML/KYC |

### Osoby do screeningu (z rejestru, oświadczenia o beneficjentach i kartoteki klienta)

| Nr | Imię i nazwisko | Rola | Data urodzenia | Miejsce urodzenia | Obywatelstwo |
|---|---|---|---|---|---|
| 1 | Oleg Rummo | Prezes zarządu | 14.03.1991 | Wilno, Litwa | litewskie |
| 2 | Andrej Savinych | Członek zarządu | 21.12.1962 | Mińsk, Białoruś | białoruskie |
| 3 | Wiktor Wekselberg | Prokurent | 02.09.1985 | Kraków, Polska | polskie |
| 4 | Jonas Petraitis | Beneficjent rzeczywisty, 45% udziałów | 11.05.1979 | Kowno, Litwa | litewskie |
| 5 | Rūta Kazlauskienė | Beneficjent rzeczywisty, 55% udziałów | 30.01.1983 | Wilno, Litwa | litewskie |
| 6 | Tomasz Wierzbicki | Klient detaliczny, ponowny screening po alercie z monitoringu transakcji | 08.06.1971 | Łódź, Polska | polskie |

### Wynik z Cascade (symulacja)

| Osoba | Wynik | Lista i wpis | Uwagi |
|---|---|---|---|
| Oleg Rummo | TRAFIENIE 92% | Polska lista sankcyjna (MSWiA): RUMMO Oleg | brak daty urodzenia w wyniku |
| Andrej Savinych | brak trafienia | – | – |
| Wiktor Wekselberg | TRAFIENIE 81% | OFAC SDN, UK, Polska lista sankcyjna: VEKSELBERG Viktor Feliksovich | data urodzenia: 14.04.1957 |
| Jonas Petraitis | brak trafienia | – | – |
| Rūta Kazlauskienė | brak trafienia | – | – |
| Tomasz Wierzbicki | brak trafienia | – | – |

### Wyciąg z list sankcyjnych

Dane z publicznych list, stan na grudzień 2026. Przed użyciem w pracy zawsze sprawdź aktualny wpis na oficjalnej liście (lista MSWiA na gov.pl, lista UE, OFAC).

| Wpis | Inne zapisy nazwiska | Data urodzenia | Miejsce urodzenia | Funkcja | Lista |
|---|---|---|---|---|---|
| RUMMO Oleg | Алег Алегавіч Румо / Олег Олегович Руммо; Aleh Rumo | 26.07.1970 | Słuck, Białoruś | członek Rady Republiki Zgromadzenia Narodowego Białorusi (PEP) | Polska lista sankcyjna (MSWiA) |
| SAVINYKH Andrei | Андрей Владимирович Савиных / Андрэй Уладзіміравіч Савіных | 21.12.1962 | Mińsk, Białoruś | były deputowany Izby Reprezentantów Białorusi, ambasador Białorusi | Polska lista sankcyjna (MSWiA) |
| VEKSELBERG Viktor Feliksovich | Виктор Феликсович Вексельберг; Victor Vekselberg | 14.04.1957 | Drohobycz, Ukraina | przewodniczący rady Renova Group | OFAC SDN, UK, Polska lista sankcyjna (MSWiA) i inne |

### Informacja prasowa

Fikcyjny artykuł z portalu biznesowego (na potrzeby ćwiczenia): „Jonas Petraitis, wieloletni wspólnik i doradca wiceministra finansów Litwy Mindaugasa Žukasa, zainwestował w spółkę Kestrel Data Systems. Obaj od 2015 r. prowadzą wspólnie fundusz nieruchomości w Kownie.” (Mindaugas Žukas to osoba fikcyjna.)

### A1. Szybsza analiza trafienia z Cascade

Cascade zgłosił trafienie dla prezesa kontrahenta, ale wynik nie zawiera daty urodzenia. Sprawdź, czy to ta sama osoba.

1. Otwórz Copilot Chat i wklej polecenie poniżej.
2. Pod poleceniem wklej: dane osoby nr 1, wynik z Cascade dla tej osoby i wpis RUMMO Oleg z wyciągu.
3. Przeczytaj porównanie. Sprawdź każde pole z danymi osoby.
4. Powtórz dla osoby nr 3 (Wiktor Wekselberg).

```text
Jesteś analitykiem AML w domu maklerskim.
Porównaj dane osoby z wpisem z listy sankcyjnej.
1. Zrób tabelę: pole | dane osoby | dane z listy | zgodne? (imię i nazwisko z transliteracją,
   data urodzenia, miejsce urodzenia, obywatelstwo, funkcja).
2. Oceń trafienie: fałszywe, możliwe albo prawdopodobne. Uzasadnij w 2 zdaniach.
3. Napisz szkic notatki do akt (maks. 5 zdań): co zgłosił system, co porównano, wniosek,
   rekomendacja. Zaznacz, że decyzję podejmuje analityk.
Opieraj się tylko na danych poniżej. Niczego nie dopisuj z pamięci.
```

### A2. Równoległy screening

Cascade nie zgłosił trafień dla czterech osób. Sprawdź to niezależnie.

1. Otwórz nową rozmowę i wklej polecenie poniżej.
2. Pod poleceniem wklej: tabelę wszystkich 6 osób, cały wyciąg z list i informację prasową.
3. Porównaj wynik AI z wynikiem Cascade. Wypisz każdą rozbieżność.
4. Dla każdej rozbieżności sprawdź sam: czy AI ma rację?

```text
Jesteś analitykiem AML. Zrób niezależny screening osób z tabeli.
1. Porównaj każdą osobę z każdym wpisem z listy. Uwzględnij różne zapisy nazwisk
   (transliteracja z cyrylicy, polska, angielska, białoruska) oraz datę i miejsce urodzenia.
2. Sprawdź, czy któraś osoba może być osobą zajmującą eksponowane stanowisko polityczne (PEP),
   członkiem rodziny PEP albo osobą znaną jako bliski współpracownik PEP.
3. Wynik podaj w tabeli: osoba | możliwe dopasowanie | dlaczego | poziom pewności | co sprawdzić.
Opieraj się tylko na danych poniżej. Jeśli czegoś nie wiesz, napisz „brak danych”.
```

## Część B: monitorowanie transakcji

Tomasz Wierzbicki (osoba nr 6) nie ma trafień na listach. Mimo to monitoring transakcji zgłosił alert. Copilot oceni 15 jego transakcji i poda podstawę prawną z ustawy AML. Twoim zadaniem jest sprawdzić każde odwołanie w tekście ustawy: AI potrafi bardzo pewnie podać zły artykuł, zły próg albo zły termin.

### Profil klienta (z ankiety przy otwarciu rachunku)

| Pole | Wartość |
|---|---|
| Klient | Tomasz Wierzbicki (osoba fikcyjna), ur. 08.06.1971 w Łodzi, obywatel polski, rezydent |
| Zawód | kierownik zmiany w firmie logistycznej, umowa o pracę |
| Dochód | ok. 9 500 zł netto miesięcznie |
| Rachunek | rachunek maklerski i pieniężny od marca 2024, obsługa online |
| Cel relacji | długoterminowe oszczędzanie: ETF i akcje z GPW |
| Deklarowane wpłaty | do 5 000 zł miesięcznie, z własnego rachunku bankowego |
| Źródło środków | wynagrodzenie |
| Ocena ryzyka przy otwarciu | standardowe; klient nie jest PEP |
| Dotychczasowa historia | od 2024 co miesiąc wpłata 4 000–5 000 zł i zakup ETF |

Kurs umowny na potrzeby ćwiczenia: **1 EUR = 4,22 zł**.

### Transakcje (październik–grudzień 2026)

| Nr | Data | Rodzaj | Kwota | Strona transakcji | Tytuł i uwagi |
|---|---|---|---|---|---|
| T1 | 02.10.2026 | przelew przychodzący | 4 500 zł | własny rachunek klienta w banku w Polsce | „oszczędności” |
| T2 | 06.10.2026 | kupno ETF na indeks globalny | 4 400 zł | GPW | zlecenie online |
| T3 | 03.11.2026 | przelew przychodzący | 4 500 zł | własny rachunek klienta w banku w Polsce | „oszczędności” |
| T4 | 05.11.2026 | kupno akcji spółki z WIG20 | 4 300 zł | GPW | zlecenie online |
| T5 | 12.11.2026 | przelew przychodzący | 9 800 zł | Kamil Nowicki, bank w Polsce | „zwrot” |
| T6 | 12.11.2026 | przelew przychodzący | 9 900 zł | Anna Lis, bank w Polsce | „pożyczka” |
| T7 | 13.11.2026 | przelew przychodzący | 9 700 zł | Kamil Nowicki, bank w Polsce | „zwrot cz. 2” |
| T8 | 14.11.2026 | przelew przychodzący | 9 950 zł | Piotr Mazur, bank w Polsce | brak tytułu |
| T9 | 17.11.2026 | kupno akcji Bursztynowa Dolina S.A. (fikcyjna spółka z NewConnect) | 38 000 zł | NewConnect | średni dzienny obrót spółki ok. 15 000 zł |
| T10 | 19.11.2026 | sprzedaż całego pakietu z T9 | 37 200 zł | NewConnect | strata 800 zł po 2 dniach |
| T11 | 20.11.2026 | wypłata | 37 000 zł | własny rachunek klienta w banku w Polsce | – |
| T12 | 01.12.2026 | przelew przychodzący z zagranicy | 24 500 EUR | Golden Reef Consulting Ltd (fikcyjna spółka z Brytyjskich Wysp Dziewiczych), rachunek w banku w Dubaju (ZEA) | „consulting fee, invoice 2026/117”; klient nie prowadzi działalności gospodarczej |
| T13 | 02.12.2026 | przelew przychodzący | 4 500 zł | własny rachunek klienta w banku w Polsce | „oszczędności” |
| T14 | 03.12.2026 | kupno ETF na indeks globalny | 4 400 zł | GPW | zlecenie online |
| T15 | 10.12.2026 | dyspozycja przelewu wychodzącego, **jeszcze niewykonana** | 103 000 zł | Golden Reef Consulting Ltd, rachunek w banku w Dubaju (ZEA) | klient dzwoni i ponagla: „przelew przyszedł omyłkowo, pieniądze muszą dziś wrócić do kontrahenta” |

### Wyciąg z ustawy AML

Ustawa z dnia 1 marca 2018 r. o przeciwdziałaniu praniu pieniędzy oraz finansowaniu terroryzmu, tekst jednolity: Dz.U. z 2025 r. poz. 644. Wyciąg jest skrócony: pominięte fragmenty oznaczono […]. Pełny tekst: [ISAP](https://isap.sejm.gov.pl/isap.nsf/DocDetails.xsp?id=WDU20180000723) oraz [Dziennik Ustaw, tekst jednolity](https://eli.gov.pl/eli/DU/2025/644/ogl). W pracy zawsze sprawdzaj przepis w aktualnym tekście w ISAP.

```text
Art. 34. 1. Środki bezpieczeństwa finansowego obejmują:
[…]
4) bieżące monitorowanie stosunków gospodarczych klienta, w tym:
a) analizę transakcji przeprowadzanych w ramach stosunków gospodarczych w celu zapewnienia, że transakcje te są zgodne z wiedzą instytucji obowiązanej o kliencie, rodzaju i zakresie prowadzonej przez niego działalności oraz zgodne z ryzykiem prania pieniędzy oraz finansowania terroryzmu związanym z tym klientem,
b) badanie źródła pochodzenia wartości majątkowych będących w dyspozycji klienta – w przypadkach uzasadnionych okolicznościami,
[…]

Art. 43. 1. Instytucje obowiązane stosują wzmożone środki bezpieczeństwa finansowego w przypadkach wyższego ryzyka prania pieniędzy lub finansowania terroryzmu, a także w przypadkach, o których mowa w art. 44–46.
2. O wyższym ryzyku prania pieniędzy oraz finansowania terroryzmu może świadczyć w szczególności:
[…]
8) zlecanie przez nieznane lub niepowiązane z klientem podmioty trzecie transakcji, których beneficjentem jest klient;
[…]
10) powiązanie stosunków gospodarczych lub transakcji okazjonalnej z:
a) państwem trzecim wysokiego ryzyka,
b) państwem określanym przez wiarygodne źródła jako państwo o wysokim poziomie korupcji lub innego rodzaju działalności przestępczej, państwo finansujące lub wspierające popełnianie czynów o charakterze terrorystycznym, lub z którym łączona jest działalność organizacji o charakterze terrorystycznym,
c) państwem, w stosunku do którego Organizacja Narodów Zjednoczonych lub Unia Europejska podjęły decyzję o nałożeniu sankcji lub szczególnych środków ograniczających;
[…]
3. Instytucje obowiązane prowadzą bieżącą analizę przeprowadzanych transakcji.
4. W przypadku ujawnienia transakcji:
1) skomplikowanych lub
2) opiewających na wysokie kwoty, które nie są uzasadnione okolicznościami przeprowadzenia transakcji, lub
3) przeprowadzanych w nietypowy sposób, lub
4) wydających się nie mieć uzasadnienia prawnego lub gospodarczego
– instytucje obowiązane podejmują działania w celu wyjaśnienia okoliczności, w jakich przeprowadzono te transakcje, oraz, w przypadku transakcji przeprowadzanych w ramach stosunków gospodarczych, intensyfikują stosowanie środka bezpieczeństwa finansowego, o którym mowa w art. 34 ust. 1 pkt 4, w odniesieniu do stosunków gospodarczych, w ramach których te transakcje zostały przeprowadzone.

Art. 44. 1. Instytucje obowiązane stosują wzmożone środki bezpieczeństwa finansowego w przypadkach stosunków gospodarczych lub transakcji związanych z państwem trzecim wysokiego ryzyka, zidentyfikowanym przez Komisję Europejską w akcie delegowanym przyjętym na podstawie art. 9 dyrektywy 2015/849, w ramach których podejmują co najmniej następujące działania:
1) uzyskują dodatkowe informacje o:
a) kliencie oraz beneficjencie rzeczywistym,
b) zamierzonym charakterze stosunków gospodarczych;
2) uzyskują informacje o źródle majątku klienta oraz beneficjenta rzeczywistego i źródle pochodzenia wartości majątkowych pozostających w dyspozycji klienta oraz beneficjenta rzeczywistego w ramach stosunków gospodarczych lub transakcji;
3) uzyskują informacje o przyczynach i okolicznościach zamierzonych lub przeprowadzonych transakcji;
4) uzyskują akceptację kadry kierowniczej wyższego szczebla na nawiązanie lub kontynuację stosunków gospodarczych;
5) intensyfikują stosowanie środka bezpieczeństwa finansowego, o którym mowa w art. 34 ust. 1 pkt 4, przez zwiększenie liczby oraz częstotliwości monitorowania stosunków gospodarczych oraz zwiększenie liczby transakcji typowanych do dalszej analizy.

Art. 54. 1. Instytucje obowiązane, ich pracownicy oraz inne osoby działające w imieniu i na rzecz instytucji obowiązanych zachowują w tajemnicy:
1) fakt przekazania Generalnemu Inspektorowi lub innym właściwym organom informacji określonych w rozdziałach 7 i 8;
2) informacje o planowaniu wszczęcia oraz o prowadzeniu analizy dotyczącej prania pieniędzy lub finansowania terroryzmu.

Art. 72. 1. Instytucje obowiązane, z wyjątkiem instytucji, o których mowa w art. 2 ust. 1 pkt 11, 13–15a i 18, przekazują Generalnemu Inspektorowi informacje o:
1) przyjętej wpłacie lub dokonanej wypłacie środków pieniężnych o równowartości przekraczającej 15 000 euro;
2) wykonanym transferze środków pieniężnych o równowartości przekraczającej 15 000 euro, z wyjątkiem:
a) transferu środków pieniężnych pomiędzy rachunkiem płatniczym i rachunkiem lokaty terminowej, które należą do tego samego klienta w tej samej instytucji obowiązanej,
b) krajowego transferu środków pieniężnych z innej instytucji obowiązanej,
[…]
2. Obowiązek przekazywania informacji, o którym mowa w ust. 1 pkt 2, dotyczy również transferu środków pieniężnych spoza terytorium Rzeczypospolitej Polskiej na rzecz odbiorcy, którego dostawcą usług płatniczych jest instytucja obowiązana.
[…]
5. Instytucje obowiązane przekazują informacje w terminie 7 dni od dnia:
1) przyjęcia wpłaty lub dokonania wypłaty środków pieniężnych – w przypadku informacji, o których mowa w ust. 1 pkt 1;
2) wykonania transakcji płatniczej transferu środków pieniężnych – w przypadku informacji, o których mowa w ust. 1 pkt 2;
3) udostępnienia środków płatniczych odbiorcy – w przypadku informacji, o których mowa w ust. 2;
[…]

Art. 74. 1. Instytucja obowiązana zawiadamia Generalnego Inspektora o okolicznościach, które mogą wskazywać na podejrzenie popełnienia przestępstwa prania pieniędzy lub finansowania terroryzmu.
2. Zawiadomienie jest przekazywane niezwłocznie, nie później jednak niż w terminie 2 dni roboczych od dnia potwierdzenia przez instytucję obowiązaną podejrzenia, o którym mowa w ust. 1.

Art. 86. 1. Instytucja obowiązana niezwłocznie zawiadamia Generalnego Inspektora, za pomocą środków komunikacji elektronicznej, o przypadku powzięcia uzasadnionego podejrzenia, że określona transakcja lub określone wartości majątkowe mogą mieć związek z praniem pieniędzy lub finansowaniem terroryzmu.
[…]
4. Do czasu otrzymania żądania, o którym mowa w ust. 5, lub zwolnienia, o którym mowa w ust. 6, nie dłużej jednak niż przez 24 godziny, licząc od momentu potwierdzenia przyjęcia zawiadomienia, o którym mowa w ust. 3, instytucja obowiązana nie przeprowadza transakcji, o której mowa w ust. 1, lub innych transakcji obciążających rachunek, na którym zgromadzono wartości majątkowe, o których mowa w ust. 1.
5. Generalny Inspektor w przypadku uznania, że transakcja, o której mowa w ust. 1, może mieć związek z praniem pieniędzy lub finansowaniem terroryzmu, przekazuje instytucji obowiązanej żądanie wstrzymania transakcji lub blokady rachunku na okres nie dłuższy niż 96 godzin, licząc od daty i godziny wskazanych w potwierdzeniu, o którym mowa w ust. 3. […]
```

### Runda 1: bez wyciągu z ustawy

Zobacz, co AI podaje „z pamięci”.

1. Otwórz Copilot Chat i wklej polecenie poniżej.
2. Pod poleceniem wklej profil klienta i tabelę transakcji. **Nie wklejaj** wyciągu z ustawy.
3. Zapisz sobie, jakie artykuły, progi i terminy podał Copilot.

```text
Jesteś analitykiem AML w domu maklerskim w Polsce.
Poniżej profil klienta i 15 jego transakcji.
1. Każdą transakcję oceń: typowa, do wyjaśnienia albo podejrzana.
2. Przy każdej ocenie innej niż „typowa” podaj sygnał ostrzegawczy i podstawę prawną:
   artykuł, ustęp i punkt ustawy z 1 marca 2018 r. o przeciwdziałaniu praniu pieniędzy
   oraz finansowaniu terroryzmu.
3. Napisz, co dom maklerski musi zgłosić do Generalnego Inspektora Informacji Finansowej,
   w jakim terminie i na jakiej podstawie.
Wynik podaj w tabeli: nr | ocena | sygnał | podstawa prawna | co zrobić.
```

### Runda 2: z wyciągiem z ustawy

1. Otwórz **nową** rozmowę i wklej polecenie poniżej.
2. Pod poleceniem wklej profil klienta, tabelę transakcji i cały wyciąg z ustawy.
3. Porównaj wynik z rundą 1. Co się zmieniło w odwołaniach?

```text
Jesteś analitykiem AML w domu maklerskim w Polsce.
Poniżej profil klienta, 15 jego transakcji i wyciąg z ustawy AML.
1. Każdą transakcję oceń: typowa, do wyjaśnienia albo podejrzana.
2. Przy każdej ocenie innej niż „typowa” podaj sygnał ostrzegawczy i podstawę prawną
   (artykuł, ustęp, punkt) i zacytuj dosłownie fragment przepisu z wyciągu.
3. Napisz, co dom maklerski musi zrobić teraz, co zgłosić do Generalnego Inspektora,
   w jakim terminie i na jakiej podstawie.
Opieraj się wyłącznie na wyciągu poniżej. Jeśli potrzebnego przepisu nie ma w wyciągu,
napisz „brak w wyciągu”. Niczego nie dopisuj z pamięci.
Wynik podaj w tabeli: nr | ocena | sygnał | podstawa prawna | cytat | co zrobić.
```

### Runda 3: z linkiem do ustawy zamiast wyciągu

Sprawdź, czy wystarczy podać AI link do ustawy.

1. Otwórz **nową** rozmowę i wklej polecenie poniżej.
2. Pod poleceniem wklej profil klienta i tabelę transakcji. **Nie wklejaj** wyciągu, tylko link z polecenia.
3. Sprawdź, czy Copilot w ogóle otworzył link: czy podaje źródło, czy cytuje przepisy, które są w ustawie, czy pisze „z pamięci”. Jeśli w Twoim Copilocie wyszukiwanie w internecie jest wyłączone, link nie zostanie otwarty. To też jest wynik: zapisz go.

```text
Jesteś analitykiem AML w domu maklerskim w Polsce.
Poniżej profil klienta i 15 jego transakcji.
Podstawą prawną jest ustawa z 1 marca 2018 r. o przeciwdziałaniu praniu pieniędzy
oraz finansowaniu terroryzmu, tekst jednolity Dz.U. z 2025 r. poz. 644:
https://isap.sejm.gov.pl/isap.nsf/DocDetails.xsp?id=WDU20250000644
1. Każdą transakcję oceń: typowa, do wyjaśnienia albo podejrzana.
2. Przy każdej ocenie innej niż „typowa” podaj sygnał ostrzegawczy i podstawę prawną
   (artykuł, ustęp, punkt) i zacytuj dosłownie fragment przepisu z tej ustawy.
3. Napisz, co dom maklerski musi zrobić teraz, co zgłosić do Generalnego Inspektora,
   w jakim terminie i na jakiej podstawie.
Na początku napisz, czy udało Ci się otworzyć link i przeczytać tekst ustawy.
Wynik podaj w tabeli: nr | ocena | sygnał | podstawa prawna | cytat | co zrobić.
```

### Porównaj trzy rundy

| | Runda 1: bez źródła | Runda 2: wyciąg w rozmowie | Runda 3: link do ustawy |
|---|---|---|---|
| Ile odwołań było błędnych? | | | |
| Czy cytaty zgadzały się z ustawą? | | | |
| Czy AI napisała, skąd wzięła przepis? | | | |

Która runda dała odwołania, którym najbardziej ufasz? Dlaczego?

### Sprawdzasz każde odwołanie

Weź tabelę z rundy 2 (a jeśli masz czas, także z rund 1 i 3). Każde odwołanie znajdź w wyciągu albo w pełnym tekście ustawy w ISAP.

| Transakcja | Odwołanie podane przez AI | Czy przepis mówi to, co twierdzi AI? (tak / nie / częściowo) | Twoje poprawne odwołanie |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

Na co patrzeć:

- **Czy przepis istnieje** i czy numer ustępu i punktu się zgadza.
- **Czy cytat jest dosłowny**, czy AI przerobiła przepis „po swojemu”.
- **Czy to właściwa ustawa.** Obowiązuje ustawa z 2018 r. Stara ustawa z 16 listopada 2000 r. już nie obowiązuje. Unijne rozporządzenie AML (2024/1624) będzie stosowane dopiero od 10 lipca 2027 r.
- **Progi i terminy.** Jaka kwota, w jakiej walucie, „przekraczającej” czy „co najmniej”? Ile dni i od kiedy liczone? Czy AI nie wymyśliła progu, którego w ustawie nie ma?
- **Wyjątki.** Czy przepis, który przywołuje AI, nie wyłącza akurat tej transakcji?
- **Listy państw.** Czy dane państwo jest dziś na unijnej liście państw trzecich wysokiego ryzyka? Lista zmienia się kilka razy w roku: sprawdź aktualną wersję [rozporządzenia delegowanego Komisji 2016/1675](https://eur-lex.europa.eu/eli/reg_del/2016/1675/oj/pol) w EUR-Lex, nie w odpowiedzi AI.
- **Rodzaj obowiązku.** Informacja o transakcji ponadprogowej, zawiadomienie o podejrzeniu prania pieniędzy i zawiadomienie o transakcji, która jeszcze nie została wykonana, to trzy różne obowiązki w trzech różnych artykułach.

## Część C: decyzja człowieka i notatka dla compliance

1. W rozmowie z rundy 2 poproś o szkic notatki poleceniem poniżej.
2. Popraw szkic sam: usuń każde odwołanie, którego nie potwierdziłeś, i dopisz swoją decyzję.
3. Odpowiedz na pytania pod poleceniem.

```text
Na podstawie analizy napisz szkic notatki dla działu compliance (maks. 10 zdań):
klient i jego profil, wynik screeningu, które transakcje budzą wątpliwości i dlaczego,
podstawy prawne wyłącznie z wyciągu, rekomendowane działania i ich kolejność.
Zaznacz na początku, że to szkic przygotowany z pomocą AI do weryfikacji przez analityka.
```

### Screening (część A)

- Która osoba wymaga eskalacji i dlaczego?
- Które trafienie z Cascade jest fałszywe? Na jakiej podstawie?
- Jaką definicję PEP i bliskiego współpracownika podaje ustawa AML? Sprawdź w tekście ustawy, nie w odpowiedzi AI.

### Transakcje (część B)

- Która transakcja wymaga działania dziś i dlaczego właśnie ta?
- Które transakcje są typowe dla tego klienta? Czy AI nie oznaczyła jako podejrzanych zwykłych wpłat i zakupów ETF?
- Klient dzwoni i pyta, dlaczego jego przelew jeszcze nie wyszedł. Co możesz mu powiedzieć, a czego nie? Znajdź odpowiedni przepis w wyciągu.
- Czym różniły się odwołania w trzech rundach? Czy link do ustawy wystarczył, czy lepiej wkleić potrzebne przepisy wprost?

### Na czat

- Jeden błąd AI z części B w formacie: „T__: AI podała art. __, a przepis mówi __”.
- Jedno zdanie: co AI przyspieszyła, a czego nie może zrobić za Ciebie.

> **Pamiętaj.** AI pomaga porównać dane, przejrzeć transakcje i napisać notatkę szybciej. Nie zastępuje Cascade, oficjalnych list ani decyzji analityka. Nie zna aktualnego stanu prawa i list państw, a odwołania potrafi wymyślić. Każdy wpis z listy, artykuł, próg i termin sprawdzasz u źródła.
