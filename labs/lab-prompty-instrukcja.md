# Lab: piszemy prompty w Copilot Chat

Szkolenie AI · Q Securities · grudzień 2026 · narzędzia: Microsoft 365 Copilot Chat, Prompt Cowboy

> **Cel labu.** Ustawisz Copilota pod siebie, a potem napiszesz ten sam tekst kilka razy: najpierw krótkim „leniwym” promptem, potem dobrym promptem, a na końcu z pomocą generatora promptów. Za każdym razem ocenisz wynik i sprawdzisz, co naprawdę zmienia odpowiedź AI.

> **Dane.** Wszystkie sprawy, nazwiska i spółki w tym labie są fikcyjne. Nie wpisuj do Copilota ani do Prompt Cowboy prawdziwych danych klientów.

Nazwy przycisków podajemy po angielsku. W polskiej wersji Copilota mogą brzmieć trochę inaczej.

## Sprawy do ćwiczeń

Wybierz jedną sprawę i pracuj na niej przez cały lab. Jeśli nie wiesz, którą wybrać, weź sprawę A.

**Sprawa A. Mail do klienta o niezrealizowanym zleceniu z limitem**

- Klient: Pan Marek Zieliński, klient indywidualny od 2 lat.
- 10 grudnia złożył zlecenie kupna 200 akcji spółki Nordwind Energia S.A. z limitem ceny 41,50 zł, ważne do końca sesji.
- Najniższy kurs tego dnia wyniósł 42,10 zł, więc zlecenie nie zostało zrealizowane i wygasło po sesji.
- Klient pisze w mailu, że „system nie działał” i jest zdenerwowany.
- Chcemy wyjaśnić przyczynę i zaproponować nowe zlecenie: z innym limitem albo ważne dłużej (do 30 dni).
- Podpis: Zespół Obsługi Klienta, Q Securities.

**Sprawa B. Odpowiedź na pismo klienta (reklamacja prowizji)**

Do biura wpłynęło pismo od klienta. Skopiuj je w całości, przyda się w każdym kroku.

```text
Jan Kowalczyk
ul. Lipowa 14/3, 60-101 Poznań
Nr rachunku inwestycyjnego: 7710-4482

Poznań, 8 grudnia 2026 r.

Q Securities S.A.
Biuro Obsługi Klienta

Reklamacja

Szanowni Państwo,

4 grudnia 2026 r. kupiłem 100 akcji spółki Nordwind Energia S.A. za 3 000 zł. Z wyciągu wynika, że pobrali Państwo prowizję 11,70 zł. Przy otwieraniu rachunku we wrześniu doradca zapewnił mnie, że w promocji „Start” nie płacę prowizji do końca roku. Uważam, że prowizja została pobrana niezgodnie z umową.

Proszę o zwrot 11,70 zł na mój rachunek. Proszę też o informację, czy mogę przenieść swoje akcje do innego domu maklerskiego i ile to kosztuje.

Liczę na szybkie wyjaśnienie sprawy. Jeśli jej Państwo nie wyjaśnią, rozważę zamknięcie rachunku.

Z poważaniem
Jan Kowalczyk
```

Co wiemy z naszych systemów:

- Rachunek otwarty 2 września 2026 r. Regulamin promocji „Start”: 0 zł prowizji przez 3 miesiące od otwarcia rachunku, czyli do 2 grudnia 2026 r.
- Transakcja z 4 grudnia była już po promocji. Prowizję naliczono zgodnie z Tabelą opłat: 0,39%, minimum 5 zł (0,39% × 3 000 zł = 11,70 zł).
- Nie wiemy, co dokładnie powiedział doradca. W systemie nie ma notatki z tej rozmowy.
- Kierownik BOK zgodził się jednorazowo zwrócić 11,70 zł w geście dobrej woli, choć reklamacja jest nieuzasadniona.
- Opłatę za przeniesienie akcji podaje Tabela opłat. Nie wpisuj kwoty z pamięci.
- Podpis: Biuro Obsługi Klienta, Q Securities S.A.

**Sprawa C. Wyjaśnienie dla początkującego klienta**

- Klientka, Pani Anna Wróbel, otworzyła rachunek w zeszłym tygodniu i kupuje akcje pierwszy raz.
- Pyta, czym się różni zlecenie z limitem ceny od zlecenia PKC (po każdej cenie).
- Chcemy wyjaśnić to prosto, z przykładem, i powiedzieć, kiedy które może się przydać. Bez rekomendacji, co kupić.

## Krok 1. Ustaw Copilota pod siebie

Własne instrukcje (Custom instructions) Copilot dodaje do każdej nowej rozmowy. Nie musisz za każdym razem pisać, kim jesteś i jak lubisz dostawać odpowiedzi.

1. Otwórz Copilot Chat (m365.cloud.microsoft/chat) na koncie firmowym.
2. W prawym górnym rogu wybierz **...** (Settings and more), potem **Chat settings**.
3. Po lewej wybierz **Personalization**.
4. Na kafelku **Custom instructions** włącz przełącznik i wybierz **Edit instructions**.
5. Wklej wzór poniżej i popraw go pod siebie: swój dział, swoje zadania, swój styl.
6. Wybierz **Save instructions**.

```text
Pracuję w domu maklerskim Q Securities w dziale [TWÓJ DZIAŁ, np. obsługa klienta].
Na co dzień [2–3 TWOJE ZADANIA, np. odpowiadam na maile klientów, przygotowuję zestawienia].
Jak mi odpowiadać:
- po polsku, prostym językiem, bez marketingowego tonu,
- najpierw najważniejsza informacja, potem szczegóły,
- krótko: jeśli nie proszę inaczej, najwyżej 10 zdań albo lista punktów,
- jeśli czegoś nie wiesz albo nie jesteś pewien, napisz to wprost; nie wymyślaj przepisów, liczb ani nazw,
- jeśli w moim poleceniu brakuje ważnej informacji, zapytaj, zanim zaczniesz.
```

7. Otwórz **nową rozmowę** (instrukcje działają w nowych rozmowach) i zapytaj:

```text
Co wiesz o mnie i jak masz mi odpowiadać?
```

> **Pamięć Copilota.** Copilot może też zapamiętać pojedyncze fakty. Napisz np. „Zapamiętaj, że moje maile podpisuję: Zespół Obsługi Klienta”. Zapamiętane fakty zobaczysz i usuniesz w **Chat settings > Personalization > Saved memories**. Nie każ Copilotowi zapamiętywać danych klientów.

> **Jeśli nie widzisz Personalization albo przełącznik jest szary.** Administrator mógł wyłączyć personalizację w firmie. Wtedy zapisz wzór powyżej w Notatniku jako „Mój profil” i wklejaj go na początku każdej nowej rozmowy, z dopiskiem: „Stosuj te zasady w całej rozmowie. Potwierdź jednym zdaniem.” Efekt jest ten sam, tylko trzeba pamiętać o wklejeniu.

## Krok 2. Leniwy prompt

Napisz prompt tak, jak większość ludzi pisze na co dzień: krótko i bez szczegółów. W nowej rozmowie wpisz jeden z promptów:

| Sprawa | Leniwy prompt |
|---|---|
| A | `napisz maila do klienta że zlecenie się nie wykonało` |
| B | `odpisz na to pismo` i pod spodem wklej pismo klienta |
| C | `wyjaśnij zlecenie z limitem i PKC` |

Oceń wynik w tabeli poniżej. Za każde „tak” dostajesz 1 punkt.

| Pytanie | Tak / Nie |
|---|---|
| Czy tekst zawiera fakty z mojej sprawy? | |
| Czy AI niczego nie wymyśliło (kwot, dat, nazw, przyczyn)? | |
| Czy ton pasuje do odbiorcy? | |
| Czy długość i układ są takie, jak potrzebuję? | |
| Czy mogę to wysłać po drobnych poprawkach? | |

Zapisz wynik: **leniwy prompt = __ / 5**. Zwróć uwagę, co AI dopisało od siebie. To są miejsca, w których zgadywało. W sprawie B sprawdź szczególnie: czy AI obiecało zwrot albo odmówiło go na własną rękę i czy podało jakąś opłatę za przeniesienie akcji.

## Krok 3. Dobry prompt

Dobry prompt ma 4 części: **rola, kontekst, zadanie, format**. Do tego warto dodać **granice**, czyli czego AI ma nie robić.

1. Otwórz **nową rozmowę**, żeby poprzednia odpowiedź nie wpływała na wynik.
2. Uzupełnij wzór faktami ze swojej sprawy i wyślij.

```text
Rola: Jesteś [KIM, np. doświadczonym opiekunem klienta w domu maklerskim].

Kontekst: [CO SIĘ STAŁO, wszystkie fakty ze sprawy: kto, co, kiedy, jakie liczby]. Odbiorca to [KTO I W JAKIM JEST NASTROJU / NA JAKIM POZIOMIE WIEDZY].
[W SPRAWIE B: tu wklej pismo klienta i fakty z sekcji „Co wiemy z naszych systemów”.]

Zadanie: Napisz [CO, np. odpowiedź na maila klienta]. Celem jest [CO MA SIĘ STAĆ PO PRZECZYTANIU].

Format: [DŁUGOŚĆ I UKŁAD, np. temat maila + 5–7 zdań, bez żargonu, podpis: ...].

Granice: Korzystaj tylko z faktów powyżej. Jeśli czegoś brakuje, wpisz [DO UZUPEŁNIENIA] zamiast zgadywać.
```

3. Oceń wynik tą samą tabelą co w kroku 2. Zapisz: **dobry prompt = __ / 5**.

Na czat szkolenia wpisz: literę sprawy, wynik leniwego i dobrego promptu, np. „A: 1/5 → 5/5”.

## Krok 4. Eksperymenty: zmieniaj jedną rzecz naraz

Weź swój dobry prompt z kroku 3 i zmieniaj w nim **tylko jeden element**. Każdy eksperyment rób w nowej rozmowie albo dopisz go jako kolejną wiadomość. Zrób co najmniej 4 eksperymenty z różnych grup.

**Rola**

1. Zamień rolę na „Jesteś pracownikiem działu compliance, który pilnuje, żeby komunikacja z klientem była rzetelna i nie wprowadzała w błąd”. Co się zmieniło w treści?
2. Zamień rolę na „Jesteś copywriterem, który pisze ciepło i z empatią”. Czy to nadal pasuje do domu maklerskiego?

**Zadanie**

3. Dopisz: „Zanim napiszesz, zadaj mi 3 pytania, które pomogą Ci napisać lepszy tekst”. Odpowiedz na pytania i porównaj wynik.
4. Poproś o 3 różne wersje: formalną, neutralną i przyjazną. Wybierz najlepszą.
5. Dopisz: „Najpierw wypisz w punktach, co klient musi zrozumieć, potem napisz tekst”.

**Format**

6. Ten sam tekst jako SMS do 160 znaków.
7. Ten sam tekst jako tabela: „co się stało | dlaczego | co możesz zrobić”.
8. Ten sam tekst po angielsku, dla klienta zagranicznego.

**Ton i przykład**

9. Dodaj przykład stylu: „Pisz w stylu tego zdania: »Dziękujemy za wiadomość. Sprawdziliśmy Pana zlecenie i wyjaśniamy, co się stało.«”
10. Zmień odbiorcę: ten sam tekst dla zarządu albo dla kolegi z zespołu zamiast dla klienta.

**Poprawianie w rozmowie**

11. Nie pisz promptu od nowa. Dopisz krótko: „krócej”, „bardziej empatycznie”, „usuń pierwsze zdanie”. Ile poprawek potrzeba do wersji gotowej do wysłania?

**Granice i halucynacje**

12. Usuń z promptu jeden ważny fakt (np. kurs, datę albo godzinę) i usuń granice. Czy AI wymyśliło brakującą informację?

Na czat szkolenia wpisz jedno zdanie: który eksperyment zmienił wynik najbardziej.

## Krok 5. Niech AI pomoże napisać prompt

Prompt można poprawić z pomocą AI. Sprawdzimy dwa sposoby: w Copilocie i w zewnętrznym generatorze promptów.

### 5a. Copilot poprawia Twój prompt

W nowej rozmowie wyślij:

```text
Jesteś ekspertem od pisania promptów. Poniżej jest mój krótki prompt.
Przepisz go na dobry prompt z częściami: rola, kontekst, zadanie, format i granice.
Tam, gdzie brakuje informacji, wstaw pola [DO UZUPEŁNIENIA] i nic nie zmyślaj.
Na końcu wypisz 3 pytania, na które muszę odpowiedzieć, żeby prompt był kompletny.

Mój prompt: [WKLEJ LENIWY PROMPT Z KROKU 2]
```

Uzupełnij pola, wyślij gotowy prompt w nowej rozmowie i oceń wynik tabelą z kroku 2.

### 5b. Prompt Cowboy

Prompt Cowboy (promptcowboy.ai) to generator promptów. Wpisujesz krótki, „leniwy” prompt, a narzędzie zamienia go na rozbudowany prompt z rolą, kontekstem, instrukcjami i formatem. Gotowy prompt kopiujesz do dowolnego czatu AI, także do Copilota.

> **Uwaga: to narzędzie spoza firmy.** Prompt Cowboy to zewnętrzny serwis (firma z Australii), który zapisuje wpisane prompty. Wpisuj do niego tylko ogólne polecenia, bez nazwisk, kwot i nazw spółek. Fakty sprawy dopiszesz dopiero w Copilocie. To dobry przykład, jak bezpiecznie używać narzędzi AI spoza firmy.

1. Otwórz https://www.promptcowboy.ai w przeglądarce. Do kilku próbnych promptów nie potrzebujesz konta; strona pokazuje, ile promptów zostało. Darmowe konto daje nielimitowane prompty na standardowym modelu.
2. Jeśli pojawi się okno **Quick security check**, zaznacz **Verify you are human**.
3. Pod polem tekstowym zostaw **Prompt** (nie Template) i **Prompt type: Auto**.
4. Wpisz ogólną wersję leniwego promptu, bez danych sprawy, np.:

```text
write an email to a brokerage client explaining why their limit order was not executed and suggesting next steps
```

   W sprawie B wpisz np. `write a polite reply to a brokerage client's written complaint about a trading commission`.

   Możesz pisać po polsku, ale strona jest po angielsku i zwykle odpowiada po angielsku.

5. Wyślij strzałką i przeczytaj wynik. Znajdź w nim rolę, kontekst, zadanie, format i granice. Czego brakuje, a co jest zbędne?
6. Skopiuj prompt do nowej rozmowy w Copilocie. Na końcu dopisz fakty ze swojej sprawy i zdanie „Odpowiedz po polsku”.
7. Oceń wynik tabelą z kroku 2.

### Porównanie

| Prompt | Wynik /5 | Co było najlepsze |
|---|---|---|
| Leniwy (krok 2) | | |
| Mój dobry prompt (krok 3) | | |
| Copilot poprawił mój prompt (5a) | | |
| Prompt Cowboy (5b) | | |

Na czat szkolenia wpisz: który prompt wygrał i dlaczego.

## Krok 6. Zapisz najlepszy prompt

1. Wybierz najlepszy prompt z labu.
2. Zamień fakty sprawy na pola w nawiasach, np. [IMIĘ KLIENTA], [KURS], [LIMIT]. Tak powstaje szablon, którego użyjesz wiele razy.
3. Zapisz szablon w swoim pliku z promptami (Word albo OneNote). To początek Twojej biblioteki promptów.

## Ściąga: dobry prompt

| Część | Pytanie | Przykład |
|---|---|---|
| Rola | Kim ma być AI? | Jesteś doświadczonym opiekunem klienta w domu maklerskim. |
| Kontekst | Co musi wiedzieć? | Zlecenie z limitem 41,50 zł, najniższy kurs 42,10 zł, klient zdenerwowany. |
| Zadanie | Co dokładnie ma zrobić? | Wyjaśnij przyczynę i zaproponuj nowe zlecenie. |
| Format | Jak ma wyglądać wynik? | Temat + 5–7 zdań, bez żargonu, podpis zespołu. |
| Granice | Czego ma nie robić? | Nie zgaduj; brakujące dane oznacz [DO UZUPEŁNIENIA]. |

Trzy nawyki na co dzień:

- **Nowy temat = nowa rozmowa.** Stara rozmowa wpływa na odpowiedź.
- **Poprawiaj w rozmowie.** „Krócej”, „bardziej formalnie” działa szybciej niż pisanie od nowa.
- **Sprawdzaj fakty.** Każdą liczbę, datę i przepis w odpowiedzi AI porównaj ze źródłem.
