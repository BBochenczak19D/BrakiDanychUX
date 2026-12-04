# Przygotowanie tablic prawdopodobienstw przy brakach w czynniku zaklocajacym

Funkcja zamienia dane jednostkowe albo dokladna tablice
prawdopodobienstw na dwie tablice, z ktorych korzystaja granice: rozklad
\\P(D, E, U, R = 0)\\ dla jednostek z obserwowanym czynnikiem
zaklocajacym oraz rozklad \\P(D, E, R = 1)\\ dla jednostek z brakiem.
Oznaczenia: \\E\\ zabieg, \\D\\ wynik, \\U\\ czynnik zaklocajacy, \\R\\
wskaznik braku (\\R = 1\\ oznacza brak wartosci \\U\\).

## Usage

``` r
przygotuj_mnar(dane, poziomy = NULL, wagi = NULL)
```

## Arguments

- dane:

  Ramka danych z kolumnami `zabieg` (0/1), `wynik` (0/1), `zaklocenie`
  (poziom czynnika albo `NA` przy braku) i `brak` (0/1).

- poziomy:

  Wektor poziomow czynnika zaklocajacego w ustalonej kolejnosci.
  Domyslnie posortowane wartosci obserwowane.

- wagi:

  Wektor nieujemnych wag wierszy albo `NULL` (kazdy wiersz ma wage 1).

## Value

Obiekt klasy `tablice_mnar`, lista ze skladnikami:

- obserwowane:

  tablica \\2 \times 2 \times K\\ z \\P(D = d, E = e, U = u, R = 0)\\;
  wymiary: wynik, zabieg, zaklocenie

- braki:

  macierz \\2 \times 2\\ z \\P(D = d, E = e, R = 1)\\; wymiary: wynik,
  zabieg

- poziomy:

  poziomy czynnika zaklocajacego

- wsparcie:

  macierz logiczna zabieg x zaklocenie: czy komorka \\(E = e, U = u, R =
  0)\\ ma dodatnia mase

- liczebnosci:

  ramka danych z suma wag i suma wag jednostek z wynikiem 1 w kazdej
  komorce zabieg, zaklocenie, brak

- typ:

  `"proba"` dla danych jednostkowych bez wag albo `"tablica"` dla danych
  z wagami

- suma_wag:

  suma wag przed normalizacja

## Details

Wejscie ma postac ramki danych z kolumnami `zabieg`, `wynik`,
`zaklocenie` i `brak`. Kazdy wiersz jest jednostka (dane z badania) albo
komorka tablicy; w drugim przypadku argument `wagi` podaje mase
prawdopodobienstwa komorki. Wagi sa normalizowane do sumy 1, wiec moga
to byc takze licznosci. Dla wierszy z `brak = 1` kolumna `zaklocenie` ma
wartosc `NA`.

## Examples

``` r
tab <- przygotuj_mnar(przyklad_mnar)
tab$wsparcie
#>       zaklocenie
#> zabieg    0    1    2
#>      0 TRUE TRUE TRUE
#>      1 TRUE TRUE TRUE
tab$liczebnosci
#>   zabieg zaklocenie brak waga waga_wynik_1
#> 1      0          0    0  399          118
#> 2      0          1    0  234           88
#> 3      0          2    0   79           49
#> 4      1          0    0  202           77
#> 5      1          1    0  183           95
#> 6      1          2    0   90           59
#> 7      0         NA    1  356          154
#> 8      1         NA    1  457          271
```
