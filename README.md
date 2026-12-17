# Wykrywanie przeżuwania u krów: Spark MLlib + Structured Streaming

Projekt z przedmiotu **Big Data** (WAT, WCY). Klasyfikacja, czy krowa w danym 10-sekundowym oknie czasowym przeżuwa, na podstawie danych z akcelerometru umieszczonego na obroży. Model jest trenowany w Spark MLlib, a następnie używany w demonstracji przetwarzania strumieniowego (Structured Streaming).

## Dane

[Precision Beef - Animal Behaviour Classification](https://zenodo.org/records/4064802) (Zenodo 4064802, licencja CC-BY 4.0)

- akcelerometr z obroży: osie x, y, z, 10 Hz
- etykiety z kantaru (halter): 0 = inne, 1 = przeżuwanie, 2 = jedzenie
- 18 krów, ok. 125 mln próbek, ok. 1,24 mln okien 10 s

Dane nie są częścią repozytorium. Notebook pobiera je automatycznie z Zenodo.

## Przebieg

1. Konfiguracja Spark (Google Colab)
2. Pobranie i kontrola danych
3. Analiza eksploracyjna (EDA)
4. ETL: cechy statystyczne z okien 10 s i etykieta
5. Modele MLlib: regresja logistyczna, drzewo decyzyjne, Gradient-Boosted Trees
6. Ocena: AUC, Accuracy, F1, krzywa ROC
7. Streaming: odtwarzanie danych krów testowych i predykcja na żywo

Podział danych po krowach: 12 uczących, 3 walidacyjne (wybór modelu i progu), 3 testowe (ocena końcowa).

## Wyniki

Wybrany model: **GBT** (głębokość 3, 40 drzew), próg decyzyjny dobrany na zbiorze walidacyjnym.

| Metryka (zbiór testowy, krowy 4, 10, 11) | Wartość |
|---|---|
| AUC | 0,900 |
| Accuracy | 0,827 (baseline „zawsze nie przeżuwa”: 0,631) |
| Czułość | 0,710 |
| Precyzja | 0,799 |
| F1 | 0,752 |

Streaming (krowa 4, 30 min, 180 okien): zgodność z etykietami z kantaru 0,833.

## Pliki

- `BigData_projekt_Seweryn_Lipski.ipynb` – notebook z całym projektem
- `BigData_projekt_Seweryn_Lipski.pdf` – notebook wyeksportowany z wynikami

## Uruchomienie

Notebook był przygotowany pod Google Colab (montuje Dysk Google na dane i model). Wystarczy otworzyć go w Colab i uruchomić kolejne komórki. Lokalnie potrzebne są Java 11+ oraz:

```bash
pip install -r requirements.txt
```

i usunięcie komórki z `google.colab.drive.mount` (ścieżki `DANE` / `DRIVE` należy ustawić na lokalne foldery).

## Autor

Seweryn Lipski
