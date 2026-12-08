# SRS – System prognozowania przeżywalności pasażerów (Titanic MLOps)

## 1. Cel dokumentu
Dokument stanowi specyfikację wymagań oprogramowania (SRS) dla systemu predykcyjnego opracowanego w ramach laboratoriów 5–7. Celem dokumentu jest jednoznaczne zdefiniowanie zakresu funkcjonalnego, wymagań jakościowych oraz środowiska uruchomieniowego potoku uczenia maszynowego. Specyfikacja jest przeznaczona dla zespołu analitycznego, recenzentów oraz osób weryfikujących poprawność wdrożenia i monitoringu modelu.

## 2. Opis ogólny systemu
System realizuje zadanie klasyfikacji binarnej, przewidując prawdopodobieństwo przeżycia pasażera statku RMS Titanic na podstawie jego cech demograficznych oraz informacji o bilecie (m.in. klasa podróży, płeć, wiek, liczba członków rodziny na pokładzie, opłata za bilet oraz port zaokrętowania). Odbiorcami wyników są analitycy danych oraz badacze testujący cykl życia modeli ML (MLOps). System wykorzystuje publiczny, historyczny zbiór danych Titanic pochodzący z platformy Kaggle (dane udostępnione na otwartej licencji do celów edukacyjnych i badawczych). Ze względu na historyczny charakter zbioru (rok 1912) dane nie dotyczą osób żyjących i nie podlegają ograniczeniom RODO w zakresie ochrony danych osobowych współczesnych użytkowników.

## 3. Wymagania funkcjonalne

| ID | Wymaganie | Priorytet |
| :--- | :--- | :---: |
| WF-01 | System powinien wczytać dane wejściowe z pliku w formacie CSV z zachowaniem nagłówków kolumn. | wysoki |
| WF-02 | System powinien przeprowadzić wstępne przetwarzanie danych, w tym kodowanie zmiennych kategorycznych (z redukcją współliniowości `drop='first'` dla zmiennych binarnych) oraz standaryzację cech numerycznych. | wysoki |
| WF-03 | System powinien wytrenować wybrany model klasyfikacyjny na przygotowanym zbiorze treningowym. | wysoki |
| WF-04 | System powinien wygenerować predykcje klasy binarnej wraz z prawdopodobieństwem przynależności do klasy pozytywnej dla każdego rekordu ze zbioru testowego. | wysoki |
| WF-05 | System powinien rejestrować parametry treningu, metryki jakości (Accuracy) oraz artefakty modelu w rejestrze MLflow. | średni |
| WF-06 | System powinien porównywać rozkłady cech zbioru referencyjnego i bieżącego oraz generować raport dryfu danych (Data Drift) w formacie HTML przy użyciu biblioteki Evidently. | wysoki |
| WF-07 | System powinien automatycznie uruchamiać ponowne trenowanie modelu (retraining) w przypadku wykrycia globalnego dryfu danych powyżej progu 50%. | niski |

### 3.1 Kryteria akceptacji
1. **Kryterium dla WF-01:** Zakładając poprawny plik CSV zawierający 891 wierszy i nagłówki kolumn zgodne ze schematem Titanic, gdy użytkownik uruchomi moduł wczytywania danych, wtedy system załaduje wszystkie 891 rekordów do ramki danych bez błędów parsowania.
2. **Kryterium dla WF-04:** Zakładając przygotowany zbiór testowy liczący 445 rekordów po transformacji cech, gdy system wykona predykcje na wytrenowanym modelu, wtedy zwróci dokładnie 445 etykiet binarnych (0 lub 1) oraz odpowiadające im wartości prawdopodobieństwa z przedziału [0, 1].
3. **Kryterium dla WF-06:** Zakładając zbiór referencyjny ($N = 444$) oraz zbiór bieżący po symulacji zmian ($N = 445$), gdy uruchomiony zostanie moduł monitoringu Evidently, wtedy system wygeneruje plik raportu HTML zawierający wyniki testów statystycznych (p-value) dla wszystkich analizowanych kolumn.

### 3.2 Macierz śledzenia wymagań

| ID | Etap projektu | Gdzie zrealizowano |
| :--- | :--- | :--- |
| WF-01 | dane | `lab-05/lab05_eda.ipynb`, `lab-07/lab07_mlops.ipynb` |
| WF-02 | przygotowanie | `lab-06/sprawozdanie.md`, `lab-07/lab07_mlops.ipynb` |
| WF-03 | model | `lab-06/sprawozdanie.md`, `lab-07/lab07_mlops.ipynb` |
| WF-04 | model | `lab-06/sprawozdanie.md`, `lab-07/lab07_mlops.ipynb` |
| WF-05 | model | `lab-07/lab07_mlops.ipynb` (integracja z MLflow) |
| WF-06 | monitoring | `lab-07/lab07_mlops.ipynb`, `lab-07/drift_report.html`, `lab-07/drift_report_symulacja.html` |
| WF-07 | monitoring | Nie zrealizowano (wymaga wdrożenia harmonogramu lub potoku CI/CD) |

**Uwaga do WF-07:** Aby zrealizować automatyczny retraining, należy dodać skrypt warunkowy odczytujący flagę `dataset_drift` z raportu JSON Evidently i uruchamiający potok treningowy MLflow po przekroczeniu progu 0.5.

## 4. Wymagania niefunkcjonalne

| ID | Obszar | Wymaganie | Priorytet |
| :--- | :--- | :--- | :---: |
| WNF-01 | wydajność | System powinien przetwarzać zbiór testowy (do 1000 wierszy) i zwracać predykcje w czasie poniżej 2 sekund. | średni |
| WNF-02 | bezpieczeństwo | Dostęp do panelu rejestru modeli MLflow oraz modyfikacji kodu w repozytorium powinni mieć wyłącznie uwierzytelnieni członkowie zespołu projektowego. | wysoki |
| WNF-03 | dostępność | Środowisko uruchomieniowe oraz artefakty modeli w repozytorium powinny być dostępne przez co najmniej 99% czasu w godzinach pracy zespołu (8:00–18:00). | średni |
| WNF-04 | skalowalność | Potok przetwarzania danych i predykcji powinien obsługiwać zbiory wejściowe o wielkości do 100 000 wierszy bez przekroczenia dostępnej pamięci operacyjnej (8 GB RAM). | niski |
| WNF-05 | jakość modelu | Wytrenowany model klasyfikacyjny powinien osiągać metrykę Accuracy na poziomie co najmniej 0.78 na zbiorze walidacyjnym oraz zachowywać stabilność rozkładu zmiennej celu (brak Label Drift, p > 0.05). | wysoki |

## 5. Wymagania środowiska analitycznego
* **Narzędzia i platformy:** Google Colab, GitHub, Python 3.13
* **Format danych wejściowych:** plik CSV, kodowanie UTF-8, separator przecinek, nagłówki w pierwszym wierszu
* **Wymagania sprzętowe:** minimum 8 GB pamięci RAM, 2 rdzenie CPU (standardowe środowisko chmurowe Google Colab)
* **Kluczowe biblioteki (wynik polecenia `pip freeze`):**
  * `pandas==2.2.3`
  * `scikit-learn==1.6.1`
  * `mlflow==3.18.0`
  * `evidently==0.7.23`
