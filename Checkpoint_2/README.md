# Checkpoint 2 – Wstępne wyniki

## Temat
Szybkie grupowanie opisów binarnych metodą CLASSIX.

## Zakres realizacji
- Adaptacja implementacji CLASSIX Tanimoto do Google Colab.
- Generowanie 400 obiektów o 256 cechach binarnych.
- Porównanie algorytmów CLASSIX i DBSCAN.
- Weryfikacja odległości Tanimoto.
- Analiza wrażliwości na sześć wartości promienia.
- Wizualizacja macierzy odległości.

## Wyniki

| Metoda | Czas [s] | ARI | Liczba grup | Szum |
|---|---:|---:|---:|---:|
| CLASSIX | 0.052225 | 1.0 | 10 | 0% |
| DBSCAN | 0.115569 | 1.0 | 10 | 0% |

W eksperymencie pilotażowym CLASSIX osiągnął około 2,21-krotne przyspieszenie. Dodatkowe badanie wykazało różnice w jakości grupowania przy zmianie promienia.

## Uruchomienie
Otworzyć notebook w Google Colab, wybrać środowisko CPU i uruchomić wszystkie komórki.

## Źródła
- Publikacja: https://arxiv.org/abs/2601.08781
- Implementacja: https://github.com/kaustubhroy1995/classix_tanimoto_manhattan
- Commit: `ea56fa7`

## Dalsze etapy
Badanie skalowalności, wielokrotne losowania oraz analiza wpływu rozmycia klastrów.
