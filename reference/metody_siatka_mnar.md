# Metody dla siatki wariantow wrazliwosci

Wypisanie i wykres obiektu klasy `siatka_mnar`. Wykres pokazuje granice
kontrastu dla kazdego wykonalnego wariantu na tle granic podstawowych.

## Usage

``` r
# S3 method for class 'siatka_mnar'
print(x, cyfry = 4, ...)

# S3 method for class 'siatka_mnar'
plot(x, ...)
```

## Arguments

- x:

  Obiekt klasy `siatka_mnar`.

- cyfry:

  Liczba cyfr znaczacych w wydruku.

- ...:

  Argumenty przekazywane dalej, obecnie nieuzywane.

## Value

[`print()`](https://rdrr.io/r/base/print.html) i
[`plot()`](https://rdrr.io/r/graphics/plot.default.html) niewidocznie
zwracaja `x`.

## Examples

``` r
siatka <- expand.grid(alfa0 = c(0, 0.2), alfa1 = c(0, 0.2),
                      beta0 = c(0.5, 1), beta1 = c(0.5, 1))
wynik <- siatka_wrazliwosci(przyklad_mnar, siatka)
print(wynik)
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
plot(wynik)

```
