Sprawozdanie z Laboratorium 5: Google Colab i eksploracyjna analiza danych (EDA)

Informacje o analizowanym zbiorze danych:
- Nazwa zbioru: Titanic – Machine Learning from Disaster
- Źródło: https://www.kaggle.com/c/titanic/data

Opis struktury: Zbiór zawiera 891 wierszy (pasażerów) oraz 12 kolumn opisujących m.in. wiek (Age), klasę podróży (Pclass), cenę biletu (Fare), płeć (Sex) oraz informację o przeżyciu katastrofy (Survived).

Główne wnioski z eksploracyjnej analizy danych (EDA):
- Rozkład zmiennych: Wiek pasażerów (Age) koncentruje się głównie w przedziale 20–40 lat (mediana wynosi 28 lat), natomiast rozkład ceny biletu (Fare) jest silnie prawostronnie skośny (mediana 14.45 przy maksymalnej cenie 512.33), co potwierdza obecność licznych wartości odstających dla najdroższych biletów 1. klasy.
- Braki danych: Analiza wykazała braki w trzech kolumnach: Cabin (687 braków, co stanowi 77.1%), Age (177 braków - 19.9%) oraz Embarked (2 braki - 0.2%). Pozostałe kolumny są w 100% kompletne.
- Korelacje: Najsilniejsza zależność wśród zmiennych liczbowych występuje między klasą podróży (Pclass) a ceną biletu (Fare) i wynosi -0.55 (korelacja umiarkowana, ujemna), a także między liczbą rodzeństwa/małżonków (SibSp) a liczbą rodziców/dzieci na pokładzie (Parch), gdzie korelacja wynosi 0.41.

Wyniki zadań

Zadanie 1: Analiza drugiej zmiennej
Zbadałem zmienną Age za pomocą histogramu oraz wykresu pudełkowego. Rozkład wieku jest lekko prawostronnie skośny, a na wykresie pudełkowym widocznych jest kilkanaście wartości odstających powyżej górnego wąsa - pasażerowie w wieku powyżej 65 lat.

Zadanie 2: Braki danych
Największy odsetek brakujących danych dotyczy kolumny Cabin (77.1%). Wynika to ze sposobu prowadzenia dokumentacji pokładowej, w której numery kabin odnotowywano niemal wyłącznie dla pasażerów 1. klasy.
Podjąłem decyzję o usunięciu kolumny Cabin ze względu na zbyt dużą utratę informacji, natomiast braki w kolumnie Age (19.9%) postanowiłem uzupełnić medianą wieku, aby nie tracić cennych obserwacji przed budową modelu.

Zadanie 3: Zależność dwóch zmiennych
Na podstawie macierzy korelacji wybrałem parę zmiennych Pclass oraz Fare (korelacja -0.55) i wygenerowałem scatterplot. Potwierdza on ujemną zależność: pasażerowie 1. klasy płacili za bilety wielokrotnie więcej niż pasażerowie 2. i 3. klasy. Wysoka korelacja nie oznacza jednak bezpośredniej przyczynowości, ponieważ obie wartości wynikają z zewnętrznego czynnika, jakim był status majątkowy pasażera.
