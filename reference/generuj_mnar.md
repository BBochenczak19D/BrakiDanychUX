# Generowanie danych z brakami nielosowymi o znanym efekcie

Procedura tworzy populacje, w ktorej czynnik zaklocajacy \\U\\ o trzech
poziomach wplywa na zabieg \\E\\, wynik \\D\\ oraz na prawdopodobienstwo
braku wartosci \\U\\ (\\R = 1\\). Braki sa nielosowe: zaleza od
nieobserwowanej wartosci \\U\\. Model: \$\$P(U = u) = (0{,}4;\\
0{,}35;\\ 0{,}25), \quad u \in \\0, 1, 2\\,\$\$ \$\$P(E = 1 \mid U = u)
= \mathrm{logit}^{-1}(-0{,}5 + 0{,}5u),\$\$ \$\$P(D = 1 \mid E, U) =
\mathrm{logit}^{-1}(-1 + 0{,}7E + 0{,}6U),\$\$ \$\$P(R = 1 \mid E, U, D)
= \mathrm{logit}^{-1}(-1{,}5 + 0{,}5E + 0{,}9U + \gamma D).\$\$ Przy
\\\gamma = 0\\ zachodzi \\R \perp D \mid E, U\\, czyli zalozenie metody.
Wartosc \\\gamma \ne 0\\ (argument `naruszenie`) tworzy wariant, w
ktorym brak zalezy takze od wyniku.

## Usage

``` r
generuj_mnar(n = 5000, ziarno = 202706, naruszenie = 0)
```

## Arguments

- n:

  Liczba jednostek w probie.

- ziarno:

  Ziarno generatora liczb losowych. Stan generatora w sesji uzytkownika
  zostaje przywrocony po zakonczeniu losowania.

- naruszenie:

  Wspolczynnik \\\gamma\\ wyniku w modelu braku; 0 oznacza spelnione
  zalozenie \\R \perp D \mid E, U\\.

## Value

Lista ze skladnikami:

- dane:

  proba jednostek: `zabieg`, `wynik`, `zaklocenie` (`NA` przy braku),
  `brak`

- pelne:

  ta sama proba z zachowana wartoscia `zaklocenie` przed maskowaniem

- tablica:

  dokladna tablica obserwowanych prawdopodobienstw w formacie
  [`przygotuj_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/przygotuj_mnar.md),
  z kolumna `p`

- prawda:

  wektor: `ryzyko0`, `ryzyko1`, `RD`, `RR`

- rozklad_w_brakach:

  macierz \\P(U = u \mid E = e, R = 1)\\, wiersze: zabieg

- parametry:

  lista parametrow modelu i wywolania

## Details

Prawdziwe ryzyko po interwencji wynika z parametrow: \\P(D_e = 1) =
\sum_u P(D = 1 \mid E = e, U = u) P(U = u)\\. Funkcja zwraca je razem z
dokladna tablica prawdopodobienstw obserwowanych (bez losowania) i proba
jednostek.

Kolejnosc losowania dla proby: \\U\\, \\E\\, \\D\\, \\R\\, kazda zmienna
wektorowo dla wszystkich jednostek.

## Examples

``` r
g <- generuj_mnar(n = 500)
head(g$dane)
#>   zabieg wynik zaklocenie brak
#> 1      1     1         NA    1
#> 2      0     0         NA    1
#> 3      1     1          1    0
#> 4      1     0         NA    1
#> 5      1     1         NA    1
#> 6      0     1          0    0
g$prawda
#>   ryzyko0   ryzyko1        RD        RR 
#> 0.3854944 0.5490152 0.1635209 1.4241848 
granice_mnar(przygotuj_mnar(g$tablica, wagi = g$tablica$p))$ryzyka[, 1:3]
#>   zabieg     dolna     gorna
#> 1      0 0.3443311 0.4092491
#> 2      1 0.5243092 0.5704429
```
