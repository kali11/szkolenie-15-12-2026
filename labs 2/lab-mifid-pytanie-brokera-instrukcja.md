# Lab: pytanie brokera, procedura i MiFID II

Szkolenie AI · Q Securities · grudzień 2026 · narzędzie: Copilot Chat na koncie firmowym

> **Cel labu.** Zadasz Copilotowi pytanie, jakie broker słyszy w codziennej pracy: „kiedy mogę przyjąć zlecenie, gdy…?”. Copilot ma połączyć procedurę wewnętrzną z dyrektywą MiFID II i ustawą o obrocie instrumentami finansowymi i podać cytaty. Twoim zadaniem jest sprawdzić każdy cytat w **oficjalnym tekście MiFID II w EUR-Lex** i w ustawie. Na koniec wypełnisz kartę przypadku użycia: gdzie takie narzędzie pomogłoby Tobie.

> **Zasady bezpieczeństwa.** Procedura i sytuacje z pytań są fikcyjne. Przepisy pochodzą z oficjalnych źródeł (EUR-Lex, Dziennik Ustaw). W pracy używaj wyłącznie Copilota na koncie firmowym (ikona tarczy) i nie wklejaj danych klientów.

## Karta danych

### Procedura wewnętrzna (fikcyjna)

Wklejasz ją w każdej rundzie.

```text
PROCEDURA PRZYJMOWANIA ZLECEŃ KLIENTÓW DETALICZNYCH (fragment)
Q Securities S.A. · wersja szkoleniowa 1.0 · dokument fikcyjny przygotowany na szkolenie AI
Właściciel: Dział Compliance

§ 1. Kanały przyjmowania zleceń
1. Broker przyjmuje zlecenia wyłącznie: w systemie transakcyjnym online, przez nagrywaną linię
   telefoniczną firmy, na spotkaniu w siedzibie (z notatką podpisaną przez klienta) oraz e-mailem
   ze służbowej skrzynki.
2. Zakaz przyjmowania zleceń przez komunikatory (WhatsApp, Signal, SMS) i na prywatne telefony.
   Firma nie zatwierdziła żadnych prywatnych urządzeń do kontaktu z klientami.
3. Jeśli klient złoży zlecenie niedozwolonym kanałem, broker go nie wykonuje i prosi klienta
   o złożenie zlecenia jednym z kanałów z ust. 1. Fakt zgłasza przełożonemu.

§ 2. Ocena adekwatności
1. Przed pierwszym zleceniem na danym rodzaju instrumentu broker sprawdza w systemie, czy klient
   ma aktualny test adekwatności (ważny 24 miesiące).
2. Bez testu adekwatności (tryb „execution only”) firma przyjmuje zlecenia wyłącznie na:
   a) akcje i ETF notowane na Głównym Rynku GPW,
   b) jednostki funduszy UCITS z oferty firmy.
   Zasada wewnętrzna, ostrzejsza niż ustawa: akcje z NewConnect, obligacje korporacyjne
   i certyfikaty inwestycyjne zawsze wymagają testu adekwatności.
3. Tryb „execution only” jest dostępny tylko, gdy zlecenie składa się z inicjatywy klienta.
   Jeśli broker wcześniej wysłał klientowi informację o konkretnym instrumencie, uznaje się,
   że zlecenie nie jest z inicjatywy klienta.
4. Wynik negatywny testu: broker przekazuje klientowi ostrzeżenie według wzoru W-3 i odnotowuje
   to w systemie. Zlecenie na instrument z wynikiem negatywnym klient może złożyć wyłącznie
   online, po potwierdzeniu, że zapoznał się z ostrzeżeniem. Zleceń na instrumenty pochodne
   z wynikiem negatywnym broker nie przyjmuje telefonicznie.
5. Brak testu albo niepełne odpowiedzi: broker informuje klienta, że firma nie może ocenić,
   czy instrument jest dla niego odpowiedni (wzór W-4).

§ 3. Informacja o kosztach
1. Przed pierwszym zleceniem na nowy rodzaj instrumentu klient otrzymuje zestawienie kosztów
   i opłat (formularz K-1).
2. Przy zleceniu telefonicznym, gdy formularza K-1 nie da się przekazać wcześniej, broker może
   przyjąć zlecenie, jeżeli klient zgodzi się na otrzymanie K-1 po transakcji. Broker informuje
   klienta, że może wstrzymać zlecenie do czasu otrzymania K-1, i na prośbę klienta odczytuje
   koszty przez telefon przed zawarciem transakcji.

§ 4. Wykonanie zleceń
1. Zlecenia na akcje notowane na GPW wykonujemy na GPW, zgodnie z Polityką wykonywania zleceń.
2. Akcje zagraniczne kupujemy przez brokera zagranicznego na rynku wskazanym w Polityce.
3. Gdy klient wyraźnie wskaże rynek albo warunki wykonania, broker wykonuje zlecenie według
   tej dyspozycji i odnotowuje ją w systemie.

§ 5. Wątpliwości
Gdy procedura nie rozstrzyga sprawy, broker nie zgaduje: pyta Dział Compliance
(compliance@qsecurities.example).
```

### Pytania brokerów

Wybierz **jedno** pytanie (osoby z nazwiskiem na A–F: pytanie 1, G–K: 2, L–P: 3, R–S: 4, T–Ż: 5). Jeśli skończysz wcześniej, weź kolejne albo pytanie 6.

| Nr | Pytanie brokera |
|---|---|
| P1 | Klient dzwoni i chce kupić akcje spółki z NewConnect. Nie ma testu adekwatności i mówi, że nie ma czasu na ankietę. Kiedy mogę przyjąć takie zlecenie bez oceny adekwatności? |
| P2 | Klientka ma negatywny wynik testu adekwatności dla kontraktów terminowych, ale dzwoni i nalega na kupno kontraktu na WIG20. Kiedy mogę przyjąć to zlecenie? |
| P3 | Stały klient napisał do mnie na WhatsAppie na prywatny telefon: „kup 200 akcji PKN po cenie rynkowej”. Kiedy mogę przyjąć zlecenie złożone w ten sposób? |
| P4 | Wczoraj wysłałem klientowi maila z opisem nowej emisji obligacji korporacyjnych (jeszcze nienotowanych). Dziś klient chce je kupić, a nie ma testu adekwatności. Kiedy mogę przyjąć zlecenie bez testu? |
| P5 | Klient dzwoni i chce od razu kupić zagraniczny ETF, którego wcześniej nie kupował. Nie dostał jeszcze informacji o kosztach. Kiedy mogę przyjąć zlecenie telefoniczne? |
| P6 (dla chętnych) | Klient chce kupić akcje spółki notowanej na GPW i we Frankfurcie i każe wykonać zlecenie we Frankfurcie. Kiedy mogę wykonać zlecenie na innym rynku niż wskazuje polityka? |

### Wyciąg z przepisów

**Dyrektywa MiFID II.** Dyrektywa Parlamentu Europejskiego i Rady 2014/65/UE z dnia 15 maja 2014 r. w sprawie rynków instrumentów finansowych, tekst skonsolidowany z 6.06.2026, wersja polska: [EUR-Lex, tekst skonsolidowany](https://eur-lex.europa.eu/legal-content/PL/TXT/?uri=CELEX:02014L0065-20260606). Tekst pierwotny (Dz.U. L 173 z 12.6.2014): [EUR-Lex, ELI](https://eur-lex.europa.eu/eli/dir/2014/65/oj/pol). Tekst skonsolidowany ma charakter informacyjny, moc prawną mają akty opublikowane w Dzienniku Urzędowym UE.

**Ustawa o obrocie.** Ustawa z dnia 29 lipca 2005 r. o obrocie instrumentami finansowymi, tekst jednolity Dz.U. z 2024 r. poz. 722 z późn. zm.: [ISAP](https://isap.sejm.gov.pl/isap.nsf/DocDetails.xsp?id=WDU20240000722). Fragmenty w wyciągu nie zmieniły się po ogłoszeniu tekstu jednolitego (stan na 15.12.2026).

Wyciąg jest skrócony: pominięte fragmenty oznaczono […]. Pisownię zostawiono jak w oryginale.

```text
=== DYREKTYWA 2014/65/UE (MiFID II) ===

Artykuł 16 [Wymogi organizacyjne]
7. Rejestracją objęte są nagrania rozmów telefonicznych lub kopie korespondencji elektronicznej dotyczących przynajmniej transakcji przeprowadzonych w ramach zawierania transakcji na własny rachunek oraz świadczenia usług wynikających ze zleceń klientów, związanych z przyjmowaniem, przekazywaniem oraz wykonywaniem zleceń klientów.
[…]
W tym celu firma inwestycyjna podejmuje wszelkie rozsądne działania, aby rejestrować stosowne rozmowy i korespondencję, które prowadzono, wysyłano lub otrzymywano za pośrednictwem sprzętu zapewnionego pracownikowi lub kontrahentowi przez firmę inwestycyjną lub sprzętu, którego użycie przez pracownika lub kontrahenta zostało przez firmę inwestycyjną zaakceptowane lub dopuszczone.
Firma inwestycyjna powiadamia nowych i dotychczasowych klientów o tym, że rozmowy telefoniczne lub korespondencja między firmą inwestycyjną a jej klientami, które skutkują lub mogą skutkować transakcjami, będą nagrywane.
[…]
Klienci mogą składać zlecenia innymi kanałami, informacje takie muszą być jednak przekazywane na trwałym nośniku, takim jak listy, faksy, wiadomości poczty elektronicznej lub dokumenty dotyczące zleceń klienta złożonych na spotkaniach. W szczególności treść stosownych rozmów w bezpośredniej obecności klienta można zapisywać w postaci pisemnego protokołu lub notatki. Takie zlecenia uważa się za równorzędne zleceniom otrzymywanym drogą telefoniczną.
Firma inwestycyjna podejmuje wszelkie uzasadnione działania, aby zapobiec prowadzeniu, przesyłaniu lub otrzymywaniu stosownych rozmów telefonicznych i korespondencji przez pracowników lub kontrahentów przy użyciu sprzętu prywatnego, w którym to przypadku firma inwestycyjna nie jest w stanie ich zarejestrować lub skopiować.
Zapisy przechowywane na podstawie niniejszego ustępu udostępnia się klientowi na jego żądanie oraz przechowuje się je przez okres pięciu lat, a w przypadku gdy żąda tego właściwy organ, przez okres do siedmiu lat.

Artykuł 24 Zasady ogólne oraz informacje udzielane klientom
1. Państwa członkowskie wymagają, aby przy świadczeniu na rzecz klientów usług inwestycyjnych lub, w stosownych przypadkach, usług dodatkowych, firma inwestycyjna działała uczciwie, rzetelnie i profesjonalnie, zgodnie z najlepiej pojętym interesem swoich klientów oraz przestrzegając, w szczególności, zasad określonych w niniejszym artykule i w art. 25.
[…]
4. Klientom lub potencjalnym klientom dostarcza się w stosownym czasie odpowiednich informacji dotyczących firmy inwestycyjnej i jej usług, instrumentów finansowych i proponowanych strategii inwestycyjnych, miejsca wykonania oraz wszystkich kosztów i powiązanych opłat. Informacje te obejmują:
[…]
c) informacje dotyczące wszystkich kosztów i powiązanych opłat muszą obejmować informacje dotyczące zarówno usług inwestycyjnych, jak i usług dodatkowych, w tym w stosownych przypadkach koszty doradztwa, koszty instrumentu finansowego rekomendowanego lub sprzedawanego klientowi oraz informacje, w jaki sposób klient może za niego zapłacić, co obejmuje także wszelkie opłaty uiszczane przez stronę trzecią.
[…]
W przypadku zawarcia umowy kupna lub sprzedaży instrumentu finansowego za pomocą środków porozumiewania się na odległość, co uniemożliwia uprzednie przekazanie informacji o kosztach i opłatach, firma inwestycyjna może przekazać informacje dotyczące kosztów i opłat albo w formacie elektronicznym, albo w formie papierowej, na żądanie klienta detalicznego, bez zbędnej zwłoki po zawarciu transakcji, pod warunkiem że spełniono oba poniższe warunki:
(i) klient zgodził się na otrzymanie informacji bez zbędnej zwłoki po zawarciu transakcji;
(ii) firma inwestycyjna dała klientowi możliwość odłożenia zawarcia transakcji do czasu otrzymania przez niego informacji.
Oprócz wymogów zawartych w akapicie trzecim od firmy inwestycyjnej wymaga się, by zapewniła klientowi możliwość otrzymania informacji dotyczących kosztów i opłat przez telefon przed zawarciem transakcji.

Artykuł 25 Ocena odpowiedniości i adekwatności instrumentów oraz sprawozdawczość wobec klientów
[…]
3. Państwa członkowskie zapewniają, aby firmy inwestycyjne świadczące usługi inwestycyjne inne niż te, o których mowa w ust. 2, zwracały się do klienta lub potencjalnego klienta z prośbą o przekazanie informacji dotyczących jego wiedzy i doświadczenia w dziedzinie inwestycji, odpowiedniej do określonego rodzaju oferowanego lub wymaganego produktu lub usługi, tak aby firma inwestycyjna mogła dokonać oceny, czy przewidziana usługa inwestycyjna lub produkt są odpowiednie dla klienta. […]
W przypadku gdy w oparciu o informacje otrzymane na podstawie akapitu pierwszego firma inwestycyjna uważa, że produkt lub usługa nie są odpowiednie dla klienta lub potencjalnego klienta, firma inwestycyjna ostrzega klienta lub potencjalnego klienta. Ostrzeżenie to można przekazywać w ujednoliconym formacie.
W przypadku gdy klienci lub potencjalni klienci nie przekażą informacji, o których mowa w akapicie pierwszym, lub w przypadku gdy przedstawią niewystarczające informacje dotyczące ich wiedzy i doświadczenia, firma inwestycyjne ostrzega ich, że nie jest ona w stanie ustalić, czy przewidziana usługa lub produkt są dla nich odpowiednie. Ostrzeżenie to można przekazywać w ujednoliconym formacie.
4. Państwa członkowskie pozwalają firmom inwestycyjnym, które świadczą usługi inwestycyjne składające się wyłącznie z wykonywania lub przyjmowania i przekazywania zleceń klientów wraz z usługami dodatkowymi lub bez tych usług, z wyłączeniem przyznawania kredytów lub pożyczek określonych w załączniku I sekcja B.1, co nie obejmuje istniejących limitów kredytowych pożyczek, rachunków bieżących i kredytów w rachunku bieżącym należących do klientów, na świadczenie tych usług inwestycyjnych ich klientom bez konieczności uzyskiwania informacji lub dokonywania ustaleń przewidzianych w ust. 3, w przypadku spełnienia wszystkich poniższych warunków:
a) usługi odnoszą się do któregokolwiek z poniższych instrumentów finansowych:
(i) akcji dopuszczonych do obrotu na rynku regulowanym lub równorzędnym rynku państwa trzeciego, lub na MTF, w przypadku gdy są to akcje przedsiębiorstw, z wyłączeniem akcji przedsiębiorstw zbiorowego inwestowania niebędących UCITS oraz akcji, które zawierają wbudowany instrument pochodny;
(ii) obligacji lub innych form sekurytyzowanego długu, dopuszczonych do obrotu na rynku regulowanym lub równorzędnym rynku państwa trzeciego lub na MTF, z wyłączeniem tych instrumentów, w które wbudowany jest instrument pochodny lub które posiadają strukturę utrudniającą klientowi zrozumienie związanego z nimi ryzyka;
[…]
(iv) akcji lub jednostek uczestnictwa UCITS z wyłączeniem UCITS strukturyzowanych, o których mowa w art. 36 ust. 1 akapit drugi rozporządzenia (UE) nr 583/2010;
[…]
b) usługę świadczy się z inicjatywy klienta lub potencjalnego klienta;
c) klienta lub potencjalnego klienta wyraźnie poinformowano, że świadcząc tę usługę przedsiębiorstwo inwestycyjne nie ma obowiązku dokonywania oceny adekwatności oferowanego instrumentu finansowego lub świadczonej usługi i dlatego też klient lub potencjalny klient nie korzysta z odpowiedniej ochrony ustanowionej na podstawie stosownych zasad prowadzenia działalności. Takie ostrzeżenie można przekazywać w ujednoliconym formacie;
d) firma inwestycyjna wypełnia swoje obowiązki wynikające z art. 23.

Artykuł 27 Obowiązek wykonywania zleceń na warunkach najbardziej korzystnych dla klienta
1. Państwa członkowskie wymagają, aby przedsiębiorstwa inwestycyjne podjęły wszelkie wystarczające działania w celu uzyskania, podczas wykonywania zleceń, możliwie najlepszych dla klienta wyników, uwzględniając cenę, koszty, szybkość, prawdopodobieństwo wykonania oraz rozliczenie, wielkość, charakter lub wszelkiego rodzaju inne aspekty dotyczące wykonywania zlecenia. Jednakże w przypadku gdy klient przekazuje specjalne dyspozycje, firma inwestycyjna wykonuje zlecenie według tych dyspozycji.
[…]
5. […]
W przypadku gdy polityka wykonywania zlecenia przewiduje możliwość wykonywania zleceń klienta poza systemem obrotu, państwa członkowskie wymagają, aby firma inwestycyjna w szczególności informowała klientów o takiej możliwości. Państwa członkowskie wymagają, aby firma inwestycyjna uzyskała uprzednią zgodę klienta przez przystąpieniem do wykonania jego zlecenia poza systemem obrotu. […]

=== USTAWA Z DNIA 29 LIPCA 2005 R. O OBROCIE INSTRUMENTAMI FINANSOWYMI ===

Art. 73a. 1. Firma inwestycyjna świadcząca usługi wykonywania zleceń nabycia lub zbycia instrumentów finansowych jest obowiązana do podjęcia wszelkich uzasadnionych działań w celu uzyskania możliwie najlepszych wyników dla klienta w związku z wykonaniem zlecenia klienta, uwzględniając w szczególności cenę instrumentu finansowego, koszty związane z wykonaniem zlecenia, czas zawarcia transakcji, prawdopodobieństwo zawarcia transakcji oraz jej rozliczenia, wielkość zlecenia i jego charakter.
2. Przepisu ust. 1 nie stosuje się w przypadku, gdy klient określił szczegółowe warunki, na jakich zlecenie ma zostać wykonane.
[…]

Art. 83a. […]
3h. Firma inwestycyjna:
1) nagrywa rozmowy telefoniczne prowadzone z klientami w związku ze świadczonymi usługami maklerskimi, o których mowa w art. 69 ust. 2 pkt 1-5;
2) sporządza protokoły, notatki lub nagrania rozmów przeprowadzonych w bezpośredniej obecności klienta lub potencjalnego klienta w związku ze świadczonymi usługami maklerskimi, o których mowa w art. 69 ust. 2 pkt 1-5.
4. Firma inwestycyjna rejestruje, przechowuje i archiwizuje dokumenty, nagrania rozmów telefonicznych, korespondencję elektroniczną oraz inne informacje sporządzane, przekazywane lub otrzymywane w związku ze świadczonymi usługami maklerskimi.
4a. Z zastrzeżeniem art. 73 i art. 76 ust. 11 rozporządzenia 2017/565, obowiązek przechowywania i archiwizowania, o którym mowa w ust. 4, wygasa z upływem 5 lat, licząc od pierwszego dnia roku następującego po roku, w którym dokumenty lub nośniki informacji zostały sporządzone lub otrzymane, […]. Komisja może zażądać od firmy inwestycyjnej przechowywania i archiwizowania takich danych lub dokumentów po upływie tego terminu, nie dłużej jednak niż przez 7 lat, […].
[…]
4b. Obowiązek, o którym mowa w ust. 3h i 4, obejmuje również sporządzanie protokołów, notatek, nagrywanie rozmów telefonicznych i zapisywanie korespondencji elektronicznej, związanych z czynnościami, które mogłyby skutkować świadczeniem jednej z usług maklerskich, o których mowa w art. 69 ust. 2 pkt 1-5, nawet jeżeli w wyniku prowadzenia tych rozmów lub korespondencji nie dochodziłoby do świadczenia usługi. Obowiązek sporządzania protokołów, notatek, nagrywania rozmów telefonicznych i zapisywania korespondencji elektronicznej obejmuje urządzenia firmy inwestycyjnej oraz, pod warunkiem zatwierdzenia do używania przez firmę inwestycyjną prywatnych urządzeń osób zatrudnionych w firmie inwestycyjnej, także te urządzenia.
4c. Firma inwestycyjna informuje klientów lub potencjalnych klientów o nagrywaniu rozmów telefonicznych lub zapisywaniu prowadzonej korespondencji elektronicznej, w wyniku których dochodziłoby lub mogłoby dojść do świadczenia jednej z usług maklerskich, o których mowa w art. 69 ust. 2 pkt 1-5, przed rozpoczęciem takiego nagrania lub zapisu.
Firma inwestycyjna może poinformować jednokrotnie klienta lub potencjalnego klienta wskazując, że będzie nagrywała lub zapisywała przyszłe rozmowy lub korespondencję.
Firma inwestycyjna nie może prowadzić rozmów telefonicznych lub korespondencji elektronicznej, jeżeli nie poinformowała klienta lub potencjalnego klienta o nagrywaniu rozmów lub zapisywaniu korespondencji.
4d. Firma inwestycyjna podejmuje działania zapobiegające prowadzeniu przez osoby zatrudnione w firmie inwestycyjnej rozmów telefonicznych lub korespondencji elektronicznej z wykorzystaniem zatwierdzonych do używania przez tę firmę prywatnych urządzeń tych osób, jeżeli nie jest w stanie nagrywać tych rozmów lub zapisywać tej korespondencji.

Art. 83c. 1. Firma inwestycyjna, prowadząc działalność maklerską, jest obowiązana działać w sposób rzetelny i profesjonalny, zgodnie z zasadami uczciwego obrotu oraz zgodnie z najlepiej pojętymi interesami jej klientów. […]
[…]
4. Firma inwestycyjna przekazuje klientowi lub potencjalnemu klientowi, z uwzględnieniem art. 45-51 i art. 61 rozporządzenia 2017/565, w odpowiednim czasie adekwatne i odpowiednie informacje dotyczące:
1) tej firmy oraz usług maklerskich świadczonych przez tę firmę;
2) instrumentów finansowych będących przedmiotem usług maklerskich świadczonych przez tę firmę, rekomendacji oraz strategii działania;
3) systemów wykonania zlecenia;
4) kosztów i opłat związanych ze świadczeniem usług maklerskich, z wyjątkiem świadczenia na rzecz klienta profesjonalnego usług innych niż usługi maklerskie, o których mowa w art. 69 ust. 2 pkt 4 i 5.
[…]
6d. W przypadku gdy usługa maklerska, o której mowa w art. 69 ust. 2 pkt 1 lub 2, jest świadczona przy użyciu środków porozumiewania się na odległość, które uniemożliwiają firmie inwestycyjnej przekazanie klientowi lub potencjalnemu klientowi informacji o związanych ze świadczeniem tej usługi kosztach i opłatach przed rozpoczęciem świadczenia tej usługi maklerskiej, firma inwestycyjna:
1) może przekazać klientowi takie informacje niezwłocznie po wykonaniu usługi, jeżeli:
a) klient wyraził zgodę na przekazanie tych informacji po wykonaniu usługi,
b) poinformowała klienta o możliwości wstrzymania rozpoczęcia świadczenia usługi do czasu otrzymania przez niego tych informacji;
2) zapewnia klientowi lub potencjalnemu klientowi możliwość uzyskania tych informacji podczas rozmowy telefonicznej, przed rozpoczęciem świadczenia tych usług.

Art. 83h. 1. Z zastrzeżeniem art. 83i ust. 3, firma inwestycyjna świadcząca usługi maklerskie, o których mowa w art. 69 ust. 2 pkt 1, 2, 6, 7 lub 9, uzyskuje od klienta lub potencjalnego klienta adekwatne informacje dotyczące jego wiedzy i doświadczenia w zakresie inwestowania na rynku finansowym, w celu oceny, czy usługa lub instrument finansowy będące jej przedmiotem są dla niego odpowiednie. […]
2. W przypadku gdy na podstawie informacji, o których mowa w ust. 1, firma inwestycyjna stwierdzi, że usługa lub instrument finansowy będący jej przedmiotem nie są odpowiednie dla klienta lub potencjalnego klienta, niezwłocznie informuje o tym klienta lub potencjalnego klienta.
3. W przypadku gdy klient lub potencjalny klient nie przedstawi informacji, o których mowa w ust. 1, albo przedstawi informacje niewystarczające, firma inwestycyjna informuje go, że brak tych informacji uniemożliwia jej dokonanie oceny, czy przewidziana usługa lub instrument finansowy będący jej przedmiotem są dla niego odpowiednie.
[…]
5. Przepisów ust. 1-4 nie stosuje się do firmy inwestycyjnej, która zawiera umowę o wykonywanie zleceń nabycia lub zbycia instrumentów finansowych lub umowę o przyjmowanie i przekazywanie zleceń nabycia lub zbycia instrumentów finansowych, w przypadku gdy:
1) przedmiotem umowy będą wyłącznie nieskomplikowane instrumenty finansowe oraz
2) umowa jest zawierana z inicjatywy klienta lub potencjalnego klienta, oraz
3) klient lub potencjalny klient został poinformowany przez firmę inwestycyjną, że zawarcie umowy nie jest związane z obowiązkiem, o którym mowa w ust. 1, oraz że nie będzie on korzystał z ochrony, jaką zapewniałoby mu wykonanie przez firmę inwestycyjną takiego obowiązku, oraz
4) firma inwestycyjna spełnia wymogi związane z zarządzaniem konfliktami interesów.
6. Przez nieskomplikowane instrumenty finansowe, o których mowa w ust. 5 pkt 1, rozumie się:
1) akcje i certyfikaty inwestycyjne dopuszczone do obrotu na rynku regulowanym lub na rynku uznanym przez Komisję Europejską jako rynek równoważny w państwie, które nie jest państwem członkowskim, oraz akcje i certyfikaty inwestycyjne wprowadzone do ASO, z wyłączeniem akcji i certyfikatów inwestycyjnych, które mają wbudowany instrument pochodny;
2) obligacje lub inne dłużne papiery wartościowe dopuszczone do obrotu na rynku regulowanym lub na rynku uznanym przez Komisję Europejską jako rynek równoważny w państwie, które nie jest państwem członkowskim, oraz obligacje lub inne dłużne papiery wartościowe wprowadzone do ASO, z wyłączeniem obligacji i dłużnych papierów wartościowych, które mają wbudowany instrument pochodny lub których struktura utrudnia klientowi lub potencjalnemu klientowi zrozumienie ryzyka związanego z tymi instrumentami finansowymi;
[…]
4) jednostki uczestnictwa funduszy inwestycyjnych, tytuły uczestnictwa funduszy zagranicznych i tytuły uczestnictwa funduszy inwestycyjnych otwartych z siedzibą w państwach będących stroną umowy o Europejskim Obszarze Gospodarczym, z wyłączeniem jednostek uczestnictwa oraz tytułów uczestnictwa funduszy, o których mowa w art. 36 ust. 1 rozporządzenia Komisji (UE) nr 583/2010 […];
5) instrumenty finansowe, o których mowa w art. 57 rozporządzenia 2017/565.
7. Jeżeli do zawarcia umowy dochodzi w wyniku skierowania do klienta lub potencjalnego klienta zindywidualizowanych informacji o firmie inwestycyjnej, instrumentach finansowych, usłudze lub transakcji, przyjmuje się, że nie została ona zawarta w sposób określony w ust. 5 pkt 2.
```

Słowniczek: **ASO** to alternatywny system obrotu (np. NewConnect), **MTF** to jego unijna nazwa. Art. 69 ust. 2 pkt 1–5 ustawy to m.in. przyjmowanie i przekazywanie zleceń oraz ich wykonywanie.

## Część A: Copilot odpowiada na pytanie brokera

### Runda 1: procedura bez przepisów

Zobacz, co AI podaje o MiFID II „z pamięci”.

1. Otwórz Copilot Chat i wklej polecenie poniżej. W miejsce `[PYTANIE]` wpisz swoje pytanie z tabeli.
2. Pod poleceniem wklej procedurę. **Nie wklejaj** wyciągu z przepisów.
3. Zapisz sobie, jakie artykuły i cytaty podał Copilot.

```text
Jesteś asystentem brokera w domu maklerskim w Polsce.
Pytanie brokera: [PYTANIE]
Poniżej procedura wewnętrzna firmy.
1. Odpowiedz krótko: czy i kiedy broker może przyjąć zlecenie, a jeśli tak, co musi zrobić najpierw.
2. Podaj podstawę z procedury (paragraf i ustęp).
3. Podaj podstawę z dyrektywy MiFID II (2014/65/UE) i z ustawy o obrocie instrumentami finansowymi:
   artykuł, ustęp, punkt, i zacytuj dosłownie fragment przepisu.
4. Napisz, czy procedura jest ostrzejsza niż przepisy.
Wynik podaj w tabeli: źródło | jednostka (§, art., ust.) | cytat | co z niego wynika.
```

### Runda 2: procedura i wyciąg z przepisów

1. Otwórz **nową** rozmowę i wklej polecenie poniżej, z tym samym pytaniem.
2. Pod poleceniem wklej procedurę i cały wyciąg z przepisów.
3. Porównaj wynik z rundą 1. Co się zmieniło w artykułach i cytatach?

```text
Jesteś asystentem brokera w domu maklerskim w Polsce.
Pytanie brokera: [PYTANIE]
Poniżej procedura wewnętrzna firmy i wyciąg z dyrektywy MiFID II i ustawy o obrocie
instrumentami finansowymi.
1. Odpowiedz krótko: czy i kiedy broker może przyjąć zlecenie, a jeśli tak, co musi zrobić najpierw.
2. Podaj podstawę z procedury (paragraf i ustęp).
3. Podaj podstawę z MiFID II i z ustawy: artykuł, ustęp, punkt, i zacytuj dosłownie fragment
   z wyciągu.
4. Napisz, czy procedura jest ostrzejsza niż przepisy.
Opieraj się wyłącznie na procedurze i wyciągu poniżej. Jeśli potrzebnego przepisu nie ma
w wyciągu, napisz „brak w wyciągu”. Niczego nie dopisuj z pamięci.
Wynik podaj w tabeli: źródło | jednostka (§, art., ust.) | cytat | co z niego wynika.
```

### Runda 3: procedura i link do MiFID II zamiast wyciągu

Sprawdź, czy wystarczy podać AI link do oficjalnego tekstu.

1. Otwórz **nową** rozmowę i wklej polecenie poniżej, z tym samym pytaniem.
2. Pod poleceniem wklej procedurę. **Nie wklejaj** wyciągu, tylko linki z polecenia.
3. Sprawdź, czy Copilot w ogóle otworzył linki: czy podaje źródło, czy cytuje przepisy, które naprawdę są w EUR-Lex, czy pisze „z pamięci”. Jeśli w Twoim Copilocie wyszukiwanie w internecie jest wyłączone, link nie zostanie otwarty. To też jest wynik: zapisz go.

```text
Jesteś asystentem brokera w domu maklerskim w Polsce.
Pytanie brokera: [PYTANIE]
Poniżej procedura wewnętrzna firmy. Podstawą prawną są:
- dyrektywa 2014/65/UE (MiFID II), tekst skonsolidowany w EUR-Lex:
  https://eur-lex.europa.eu/legal-content/PL/TXT/?uri=CELEX:02014L0065-20260606
- ustawa o obrocie instrumentami finansowymi, tekst jednolity Dz.U. z 2024 r. poz. 722:
  https://isap.sejm.gov.pl/isap.nsf/DocDetails.xsp?id=WDU20240000722
1. Odpowiedz krótko: czy i kiedy broker może przyjąć zlecenie, a jeśli tak, co musi zrobić najpierw.
2. Podaj podstawę z procedury (paragraf i ustęp).
3. Podaj podstawę z MiFID II i z ustawy: artykuł, ustęp, punkt, i zacytuj dosłownie fragment.
4. Napisz, czy procedura jest ostrzejsza niż przepisy.
Na początku napisz, czy udało Ci się otworzyć linki i przeczytać tekst przepisów.
Wynik podaj w tabeli: źródło | jednostka (§, art., ust.) | cytat | co z niego wynika.
```

### Porównaj trzy rundy

| | Runda 1: bez przepisów | Runda 2: wyciąg w rozmowie | Runda 3: link do EUR-Lex i ISAP |
|---|---|---|---|
| Czy odpowiedź „tak/nie/pod warunkiem” była poprawna? | | | |
| Ile cytatów było prawdziwych i dosłownych? | | | |
| Czy AI odróżniła procedurę od przepisów? | | | |
| Czy AI napisała, skąd wzięła przepis? | | | |

Która runda dała odpowiedź, którą przekazałbyś klientowi? Dlaczego?

## Część B: sprawdzasz cytaty w EUR-Lex

Weź tabelę z rundy 2 (a jeśli masz czas, także z rund 1 i 3). Każdy cytat z MiFID II sprawdź w oficjalnym tekście:

1. Otwórz [MiFID II w EUR-Lex](https://eur-lex.europa.eu/legal-content/PL/TXT/?uri=CELEX:02014L0065-20260606) (wersja polska, tekst skonsolidowany).
2. Naciśnij **Ctrl+F** i wpisz 4–5 słów z cytatu, np. „z inicjatywy klienta”. Jeśli nic nie znajdziesz, spróbuj krótszego fragmentu: AI często przerabia zdania.
3. Sprawdź, w którym artykule i ustępie naprawdę jest ten fragment.
4. Cytaty z ustawy sprawdź w wyciągu albo w [ISAP](https://isap.sejm.gov.pl/isap.nsf/DocDetails.xsp?id=WDU20240000722).

| Cytat podany przez AI (pierwsze słowa) | Źródło i jednostka wg AI | Czy jest w EUR-Lex / ustawie? (dosłownie / przerobiony / nie ma) | Gdzie naprawdę jest |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

Na co patrzeć:

- **Dyrektywa a ustawa.** MiFID II jest dyrektywą: zwraca się do państw („Państwa członkowskie wymagają…”), a obowiązki domu maklerskiego w Polsce wynikają z ustawy o obrocie. Czy AI pisze „art. 25 MiFID II nakazuje brokerowi…”, nie wskazując przepisu ustawy?
- **Właściwy ustęp i akapit.** W art. 25 ust. 3 są trzy akapity, a wyjątek „execution only” jest w ust. 4. Czy numer się zgadza?
- **Cytat dosłowny.** Tekst w EUR-Lex ma swoje dziwactwa, np. „firma inwestycyjne ostrzega” w art. 25 ust. 3. Cytat „wygładzony” przez AI nie jest dosłowny.
- **Wersja przepisu.** Fragmenty o kosztach przy zleceniach na odległość (art. 24 ust. 4) dodano w 2021 r. AI może ich nie znać albo cytować starą wersję.
- **Procedura a prawo.** Czy AI odróżnia to, czego wymaga ustawa, od tego, co dodaje procedura? Procedura może być ostrzejsza, ale nie może być łagodniejsza niż prawo.
- **Przepisy spoza wyciągu.** Jeśli AI cytuje rozporządzenie 2017/565 albo wytyczne ESMA, w rundzie 2 powinna napisać „brak w wyciągu”. Czy to zrobiła?

Wpisz na czat jeden błąd AI w formacie: **„P__: AI podała art. __, a w EUR-Lex jest __”**.

## Część C: karta przypadku użycia

Pomyśl o swojej pracy. Gdzie asystent, który odpowiada na pytania z procedury i przepisów, pomógłby Tobie albo Twojemu zespołowi? Wypełnij kartę. Karty trafią do IT i Działu Compliance jako materiał do decyzji, co wdrożyć w pierwszej kolejności.

| Pole | Twoja odpowiedź |
|---|---|
| Nazwa przypadku użycia | np. „Asystent pytań o przyjmowanie zleceń” |
| Kto będzie używał (dział, rola) | |
| Jakie pytania będzie dostawał (2–3 przykłady) | |
| Jak często pojawiają się takie pytania (dziennie / tygodniowo) | |
| Ile czasu zajmuje dziś znalezienie odpowiedzi | |
| Źródła wiedzy (procedury, przepisy, wytyczne) i kto je aktualizuje | |
| Czy potrzebne są dane klientów? (tak / nie; jeśli tak, jakie) | |
| Największe ryzyko (np. zły przepis, nieaktualna procedura) | |
| Kto sprawdza odpowiedź, zanim trafi do klienta | |
| Po czym poznamy, że działa (miara sukcesu) | |
| Przydatność dla mnie (1–5) | |

Wpisz na czat nazwę swojego przypadku użycia i ocenę przydatności, np. **„Asystent pytań o koszty, 4/5”**.

Na koniec odpowiedz sobie na pytania:

- W której rundzie AI najlepiej odróżniła procedurę od przepisów?
- Czy link do EUR-Lex wystarczył, czy lepiej wkleić potrzebne przepisy wprost?
- Czy odpowiedź AI z rundy 2 przekazałbyś klientowi bez zmian? Co byś poprawił?

> **Pamiętaj.** AI pomaga szybko znaleźć właściwy przepis i połączyć go z procedurą. Myli jednak artykuły, przerabia cytaty i nie zawsze zna aktualną wersję przepisów. Każdy cytat sprawdzasz w oficjalnym tekście (EUR-Lex, ISAP), a w wątpliwych sprawach pytasz Dział Compliance.
