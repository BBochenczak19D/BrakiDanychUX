# Granice efektu i analiza wrażliwości przy brakach nielosowych

Poradnik prowadzi przez pełną ścieżkę analizy na danych syntetycznych:
od danych z brakami w czynniku zakłócającym, przez granice podstawowe,
po analizę wrażliwości i porównanie wyniku z prawdą znaną z konstrukcji.

``` r

library(BrakiDanychUX)
```

## Dane o znanym efekcie

Funkcja
[`generuj_mnar()`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/generuj_mnar.md)
tworzy próbę jednostek oraz dokładną tablicę prawdopodobieństw. Wartość
czynnika zakłócającego jest częściej nieobserwowana u jednostek o
wyższym poziomie czynnika.

``` r

g <- generuj_mnar(n = 5000)
head(g$dane)
#>   zabieg wynik zaklocenie brak
#> 1      0     0          1    0
#> 2      0     0         NA    1
#> 3      0     1          1    0
#> 4      1     0          2    0
#> 5      1     0         NA    1
#> 6      0     0          0    0
g$prawda
#>   ryzyko0   ryzyko1        RD        RR 
#> 0.3854944 0.5490152 0.1635209 1.4241848
g$rozklad_w_brakach
#>       zaklocenie
#> zabieg         0         1         2
#>      0 0.2809836 0.3836075 0.3354090
#>      1 0.1757342 0.3596876 0.4645782
```

Rozkład czynnika wśród jednostek z brakiem różni się od rozkładu wśród
jednostek z obserwowaną wartością:

``` r

tab <- przygotuj_mnar(g$dane)
obserwowany <- apply(tab$obserwowane, c(2, 3), sum)
round(obserwowany / rowSums(obserwowany), 3)
#>       zaklocenie
#> zabieg     0     1     2
#>      0 0.579 0.306 0.115
#>      1 0.431 0.376 0.194
```

## Granice podstawowe

Granice podstawowe wymagają wyłącznie założeń przyczynowych metody i nie
wymagają żadnej wiedzy o rozkładzie czynnika w brakach.

``` r

podstawowe <- granice_mnar(tab)
podstawowe
#> Granice efektu przy brakach nielosowych (granice_podstawowe)
#> 
#>    wielkosc  dolna  gorna
#>  P(D_0 = 1) 0.3459 0.4114
#>  P(D_1 = 1) 0.5336 0.5783
#>          RD 0.1222 0.2324
summary(podstawowe)
#> Status: granice_podstawowe 
#> 
#> Granice podstawowe i skladniki wzoru (3):
#>  zabieg  dolna  gorna      a      b      h      c      m      M suma_r
#>       0 0.3459 0.4114 0.1898 0.2624 0.2252 0.3729 0.2586 0.5495  1.221
#>       1 0.5336 0.5783 0.2836 0.3526 0.1598 0.5093 0.4407 0.7205  1.721
#>  ryzyko_w_brakach
#>            0.4393
#>            0.6306
#> 
#> Ryzyka r_eu = P(D = 1 | E = e, U = u, R = 0):
#>       zaklocenie
#> zabieg      0      1      2
#>      0 0.2586 0.4130 0.5495
#>      1 0.4407 0.5598 0.7205
#> 
#> Kontrast:
#>  kontrast  dolna  gorna       status
#>        RD 0.1222 0.2324 zdefiniowany
```

Na dokładnej tablicy granice nie zawierają błędu próbkowania i obejmują
prawdziwe ryzyka:

``` r

dokladne <- granice_mnar(przygotuj_mnar(g$tablica, wagi = g$tablica$p))
dokladne$ryzyka[, c("zabieg", "dolna", "gorna")]
#>   zabieg     dolna     gorna
#> 1      0 0.3443311 0.4092491
#> 2      1 0.5243092 0.5704429
```

## Analiza wrażliwości

Założenie o rozkładzie czynnika w brakach ma postać ograniczeń
$`\alpha_e \le P(U = u \mid E = e, R = 1) \le \beta_e`$. Pakiet sprawdza
wykonalność parametrów przed obliczeniem.

``` r

wynik <- wrazliwosc_mnar(tab, alfa = c(0.25, 0.15), beta = c(0.45, 0.5))
summary(wynik)
#> Status: wrazliwosc_warunek_dokladny_niespelniony 
#> 
#> Granice podstawowe i skladniki wzoru (3):
#>  zabieg  dolna  gorna      a      b      h      c      m      M suma_r
#>       0 0.3459 0.4114 0.1898 0.2624 0.2252 0.3729 0.2586 0.5495  1.221
#>       1 0.5336 0.5783 0.2836 0.3526 0.1598 0.5093 0.4407 0.7205  1.721
#>  ryzyko_w_brakach
#>            0.4393
#>            0.6306
#> 
#> Ryzyka r_eu = P(D = 1 | E = e, U = u, R = 0):
#>       zaklocenie
#> zabieg      0      1      2
#>      0 0.2586 0.4130 0.5495
#>      1 0.4407 0.5598 0.7205
#> 
#> Analiza wrazliwosci, rownanie (6) i przeciecie:
#>  zabieg alfa_uzyte beta_uzyte dolna_podstawowa gorna_podstawowa
#>       0       0.15       0.50           0.3459           0.4114
#>       1       0.25       0.45           0.5336           0.5783
#>  dolna_wrazliwosc gorna_wrazliwosc dolna_przeciecie gorna_przeciecie
#>            0.3289           0.4251           0.3459           0.4114
#>            0.5319           0.5869           0.5336           0.5783
#> 
#> Kontrole wykonalnosci parametrow:
#>  zabieg alfa beta warunek_sumy iloraz_artykulu warunek_artykulu
#>       0 0.25 0.45         TRUE          0.3598             TRUE
#>       1 0.15 0.50         TRUE          0.3664             TRUE
#>  ryzyko_w_brakach zakres_dolny zakres_gorny warunek_dokladny
#>            0.4393       0.3776       0.4358            FALSE
#>            0.6306       0.5244       0.6223            FALSE
#> 
#> Kontrast:
#>  kontrast  dolna  gorna       status
#>        RD 0.1222 0.2324 zdefiniowany
plot(wynik)
```

![](poradnik_files/figure-html/unnamed-chunk-7-1.png)

## Siatka wariantów

Siatka pokazuje, które kombinacje parametrów zawężają granice. Każdy
wiersz podaje komplet czterech wartości.

``` r

siatka <- expand.grid(alfa0 = c(0, 0.15, 0.3), alfa1 = c(0, 0.15, 0.3),
                      beta0 = c(0.4, 1), beta1 = c(0.4, 1))
wyniki <- siatka_wrazliwosci(tab, siatka)
wyniki
#> Siatka wrazliwosci: 36 wariantow, wykonalnych 36, zawezajacych 32
#> 
#> Granice kontrastu RD po przecieciu:
#>       nazwa alfa0 alfa1 beta0 beta1 wykonalna  dolna  gorna zaweza
#>  wariant_01  0.00  0.00   0.4   0.4      TRUE 0.1359 0.2273   TRUE
#>  wariant_02  0.15  0.00   0.4   0.4      TRUE 0.1359 0.2273   TRUE
#>  wariant_03  0.30  0.00   0.4   0.4      TRUE 0.1480 0.2273   TRUE
#>  wariant_04  0.00  0.15   0.4   0.4      TRUE 0.1359 0.2273   TRUE
#>  wariant_05  0.15  0.15   0.4   0.4      TRUE 0.1359 0.2273   TRUE
#>  wariant_06  0.30  0.15   0.4   0.4      TRUE 0.1480 0.2273   TRUE
#>  wariant_07  0.00  0.30   0.4   0.4      TRUE 0.1359 0.2030   TRUE
#>  wariant_08  0.15  0.30   0.4   0.4      TRUE 0.1359 0.2030   TRUE
#>  wariant_09  0.30  0.30   0.4   0.4      TRUE 0.1480 0.2030   TRUE
#>  wariant_10  0.00  0.00   1.0   0.4      TRUE 0.1359 0.2324   TRUE
#>  wariant_11  0.15  0.00   1.0   0.4      TRUE 0.1359 0.2324   TRUE
#>  wariant_12  0.30  0.00   1.0   0.4      TRUE 0.1480 0.2324   TRUE
#>  wariant_13  0.00  0.15   1.0   0.4      TRUE 0.1359 0.2324   TRUE
#>  wariant_14  0.15  0.15   1.0   0.4      TRUE 0.1359 0.2324   TRUE
#>  wariant_15  0.30  0.15   1.0   0.4      TRUE 0.1480 0.2324   TRUE
#>  wariant_16  0.00  0.30   1.0   0.4      TRUE 0.1359 0.2081   TRUE
#>  wariant_17  0.15  0.30   1.0   0.4      TRUE 0.1359 0.2081   TRUE
#>  wariant_18  0.30  0.30   1.0   0.4      TRUE 0.1480 0.2081   TRUE
#>  wariant_19  0.00  0.00   0.4   1.0      TRUE 0.1222 0.2273   TRUE
#>  wariant_20  0.15  0.00   0.4   1.0      TRUE 0.1222 0.2273   TRUE
#>  wariant_21  0.30  0.00   0.4   1.0      TRUE 0.1343 0.2273   TRUE
#>  wariant_22  0.00  0.15   0.4   1.0      TRUE 0.1222 0.2273   TRUE
#>  wariant_23  0.15  0.15   0.4   1.0      TRUE 0.1222 0.2273   TRUE
#>  wariant_24  0.30  0.15   0.4   1.0      TRUE 0.1343 0.2273   TRUE
#>  wariant_25  0.00  0.30   0.4   1.0      TRUE 0.1222 0.2030   TRUE
#>  wariant_26  0.15  0.30   0.4   1.0      TRUE 0.1222 0.2030   TRUE
#>  wariant_27  0.30  0.30   0.4   1.0      TRUE 0.1343 0.2030   TRUE
#>  wariant_28  0.00  0.00   1.0   1.0      TRUE 0.1222 0.2324  FALSE
#>  wariant_29  0.15  0.00   1.0   1.0      TRUE 0.1222 0.2324  FALSE
#>  wariant_30  0.30  0.00   1.0   1.0      TRUE 0.1343 0.2324   TRUE
#>  wariant_31  0.00  0.15   1.0   1.0      TRUE 0.1222 0.2324  FALSE
#>  wariant_32  0.15  0.15   1.0   1.0      TRUE 0.1222 0.2324  FALSE
#>  wariant_33  0.30  0.15   1.0   1.0      TRUE 0.1343 0.2324   TRUE
#>  wariant_34  0.00  0.30   1.0   1.0      TRUE 0.1222 0.2081   TRUE
#>  wariant_35  0.15  0.30   1.0   1.0      TRUE 0.1222 0.2081   TRUE
#>  wariant_36  0.30  0.30   1.0   1.0      TRUE 0.1343 0.2081   TRUE
plot(wyniki)
```

![](poradnik_files/figure-html/unnamed-chunk-8-1.png)

## Naruszenie założenia

Gdy brak zależy także od wyniku, granice mogą nie obejmować prawdy,
nawet na dokładnej tablicy.

``` r

g_nar <- generuj_mnar(naruszenie = 1.5)
granice_mnar(przygotuj_mnar(g_nar$tablica, wagi = g_nar$tablica$p))
#> Granice efektu przy brakach nielosowych (granice_podstawowe)
#> 
#>    wielkosc  dolna  gorna
#>  P(D_0 = 1) 0.2829 0.3157
#>  P(D_1 = 1) 0.4278 0.4596
#>          RD 0.1121 0.1768
g_nar$prawda
#>   ryzyko0   ryzyko1        RD        RR 
#> 0.3854944 0.5490152 0.1635209 1.4241848
```
