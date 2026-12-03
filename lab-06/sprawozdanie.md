Pracowałem na zbiorze danych Titanic (891 obserwacji, zmienna docelowa Survived). Przed trenowaniem modeli wybrałem kluczowe cechy (Pclass, Sex, Age, SibSp, Parch, Fare, Embarked) i przeprowadziłem następujące kroki przygotowania danych:
- Brakujące wartości w zmiennej liczbowej Age uzupełniłem średnią arytmetyczną kolumny, natomiast 2 wiersze z brakami w zmiennej kategorycznej Embarked usunąłem ze zbioru. Po czyszczeniu zbiór liczył 889 obserwacji.
- Zmienne tekstowe Sex oraz Embarked zakodowałem metodą One-Hot Encoding (pd.get_dummies), tworząc binarne kolumny 0/1 bez wprowadzania sztucznej hierarchii między kategoriami.
- Zmienne liczbowe o różnych rzędach wielkości (Age oraz Fare) przeskalowałem za pomocą StandardScaler, nie naruszając zmiennej docelowej Survived.

Podział zbioru: Dane podzieliłem w proporcji 80% do 20% (711 obserwacji treningowych i 178 testowych) z parametrem random_state=42.

Wybór i ocena pierwszego modelu:
Jako główny model klasyfikacji wybrałem Regresję logistyczną (LogisticRegression z max_iter=1000). Model ten dobrze sprawdza się w binarnej klasyfikacji przeżycia pasażerów po wcześniejszym przeskalowaniu cech liczbowych oraz jest odporny na przeuczenie przy niewielkiej liczbie zmiennych.

Uzyskana dokładność (accuracy) na zbiorze testowym wyniosła: 0.7753 (77.53%). Wytrenowany model zapisałem do pliku model.pkl przy użyciu biblioteki joblib.

Wyniki zadań:
Zadanie 1: Porównanie dwóch modeli
Regresja logistyczna (LogisticRegression): 0.7753
Drzewo decyzyjne (DecisionTreeClassifier): 0.7472
Wniosek: Lepszy wynik osiągnęła regresja logistyczna (przewaga o 2.81 punktu procentowego). Domyślne drzewo decyzyjne bez ograniczenia głębokości łatwo dopasowuje się do szumu w danych treningowych (przeuczenie), co obniża jego skuteczność na nowych danych testowych.

Zadanie 2: Wpływ parametru random_state
random_state = 42: 0.7753
random_state = 1: 0.8427
random_state = 7: 0.7697
Różnica między największym a najmniejszym wynikiem wynosi: 0.0730 (7.30 punktu procentowego).
Wniosek: Różnice wynikają z odmiennego losowego przydziału obserwacji do zbioru testowego (w jednym podziale trafiają tam przypadki łatwiejsze do sklasyfikowania, w innym trudniejsze). Parametr random_state ustalamy po to, aby zagwarantować powtarzalność podziału i móc rzetelnie porównywać kolejne eksperymenty.

Zadanie 3: Skalowanie bez wycieku danych
Skalowanie przed podziałem (Krok 3): 0.7753
Skalowanie po podziale wyłącznie na X_train (Zadanie 3): 0.7753
Wniosek: Po przeniesieniu dopasowania skalera (scaler.fit) wyłącznie na zbiór treningowy X_train wynik accuracy pozostał na poziomie 0.7753. W przypadku tego zbioru statystyki średniej i odchylenia w części treningowej są bardzo zbliżone do całego zbioru, jednak wykonanie skalowania dopiero po podziale eliminuje ryzyko wycieku informacji ze zbioru testowego i jest jedyną poprawną praktyką w projektach MLOps.
