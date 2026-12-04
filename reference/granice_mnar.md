# Granice ryzyk po interwencji i kontrastu przy brakach nielosowych

Funkcja wyznacza granice podstawowe ryzyka \\P(D_e = 1)\\ dla obu
wartosci zabiegu wedlug rownania (3) artykulu Pena (2024) oraz granice
roznicy ryzyk (RD) albo ilorazu ryzyk (RR).

## Usage

``` r
granice_mnar(dane, kontrast = c("roznica", "iloraz"))
```

## Arguments

- dane:

  Obiekt klasy `tablice_mnar` z
  [`przygotuj_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/przygotuj_mnar.md)
  albo ramka danych jednostkowych przekazywana do tej funkcji.

- kontrast:

  `"roznica"` (RD) albo `"iloraz"` (RR).

## Value

Obiekt klasy `granice_mnar`, lista ze skladnikami:

- ryzyka:

  ramka danych z kolumnami `zabieg`, `dolna`, `gorna` oraz skladnikami
  wzoru `a`, `b`, `h`, `c`, `m`, `M`, `suma_r`, `ryzyko_w_brakach`

- kontrasty:

  ramka danych z kolumnami `kontrast`, `dolna`, `gorna`, `status`

- wrazliwosc:

  `NULL`; skladnik wypelnia
  [`wrazliwosc_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/wrazliwosc_mnar.md)

- liczebnosci:

  suma wag komorek z
  [`przygotuj_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/przygotuj_mnar.md)

- parametry:

  lista: kontrast, poziomy czynnika, typ danych, macierz ryzyk
  \\r\_{eu}\\

- status:

  `"granice_podstawowe"`

## Details

Dla ramienia \\e\\ niech \\r\_{eu} = P(D = 1 \mid E = e, U = u, R =
0)\\, \\m_e = \min_u r\_{eu}\\, \\M_e = \max_u r\_{eu}\\, \\c_e = \sum_u
r\_{eu} P(U = u \mid E = 1 - e, R = 0)\\, \\a_e = P(D = 1, E = e)\\,
\\b_e = P(R = 0, E = 1 - e)\\ oraz \\h_e = P(R = 1, E = 1 - e)\\.
Granice wynosza \$\$L_e = a_e + c_e b_e + m_e h_e, \qquad U_e = a_e +
c_e b_e + M_e h_e.\$\$ Kontrasty: \\RD \in \[L_1 - U_0, U_1 - L_0\]\\,
\\RR \in \[L_1 / U_0, U_1 / L_0\]\\.

Granice wymagaja zalozen przyczynowych artykulu: czynnik \\U\\
kontroluje zaklocenie zaleznosci miedzy zabiegiem a wynikiem, a brak
zalezy od zabiegu i czynnika, lecz nie od wyniku (\\R \perp D \mid E,
U\\).

Iloraz ryzyk ma osobne reguly dla zer: \\L_0 = 0\\ zachodzi dokladnie
wtedy, gdy \\U_0 = 0\\. Dolna granica RR wynosi \\L_1 / U_0\\ przy \\U_0
\> 0\\, `Inf` przy \\U_0 = 0\\ i \\L_1 \> 0\\, a w pozostalych
przypadkach `NA`. Gorna granica wynosi \\U_1 / L_0\\ przy \\L_0 \> 0\\,
`Inf` przy \\L_0 = 0\\ i \\U_1 \> 0\\, a w pozostalych przypadkach `NA`.
Status kontrastu opisuje te przypadki.

## References

Pena, J. M. (2024). Bounds and sensitivity analysis of the causal effect
under outcome-independent MNAR confounding. arXiv 2410.06726, wersja 2.
[doi:10.48550/arXiv.2410.06726](https://doi.org/10.48550/arXiv.2410.06726)

## See also

[`wrazliwosc_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/wrazliwosc_mnar.md),
[`siatka_wrazliwosci`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/siatka_wrazliwosci.md)

## Examples

``` r
wynik <- granice_mnar(przyklad_mnar)
wynik
#> Granice efektu przy brakach nielosowych (granice_podstawowe)
#> 
#>    wielkosc   dolna  gorna
#>  P(D_0 = 1) 0.36430 0.4384
#>  P(D_1 = 1) 0.48150 0.5304
#>          RD 0.04311 0.1661
granice_mnar(przyklad_mnar, kontrast = "iloraz")$kontrasty
#>   kontrast    dolna    gorna       status
#> 1       RR 1.098334 1.455984 zdefiniowany
```
