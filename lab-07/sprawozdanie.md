Sprawozdanie z monitorowania dryfu danych

1. Cel badania i srodowisko uruchomieniowe
Celem przeprowadzonego eksperymentu byla weryfikacja stabilnosci rozkladow cech pomiedzy zbiorem referencyjnym (treningowym, N = 444) a zbiorem biezacym (N = 445) poddanym kontrolowanej symulacji zmian w danych wejsciowych. Analizę wykonano w jezyku Python z wykorzystaniem nastepujacych bibliotek:
Analiza i monitorowanie dryfu: evidently==0.7.23
Przetwarzanie danych i modelowanie: pandas==2.2.3, scikit-learn==1.6.1
Sledzenie eksperymentow: mlflow==3.18.0

2. Wyniki zbiorcze raportu
Na poziomie calego zbioru danych nie wykryto globalnego dryfu (Dataset Drift is NOT detected). Odsetek kolumn wykazujacych istotne statystycznie odchylenie wyniosl 36,36% (4 z 11 analizowanych zmiennych), co nie przekroczylo przyjetego progu alarmowego wynoszacego 50% (threshold = 0.5).

| Zmienna | Typ | Zastosowany test statystyczny | Drift Score (p-value) | Status dryfu |
| :--- | :---: | :--- | :---: | :---: |
| Fare | num | Test Kolmogorowa-Smirnowa (K-S) | 0.0000 | Wykryto |
| Parch | cat | Test chi-kwadrat | 0.0000 | Wykryto |
| Sex_female | cat | Z-test | 0.0463 | Wykryto |
| Sex_male | cat | Z-test | 0.0463 | Wykryto |
| Pclass | cat | Test chi-kwadrat | 0.0721 | Brak |
| Age | num | Test Kolmogorowa-Smirnowa | 0.1218 | Brak |
| SibSp | cat | Test chi-kwadrat | 0.2634 | Brak |
| Embarked_Q | cat | Z-test | 0.2786 | Brak |
| Embarked_C | cat | Z-test | 0.6186 | Brak |
| Survived | cat | Z-test | 0.6596 | Brak |
| Embarked_S | cat | Z-test | 0.8058 | Brak |

3. Szczegolowa interpretacja wykrytych zmian
1. Zmienna Fare (p = 0.0000): Zaobserwowano silne przesuniecie rozkladu w kierunku wyzszych wartosci - zakres przesunal sie z [-0.65; 9.67] w zbiorze referencyjnym do [1.38; 27.17] w zbiorze biezacym. Wskazuje to na celowa symulacje wzrostu cen lub nalozenie transformacji skalujacej juz po etapie standaryzacji danych.
2. Zmienna Parch (p = 0.0000): Test chi-kwadrat wykazal istotna zmiane w rozkladzie kategorii. Wynika ona ze zmiany liczebnosci w malo licznych grupach, m.in. spadku liczby obserwacji dla wartosci 2 (z 44 do 36) oraz pojawienia sie nowej wartosci 6 w zbiorze biezacym, niewystepujacej w zbiorze referencyjnym.
3. Zmienne Sex_female oraz Sex_male (p = 0.0463): Odnotowano zmiane struktury plci pasazerow - udzial mezczyzn wzrosl z 61,67% (274/444) do 68,09% (303/445), a udzial kobiet spadl z 38,29% (170/444) do 31,91% (142/445). Wartosc p znajduje sie nieznacznie ponizej standardowego poziomu istotnosci alfa = 0.05.
4. Pozostale cechy oraz zmienna celu (Survived): Zmienna celu zachowala stabilny rozklad (p = 0.6596; udzial klasy pozytywnej wyniosl 38,96% w zbiorze referencyjnym oraz 37,53% w biezacym), co oznacza brak zjawiska Label Drift. Cechy Age, Pclass, SibSp oraz porty zaokretowania (Embarked) nie wykazaly istotnych statystycznie odchylen.

4. Wnioski i rekomendacje
Weryfikacja kolejnosci transformacji w potoku danych: Przeprowadzona symulacja ujawnila wrazliwosc testu chi-kwadrat na rzadkie kategorie w zmiennej Parch oraz koniecznosc zachowania poprawnej kolejnosci operacji dla zmiennej Fare (symulacja zmian w danych surowych powinna nastepowac przed zastosowaniem StandardScaler, aby uniknac sztucznego zawyzenia skali).
Redukcja wspolliniowosci cech: W kolejnych iteracjach zaleca sie usuniecie jednej z binarnych kolumn okreslajacych plec (drop='first'), poniewaz obie niosa identyczna informacje i podwojnie obciazaja metryke Share of Drifted Columns (sztucznie podnoszac wynik z 30,00% do 36,36%).
Decyzja operacyjna: Poniewaz globalny wskaznik dryfu (36,36%) pozostaje ponizej przyjetego progu 50%, a rozklad zmiennej celu nie ulegl zmianie, model nie wymaga natychmiastowego ponownego trenowania (retrainingu), natomiast potok przetwarzania dla cechy Fare wymaga korekty.
