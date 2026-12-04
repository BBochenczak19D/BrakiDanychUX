# Analiza wrazliwosci granic przy brakach nielosowych

Funkcja zaweza granice podstawowe, korzystajac z dodatkowych zalozen o
rozkladzie czynnika zaklocajacego wsrod jednostek z brakiem. Parametry
\\\alpha_e\\ i \\\beta_e\\ ograniczaja kazde prawdopodobienstwo \\P(U =
u \mid E = e, R = 1)\\: \\\alpha_e \le P(U = u \mid E = e, R = 1) \le
\beta_e\\ dla wszystkich poziomow \\u\\. Granice z rownania (6) artykulu
Pena (2024) wynosza \$\$L^s_e = a_e + c_e b_e + \alpha\_{1-e} h_e \sum_u
r\_{eu}, \qquad U^s_e = a_e + c_e b_e + \beta\_{1-e} h_e \sum_u
r\_{eu},\$\$ gdzie suma \\\sum_u r\_{eu}\\ jest zwykla suma ryzyk po
poziomach czynnika. Wynik koncowy jest przecieciem granic z rownania
(6), granic podstawowych z rownania (3) i przedzialu \\\[0, 1\]\\;
wszystkie konce przed przecieciem sa zwracane.

## Usage

``` r
wrazliwosc_mnar(dane, alfa, beta, kontrast = c("roznica", "iloraz"))
```

## Arguments

- dane:

  Obiekt klasy `tablice_mnar` z
  [`przygotuj_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/przygotuj_mnar.md)
  albo ramka danych jednostkowych przekazywana do tej funkcji.

- alfa, beta:

  Wektory dlugosci 2 z dolnym i gornym ograniczeniem prawdopodobienstw
  \\P(U = u \mid E = e, R = 1)\\ dla \\e = 0\\ i \\e = 1\\, nazwane
  `"0"` i `"1"` albo podane w tej kolejnosci.

- kontrast:

  `"roznica"` (RD) albo `"iloraz"` (RR).

## Value

Obiekt klasy `granice_mnar` (opis w
[`granice_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/granice_mnar.md))
ze skladnikiem `wrazliwosc`: ramka danych z koncami granic podstawowych,
granic z rownania (6) i ich przeciecia dla obu ramion. Kontrast jest
liczony z przeciecia. Skladnik `parametry$wykonalnosc` zawiera wyniki
kontroli wykonalnosci.

## Details

Parametry przechodza dwie kontrole wykonalnosci, obie konieczne:
istnienie rozkladu o sumie 1 w zadanych granicach, czyli \\0 \le
\alpha_e \le 1/K \le \beta_e \le 1\\, oraz warunek artykulu \\\alpha_e
\le \min(1, p_e / \sum_u r\_{eu}) \le \beta_e\\, gdzie \\p_e = P(D = 1
\mid E = e, R = 1)\\ jest ryzykiem obserwowanym w brakach. Naruszenie
ktorejkolwiek zatrzymuje obliczenie. Dodatkowo funkcja wyznacza dokladny
zakres wartosci \\\sum_u r\_{eu} q_u\\ dla rozkladow \\q\\ spelniajacych
ograniczenia i raportuje, czy \\p_e\\ miesci sie w tym zakresie.

## References

Pena, J. M. (2024). Bounds and sensitivity analysis of the causal effect
under outcome-independent MNAR confounding. arXiv 2410.06726, wersja 2.
[doi:10.48550/arXiv.2410.06726](https://doi.org/10.48550/arXiv.2410.06726)

## Examples

``` r
wynik <- wrazliwosc_mnar(przyklad_mnar, alfa = c(0.2, 0.2),
                         beta = c(0.5, 0.5))
wynik$wrazliwosc
#>   zabieg alfa_uzyte beta_uzyte dolna_podstawowa gorna_podstawowa
#> 1      0        0.2        0.5        0.3642678        0.4384192
#> 2      1        0.2        0.5        0.4815307        0.5303681
#>   dolna_wrazliwosc gorna_wrazliwosc dolna_przeciecie gorna_przeciecie
#> 1        0.3557385        0.4443093        0.3642678        0.4384192
#> 2        0.4690681        0.5521516        0.4815307        0.5303681
wynik$kontrasty
#>   kontrast      dolna     gorna       status
#> 1       RD 0.04311149 0.1661003 zdefiniowany
```
