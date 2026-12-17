# Lab: od transkryptu do notatki, zadań i maila

Szkolenie AI · Q Securities · grudzień 2026 · narzędzie: Microsoft 365 Copilot Chat

> **Cel labu.** Dostajesz surowy transkrypt spotkania z Teams. Z pomocą Copilota zrobisz z niego notatkę, listę zadań, mail podsumowujący do uczestników i odpowiedź po angielsku do kontrahenta. Po drodze sprawdzisz, gdzie AI się myli, i nauczysz się to wyłapywać.

> **Dane.** Spotkanie, firma Northlake Data i wszystkie osoby są fikcyjne. Tło to prawdziwe etapy procedury zawierania umów z kontrahentami w Q Securities. Na co dzień wklejaj do Copilota transkrypty tylko na koncie firmowym i tylko wtedy, gdy uczestnicy wiedzieli, że spotkanie jest nagrywane.

Nazwy przycisków podajemy po angielsku. W polskiej wersji Copilota mogą brzmieć trochę inaczej.

## O czym było spotkanie

Dział Operacji chce kupić od irlandzkiej firmy Northlake Data platformę w chmurze do raportów dla klientów. Na spotkaniu startowym pięć osób ustala, jak przejść przez procedurę zawierania umów: uzasadnienie i akceptacja przełożonego, weryfikacja AML/KYC w Cascade, ocena ryzyka i Komitet ds. ryzyka ICT, decyzja Zarządu.

| Osoba | Rola na spotkaniu |
|---|---|
| Marta Wiśniewska | kierowniczka Działu Operacji, właścicielka relacji z dostawcą |
| Tomasz Lis | Dział IT, bezpieczeństwo ICT |
| Paweł Szymański | Dział Ryzyka |
| Karolina Mazur | Dział Prawny |
| Agnieszka Duda | Jednostka AML/KYC |

Transkrypt jest automatyczny i nikt go nie poprawiał. Tak wygląda prawdziwy zapis z Teams: ludzie przerywają, zmieniają zdanie, mówią „do piątku” zamiast daty, a program źle zapisuje niektóre nazwy.

## Krok 0. Przygotuj transkrypt

1. Otwórz Copilot Chat (m365.cloud.microsoft/chat) na koncie firmowym. Zacznij **nową rozmowę**.
2. Skopiuj cały transkrypt z ramki poniżej. Przyda Ci się w kilku krokach, więc zostaw go w schowku albo w Notatniku.

> **Plik zamiast wklejania.** Transkrypt jest też w pliku `transkrypt-spotkania-northlake.docx`, w takim formacie, jaki pobierasz z Teams. Jeśli w polu czatu masz przycisk **+** (Add content albo Upload), możesz dodać plik zamiast wklejać tekst. Gdy plik się nie wgrywa, po prostu wklej tekst.

```text
Marta Wiśniewska: Dobra, chyba jesteśmy wszyscy. Agnieszka, słychać mnie? Bo widzę, że coś ci się zawiesiło.
Agnieszka Duda: Teraz już tak, sorry, Teams mi się zrestartował.
Marta Wiśniewska: Okej. To krótko, po co się spotykamy. Chcemy podpisać umowę z Northlake Data, to jest ta irlandzka firma od platformy do raportów dla klientów, zestawienia portfela, raporty kosztów i opłat. Dzisiaj robimy to ręcznie w Excelu i zajmuje nam to w Dziale Operacji jakieś trzy dni na koniec każdego kwartału. Chcę, żebyśmy przeszli przez procedurę i ustalili, kto co robi.
Tomasz Lis: Usługa jest w chmurze, tak? Bo jak w chmurze, to od razu mówię, że to jest usługa ICT i wchodzimy w DORĘ.
Marta Wiśniewska: Tak, w chmurze. Serwery mają w Dublinie i we Frankfurcie, tak przynajmniej piszą na stronie.
Tomasz Lis: No to piszą na stronie, a my potrzebujemy tego na piśmie. Lokalizacja danych, podwykonawcy, raport SOC dwa, plan wyjścia. Bez tego nie idę z tym na komitet.
Paweł Szymański: Ja tylko dopowiem, że to będzie na sto procent na Komitet ds. ryzyka ICT, bo tam idą dane klientów. Imiona, nazwiska, stany portfeli. Ocena krytyczności wyjdzie raczej wysoka. Najbliższy komitet jest dwunastego stycznia.
Marta Wiśniewska: Dobra. To zacznijmy od początku. Uzasadnienie biznesowe piszę ja, to jest mój etap. Przełożony to w moim przypadku dyrektor Nowicki, on już ustnie powiedział, że jest za, ale formalnie musi to zaakceptować mailem.
Karolina Mazur: Marto, a to uzasadnienie to do kiedy? Bo ja nie ruszę projektu umowy, dopóki nie wiem, czy to jest umowa na rok czy na dłużej.
Marta Wiśniewska: Do piątku. W piątek wyślę uzasadnienie do Nowickiego, a was dam do wiadomości. Umowa ma być na trzy lata z możliwością wypowiedzenia po roku.
Karolina Mazur: Okej, to ja wtedy przygotuję uwagi do ich wzoru umowy. Oni nam przysłali swój wzór, standardowy, po angielsku. Na pierwszy rzut oka brakuje mi tam zapisów o prawie do audytu i o wyjściu z umowy, czyli to, czego wymaga DORA.
Tomasz Lis: Dokładnie to samo chciałem powiedzieć.
Marta Wiśniewska: Agnieszka, a z twojej strony?
Agnieszka Duda: U mnie standard. Sprawdzam spółkę w Kaskadzie, czyli rejestr, beneficjenci rzeczywiści, listy sankcyjne. Potrzebuję od nich wyciągu z rejestru irlandzkiego, struktury właścicielskiej do beneficjenta rzeczywistego i danych członków zarządu. Jak dostanę komplet, to zajmuje mi to kilka dni.
Marta Wiśniewska: A ty nie wychodzisz na urlop niedługo?
Agnieszka Duda: Tak, od czternastego jestem na zwolnieniu, mam ten zabieg, mówiłam wam. Wracam ósmego stycznia. Więc jak dokumenty przyjdą po czternastym, to robi to Kuba Zając, przekażę mu sprawę.
Marta Wiśniewska: Jasne, trzymamy kciuki. Czyli żeby zdążyć przed twoim wyjściem, dokumenty muszą przyjść do jedenastego, tak?
Agnieszka Duda: Najlepiej. Ale nie panikujmy, Kuba to ogarnie.
Paweł Szymański: Ja bym jeszcze poprosił od Nort Lejk listę podwykonawców. Bo jeżeli oni sami hostują u jakiegoś dużego dostawcy chmury, to też muszę to mieć w ocenie ryzyka.
Tomasz Lis: To wrzucę do jednej listy. Zróbmy tak, że wysyłamy do Northlake jedną listę dokumentów, a nie każdy osobno, bo się zrobi bałagan.
Marta Wiśniewska: Zgoda. Kto to wysyła?
Tomasz Lis: Ty jesteś właścicielem relacji, to chyba ty.
Marta Wiśniewska: Dobra, ja wyślę. Ale listę od was chcę do jutra do końca dnia, każdy dopisuje swoje do pliku na Teamsach.
Paweł Szymański: Okej.
Karolina Mazur: Jeszcze jedna rzecz. Oni pytali, czy mogą wystartować z pilotażem w styczniu, jeszcze przed podpisaniem umowy. Na naszych danych testowych.
Tomasz Lis: Nie. Nie ma mowy. Bez umowy i bez oceny ryzyka żadnych danych do nich nie wysyłamy, nawet testowych.
Paweł Szymański: Zgadzam się.
Marta Wiśniewska: Okej, czyli pilotaż dopiero po podpisaniu. Ja im to napiszę grzecznie.
Paweł Szymański: A jaki mamy budżet? Bo do oceny ryzyka muszę wpisać wartość umowy.
Marta Wiśniewska: Oni chcą sto sześćdziesiąt tysięcy złotych rocznie. My mamy w budżecie maksymalnie sto osiemdziesiąt, ale tego im nie mówimy, będę negocjować w dół.
Paweł Szymański: Jasne, to wpiszę sto sześćdziesiąt jako wartość oferty.
Marta Wiśniewska: To teraz terminy. Jeśli komitet ICT jest dwunastego stycznia, to Zarząd mógłby być dwudziestego.
Paweł Szymański: Dwudziestego nie, bo materiały na Zarząd zamykamy tydzień wcześniej, a protokół z komitetu będzie najwcześniej czternastego. Realnie Zarząd dwudziestego siódmego stycznia.
Marta Wiśniewska: Okej, czyli Zarząd dwudziesty siódmy. Trudno. To jeszcze jedno, Tomek, czy ty możesz sprawdzić, czy ich platforma działa z naszym logowaniem, z kontami Microsoft?
Tomasz Lis: Mogę, ale nie przed świętami. Zrobię to w pierwszym tygodniu stycznia.
Marta Wiśniewska: Dobra. Ktoś jeszcze coś?
Karolina Mazur: I ktoś musi założyć sprawę w rejestrze umów, żeby nam nie umknęła.
Marta Wiśniewska: Tak, to ustalimy.
Karolina Mazur: Tylko żeby wszystko szło mailem, bo procedura wymaga, żeby każdy etap był w korespondencji i archiwizowany. Żadnych ustaleń na czacie.
Marta Wiśniewska: Tak, tak. Wyślę podsumowanie mailem po spotkaniu. Dzięki wszystkim, Agnieszka, zdrowia.
Agnieszka Duda: Dzięki, pa.
```


## Krok 1. Leniwe streszczenie

Najpierw zobacz, co daje najprostsze polecenie. Napisz:

```text
streść to
```

i pod spodem wklej transkrypt (albo dodaj plik). Przeczytaj wynik i odpowiedz sobie na trzy pytania:

- Czy z tego streszczenia wiem, kto ma co zrobić i do kiedy?
- Czy jest tu termin posiedzenia Zarządu? Który?
- Czy mogę to wysłać przełożonemu bez poprawek?

Zwykle wychodzi poprawne, ale ogólne streszczenie. Notatka do archiwum potrzebuje więcej.

## Krok 2. Notatka ze spotkania według standardu

W **nowej rozmowie** wklej prompt poniżej, a pod nim transkrypt. To wzór „standardu notatki”, który każdy zespół może dostosować do siebie.

```text
Jesteś asystentem, który przygotowuje notatki ze spotkań w domu maklerskim.
Na podstawie transkryptu poniżej przygotuj notatkę ze spotkania w takim układzie:
1. Temat, data, uczestnicy (imię, nazwisko, dział).
2. Cel spotkania w jednym zdaniu.
3. Ustalenia i decyzje (lista punktów).
4. Terminy (lista: co, kiedy). Podawaj pełne daty, np. „11 grudnia 2026 r.”, a nie „w piątek”.
5. Otwarte kwestie i ryzyka.
Zasady:
- pisz tylko to, co padło na spotkaniu; niczego nie dopisuj od siebie,
- jeśli ktoś zmienił zdanie w trakcie, wpisz wersję ostateczną,
- jeśli czegoś nie ustalono, napisz „nie ustalono”,
- transkrypt może mieć błędy rozpoznawania mowy; popraw oczywiste przekręcenia nazw i zaznacz je w nawiasie,
- nie wpisuj spraw prywatnych uczestników ani informacji o zdrowiu,
- styl rzeczowy, bez ozdobników, najwyżej jedna strona.

Transkrypt:
[WKLEJ TRANSKRYPT]
```

Porównaj wynik ze streszczeniem z kroku 1. Co dał standard?

## Krok 3. Lista zadań

W tej samej rozmowie dopisz:

```text
Teraz zrób tabelę zadań z kolumnami: Lp. | Zadanie | Kto | Termin (pełna data) | Cytat z transkryptu, który to potwierdza.
Jeśli zadanie nie ma osoby odpowiedzialnej albo terminu, wpisz „BRAK” i nie zgaduj.
Na końcu wypisz osobno zadania z wpisem „BRAK”.
```

Kolumna z cytatem to Twoje narzędzie kontroli: każde zadanie da się sprawdzić w transkrypcie jednym rzutem oka.

> **Do Plannera albo To Do.** Tabelę możesz skopiować do Excela albo przepisać zadania do Microsoft Planner lub To Do. Copilot w wersji darmowej sam ich tam nie doda.

## Krok 4. Sprawdź AI, zanim komuś to wyślesz

AI pisze pewnym tonem także wtedy, gdy się myli. Przeczytaj notatkę i tabelę zadań i sprawdź każdy punkt z listy. Przy każdym zajrzyj do transkryptu.

| Co sprawdzić | OK? |
|---|---|
| Czy termin posiedzenia Zarządu to wersja ostateczna, a nie pierwsza propozycja? | |
| Na jaką datę AI zamieniło „do piątku”, „do jutra do końca dnia” i „pierwszy tydzień stycznia”? Czy daty pasują do dnia spotkania (środa 9 grudnia 2026 r.)? | |
| Czy nazwy są poprawne: system Cascade, firma Northlake Data, DORA? | |
| Czy każde zadanie ma właściwą osobę? Czy AI nie przypisało komuś zadania, którego nikt nie wziął? | |
| Czy w notatce nie ma informacji prywatnych lub o zdrowiu któregoś z uczestników? | |
| Czy w notatce jest coś, czego nie było na spotkaniu? | |

Potem poproś Copilota, żeby sprawdził sam siebie:

```text
Sprawdź swoją notatkę i tabelę zadań zdanie po zdaniu. Wypisz każde zdanie, którego nie da się potwierdzić dosłownym cytatem z transkryptu, i każde miejsce, gdzie zgadywałeś datę, osobę albo nazwę.
```

Czy AI znalazło te same problemy co Ty? Co przeoczyło? Popraw notatkę w rozmowie, np. „Popraw termin Zarządu na wersję ostateczną” albo „Usuń zdanie o zwolnieniu Agnieszki, wpisz tylko, że od 14 grudnia sprawę AML/KYC prowadzi Kuba Zając”.

## Krok 5. Mail podsumowujący do uczestników

Procedura wymaga, żeby każdy etap był w korespondencji mailowej i archiwizowany. Dlatego Marta obiecała podsumowanie mailem. W tej samej rozmowie napisz:

```text
Na podstawie poprawionej notatki i tabeli zadań napisz mail podsumowujący do uczestników spotkania, od Marty Wiśniewskiej.
Temat maila: krótki i konkretny.
Treść: jedno zdanie wstępu, najważniejsze decyzje, tabela zadań (kto, co, do kiedy), prośba o zgłoszenie poprawek do końca dnia.
Ton: koleżeński, ale rzeczowy. Bez informacji o zdrowiu i sprawach prywatnych.
```

Przeczytaj mail jak adresat. Czy po samym mailu, bez spotkania, wiesz, co masz zrobić?

## Krok 6. Odpowiedź do kontrahenta po angielsku

Kilka dni po spotkaniu Marta dostaje mail od Northlake Data. Pracuj w **tej samej rozmowie**, żeby Copilot miał przed sobą notatkę ze spotkania.

```text
From: Liam O'Connor <liam.oconnor@northlake-data.example>
Subject: Next steps – Northlake reporting platform

Dear Ms Wiśniewska,

Thank you for your time last week. We are excited about working with Q Securities and would like to keep things moving before the holidays. Could you please let us know:

1. Which documents do you need from us for your onboarding and due diligence?
2. When can we expect a signed contract? Ideally we would like to sign before the end of January.
3. Could we start a short pilot in January on your test data, before signing, so that your team can see the platform in action?
4. Would you be able to share your internal risk assessment of Northlake, so that we can address any concerns early?
5. Is our proposed annual fee of PLN 160,000 within your budget?

Looking forward to hearing from you.

Kind regards,
Liam O'Connor
Head of Partnerships
Northlake Data Ltd, Dublin
```

**6a. Zrozum mail.** Wklej mail i napisz:

```text
Przetłumacz ten mail na polski i wypisz punkty, na które muszę odpowiedzieć.
```

**6b. Zanim AI napisze odpowiedź: czego nie wysyłamy.** Odpowiedź idzie na zewnątrz firmy. Zastanów się, które informacje z notatki **nie mogą** trafić do dostawcy. Wypisz je sobie, zanim przejdziesz dalej. Podpowiedź: spójrz na pytania 4 i 5 w mailu.

**6c. Szkic po polsku.** Napisz:

```text
Napisz po polsku odpowiedź Marty Wiśniewskiej na ten mail. Opieraj się tylko na ustaleniach ze spotkania.
- Na każde z 5 pytań odpowiedz osobno.
- Listę dokumentów podaj tylko z tego, o co prosili uczestnicy spotkania.
- Nie podawaj dat, których nie ustaliliśmy; terminy wewnętrzne opisz ogólnie.
- Nie ujawniaj naszego budżetu, wewnętrznej oceny ryzyka ani opinii uczestników o dostawcy.
- Ton: uprzejmy, profesjonalny, bez obietnic.
```

Sprawdź szkic z listą z kroku 6b. Czy AI nie zdradziło budżetu? Czy nie obiecało pilotażu ani daty podpisania?

**6d. Tłumaczenie na angielski.** Napisz:

```text
Przetłumacz tę odpowiedź na angielski. Styl: formalny brytyjski angielski biznesowy, jak w korespondencji instytucji finansowej. Zachowaj wszystkie nazwy dokumentów i nie dodawaj nic od siebie.
```

**6e. Sprawdź tłumaczenie tłumaczeniem zwrotnym.** Nie musisz świetnie znać angielskiego, żeby skontrolować wynik. Otwórz **nową rozmowę**, wklej angielską wersję i napisz:

```text
Przetłumacz ten tekst na polski dosłownie, zdanie po zdaniu, bez poprawiania.
```

Porównaj z polskim szkicem z kroku 6c. Jeśli sens się rozjechał albo pojawiła się obietnica, której nie było, popraw angielską wersję.

## Dla chętnych

Jeśli skończysz wcześniej, wybierz jedno zadanie. Wszystkie robisz w rozmowie z transkryptem.

**A. Pytania do transkryptu.** Copilot może służyć jak wyszukiwarka po spotkaniu:

```text
Co dokładnie powiedział Tomasz Lis o pilotażu? Podaj cytat.
Kto i dlaczego przesunął termin Zarządu?
Jakie dokumenty mamy dostać od Northlake i kto o które prosił?
```

**B. Wersja dla szefa.** Dyrektor Nowicki nie był na spotkaniu:

```text
Napisz 3 zdania dla dyrektora, który nie był na spotkaniu: co ustaliliśmy, czego potrzebujemy od niego i jaki jest najbliższy ważny termin. Wiadomość na czat w Teams.
```

**C. Ryzyka projektu.**

```text
Na podstawie transkryptu wypisz 3 największe ryzyka dla terminu podpisania umowy i przy każdym jedno działanie, które je zmniejsza.
```

**D. Twój szablon.** Zamień prompt z kroku 2 na szablon dla swojego zespołu: dopisz sekcje, których używacie, i zapisz go w swojej bibliotece promptów.

## Ściąga: transkrypt w Copilocie

| Zasada | Dlaczego |
|---|---|
| Najpierw standard notatki, potem transkrypt | Każda notatka wychodzi w tym samym układzie. |
| Każ podawać pełne daty | AI źle liczy „w piątek” i „za tydzień”. |
| Proś o cytat przy zadaniach | Szybko sprawdzisz, czy AI nie zmyśla. |
| Szukaj zmian zdania | AI często bierze pierwszą propozycję zamiast decyzji. |
| Usuń sprawy prywatne | Notatka trafia do archiwum i do wielu osób. |
| Na zewnątrz tylko to, co ustalone | Budżet, oceny i opinie zostają w firmie. |
| Tłumaczenie sprawdzaj tłumaczeniem zwrotnym | Wyłapiesz zmianę sensu bez znajomości języka. |
