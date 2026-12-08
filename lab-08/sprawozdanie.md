Sprawozdanie z realizacji Laboratorium 8 – Specyfikacja Wymagań Oprogramowania (SRS)

1. Cel zadania
Celem laboratorium było opracowanie dokumentu specyfikacji wymagań (SRS) dla systemu predykcyjnego rozwijanego w ramach laboratoriów 5–7, zdefiniowanie kryteriów akceptacji, zbudowanie macierzy śledzenia wymagań oraz przeprowadzenie przeglądu jakościowego dokumentu wraz z wprowadzeniem poprawek w historii zmian repozytorium GitHub.

2. Zestawienie uwag z przeglądu dokumentu
Podczas weryfikacji pierwszej wersji dokumentu `lab-08/srs.md` zidentyfikowano następujące niedociągnięcia wymagań:

Uwaga do WNF-01 (brak mierzalnej jednostki czasu): Sformułowanie „powinien przetwarzać dane i zwracać predykcje szybko” jest nieostre i nietestowalne. Należy zastąpić słowo „szybko” konkretną wartością liczbową wyrażoną w sekundach oraz określić wielkość próbki.
Uwaga do WF-03 (połączenie dwóch funkcji w jednym wymaganiu): Wymaganie łączyło etap trenowania modelu oraz etap generowania predykcji w jednym punkcie. Zgodnie z zasadą atomowości wymagań każda funkcja powinna stanowić osobny rekord.
Uwaga do WF-02 (doprecyzowanie kodowania zmiennych binarnych): W przypadku zmiennych binarnych (np. płeć) kodowanie One-Hot bez usunięcia jednej kolumny prowadzi do podwójnego zliczania dryfu tej samej cechy w raportach Evidently (co zaobserwowano w Lab 7). Należy uwzględnić redukcję współliniowości.

3. Wprowadzone poprawki i uzasadnienie
Wszystkie powyższe uwagi zostały uwzględnione w finalnej wersji dokumentu `lab-08/srs.md` w osobnym commicie:

Poprawka WNF-01: Zmieniono treść wymagania na „System powinien przetwarzać zbiór testowy (do 1000 wierszy) i zwracać predykcje w czasie poniżej 2 sekund”. Dzięki temu wymaganie stało się jednoznaczne i możliwe do automatycznej weryfikacji w środowisku Google Colab.
Rozdzielenie WF-03 na WF-03 i WF-04: Wyodrębniono osobne wymaganie dotyczące samego treningu modelu (`WF-03`) oraz osobne dla generowania predykcji i prawdopodobieństw (`WF-04`). Zaktualizowano również numerację kolejnych wymagań (`WF-05` do `WF-07`), kryteria akceptacji oraz macierz śledzenia wymagań.
Rozszerzenie WF-02: Dopisano wymóg stosowania parametru `drop='first'` przy kodowaniu zmiennych binarnych, co eliminuje sztuczne zawyżanie wskaźnika Share of Drifted Columns podczas monitoringu dryfu.

## 4. Podsumowanie zawartości folderu `lab-08`
W ramach laboratorium w repozytorium umieszczono komplet dokumentacji:
`lab-08/srs.md` – finalna specyfikacja wymagań zawierająca cel, opis ogólny, wymagania funkcjonalne i niefunkcjonalne, kryteria akceptacji (sekcja 3.1), macierz śledzenia wymagań (sekcja 3.2) oraz opis środowiska analitycznego (sekcja 5).
`lab-08/sprawozdanie.md` – niniejsze podsumowanie procesu recenzji i wprowadzonych zmian.
