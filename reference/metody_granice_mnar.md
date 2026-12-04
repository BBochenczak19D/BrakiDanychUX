# Metody dla granic przy brakach nielosowych

Wypisanie, podsumowanie i wykres obiektu klasy `granice_mnar`. Wykres
pokazuje granice ryzyka po interwencji dla obu wartosci zabiegu: granice
podstawowe jako szeroki odcinek, a przy analizie wrazliwosci takze
przeciecie z granicami z rownania (6).

## Usage

``` r
# S3 method for class 'granice_mnar'
print(x, cyfry = 4, ...)

# S3 method for class 'granice_mnar'
summary(object, ...)

# S3 method for class 'summary.granice_mnar'
print(x, cyfry = 4, ...)

# S3 method for class 'granice_mnar'
plot(x, ...)
```

## Arguments

- x, object:

  Obiekt klasy `granice_mnar` albo `summary.granice_mnar`.

- cyfry:

  Liczba cyfr znaczacych w wydruku.

- ...:

  Argumenty przekazywane dalej, obecnie nieuzywane.

## Value

[`print()`](https://rdrr.io/r/base/print.html) niewidocznie zwraca `x`.
[`summary()`](https://rdrr.io/r/base/summary.html) zwraca obiekt klasy
`summary.granice_mnar` z tabela granic, skladnikami wzorow i kontrolami
wykonalnosci. [`plot()`](https://rdrr.io/r/graphics/plot.default.html)
niewidocznie zwraca `x`.

## Examples

``` r
wynik <- wrazliwosc_mnar(przyklad_mnar, alfa = c(0.2, 0.2),
                         beta = c(0.5, 0.5))
print(wynik)
#> Granice efektu przy brakach nielosowych (wrazliwosc_warunek_dokladny_niespelniony)
#> 
#>    wielkosc   dolna  gorna
#>  P(D_0 = 1) 0.36430 0.4384
#>  P(D_1 = 1) 0.48150 0.5304
#>          RD 0.04311 0.1661
summary(wynik)
#> Status: wrazliwosc_warunek_dokladny_niespelniony 
#> 
#> Granice podstawowe i skladniki wzoru (3):
#>  zabieg  dolna  gorna      a      b      h      c      m      M suma_r
#>       0 0.3643 0.4384 0.2045 0.2375 0.2285 0.3882 0.2957 0.6203  1.292
#>       1 0.4815 0.5304 0.2510 0.3560 0.1780 0.4570 0.3812 0.6556  1.556
#>  ryzyko_w_brakach
#>            0.4326
#>            0.5930
#> 
#> Ryzyka r_eu = P(D = 1 | E = e, U = u, R = 0):
#>       zaklocenie
#> zabieg      0      1      2
#>      0 0.2957 0.3761 0.6203
#>      1 0.3812 0.5191 0.6556
#> 
#> Analiza wrazliwosci, rownanie (6) i przeciecie:
#>  zabieg alfa_uzyte beta_uzyte dolna_podstawowa gorna_podstawowa
#>       0        0.2        0.5           0.3643           0.4384
#>       1        0.2        0.5           0.4815           0.5304
#>  dolna_wrazliwosc gorna_wrazliwosc dolna_przeciecie gorna_przeciecie
#>            0.3557           0.4443           0.3643           0.4384
#>            0.4691           0.5522           0.4815           0.5304
#> 
#> Kontrole wykonalnosci parametrow:
#>  zabieg alfa beta warunek_sumy iloraz_artykulu warunek_artykulu
#>       0  0.2  0.5         TRUE          0.3348             TRUE
#>       1  0.2  0.5         TRUE          0.3811             TRUE
#>  ryzyko_w_brakach zakres_dolny zakres_gorny warunek_dokladny
#>            0.4326       0.3847       0.4821             TRUE
#>            0.5930       0.4774       0.5598            FALSE
#> 
#> Kontrast:
#>  kontrast   dolna  gorna       status
#>        RD 0.04311 0.1661 zdefiniowany
plot(wynik)

```
