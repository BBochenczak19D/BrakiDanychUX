# Przykladowe dane z brakami nielosowymi

Proba 2000 jednostek wygenerowana funkcja
[`generuj_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/generuj_mnar.md)
(ziarno 202706) w skrypcie `data-raw/generuj_dane.R`. Czynnik
zaklocajacy ma trzy poziomy, a brak jego wartosci zalezy od zabiegu i od
samej wartosci czynnika. Prawdziwe ryzyka po interwencji wynosza 0,3855
dla \\E = 0\\ i 0,5490 dla \\E = 1\\.

## Usage

``` r
przyklad_mnar
```

## Format

Ramka danych o 2000 wierszach i 4 zmiennych:

- zabieg:

  zabieg \\E\\, 0 albo 1

- wynik:

  wynik \\D\\, 0 albo 1

- zaklocenie:

  czynnik zaklocajacy \\U\\, poziomy 0, 1, 2; `NA` przy braku

- brak:

  wskaznik braku \\R\\: 1, gdy wartosc `zaklocenie` jest nieobserwowana

## Source

Dane symulowane, `data-raw/generuj_dane.R`.

## Examples

``` r
table(przyklad_mnar$brak, przyklad_mnar$zabieg)
#>    
#>       0   1
#>   0 712 475
#>   1 356 457
```
