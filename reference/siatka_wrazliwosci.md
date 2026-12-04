# Siatka wariantow analizy wrazliwosci

Funkcja powtarza
[`wrazliwosc_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/wrazliwosc_mnar.md)
dla kazdej kombinacji czterech parametrow \\(\alpha_0, \alpha_1,
\beta_0, \beta_1)\\. Kombinacje niewykonalne nie zatrzymuja obliczenia:
zostaja oznaczone w kolumnie `wykonalna` wraz z przyczyna. Siatka jest
jawna sciezka w czterowymiarowej przestrzeni parametrow; kazdy wiersz
podaje komplet wartosci.

## Usage

``` r
siatka_wrazliwosci(dane, siatka, kontrast = c("roznica", "iloraz"))
```

## Arguments

- dane:

  Obiekt klasy `tablice_mnar` z
  [`przygotuj_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/przygotuj_mnar.md)
  albo ramka danych jednostkowych przekazywana do tej funkcji.

- siatka:

  Ramka danych z kolumnami `alfa0`, `alfa1`, `beta0`, `beta1` i
  opcjonalnie `nazwa`.

- kontrast:

  `"roznica"` (RD) albo `"iloraz"` (RR).

## Value

Obiekt klasy `siatka_mnar`, lista ze skladnikami:

- wyniki:

  ramka danych: parametry, `wykonalna`, `przyczyna`, granice obu ryzyk i
  kontrastu po przecieciu oraz `zaweza` (czy ktores ryzyko ma granice
  wezsze od podstawowych)

- podstawowe:

  obiekt `granice_mnar` z granicami podstawowymi

- parametry:

  lista z rodzajem kontrastu

## Examples

``` r
siatka <- expand.grid(alfa0 = c(0, 0.2), alfa1 = c(0, 0.2),
                      beta0 = c(0.5, 1), beta1 = c(0.5, 1))
wynik <- siatka_wrazliwosci(przyklad_mnar, siatka)
wynik
#> Siatka wrazliwosci: 16 wariantow, wykonalnych 16, zawezajacych 0
#> 
#> Granice kontrastu RD po przecieciu:
#>       nazwa alfa0 alfa1 beta0 beta1 wykonalna   dolna  gorna zaweza
#>  wariant_01   0.0   0.0   0.5   0.5      TRUE 0.04311 0.1661  FALSE
#>  wariant_02   0.2   0.0   0.5   0.5      TRUE 0.04311 0.1661  FALSE
#>  wariant_03   0.0   0.2   0.5   0.5      TRUE 0.04311 0.1661  FALSE
#>  wariant_04   0.2   0.2   0.5   0.5      TRUE 0.04311 0.1661  FALSE
#>  wariant_05   0.0   0.0   1.0   0.5      TRUE 0.04311 0.1661  FALSE
#>  wariant_06   0.2   0.0   1.0   0.5      TRUE 0.04311 0.1661  FALSE
#>  wariant_07   0.0   0.2   1.0   0.5      TRUE 0.04311 0.1661  FALSE
#>  wariant_08   0.2   0.2   1.0   0.5      TRUE 0.04311 0.1661  FALSE
#>  wariant_09   0.0   0.0   0.5   1.0      TRUE 0.04311 0.1661  FALSE
#>  wariant_10   0.2   0.0   0.5   1.0      TRUE 0.04311 0.1661  FALSE
#>  wariant_11   0.0   0.2   0.5   1.0      TRUE 0.04311 0.1661  FALSE
#>  wariant_12   0.2   0.2   0.5   1.0      TRUE 0.04311 0.1661  FALSE
#>  wariant_13   0.0   0.0   1.0   1.0      TRUE 0.04311 0.1661  FALSE
#>  wariant_14   0.2   0.0   1.0   1.0      TRUE 0.04311 0.1661  FALSE
#>  wariant_15   0.0   0.2   1.0   1.0      TRUE 0.04311 0.1661  FALSE
#>  wariant_16   0.2   0.2   1.0   1.0      TRUE 0.04311 0.1661  FALSE
```
