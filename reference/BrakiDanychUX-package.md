# BrakiDanychUX: granice efektu przyczynowego przy brakach nielosowych

Pakiet wyznacza nieparametryczne granice efektu binarnego zabiegu na
binarny wynik, gdy dyskretny czynnik zaklocajacy jest czesciowo
nieobserwowany, a brak jego wartosci zalezy od niej samej (braki
nielosowe). Metoda pochodzi z pracy Pena (2024): granice podstawowe
(rownanie 3) oraz analiza wrazliwosci sterowana ograniczeniami rozkladu
czynnika zaklocajacego w brakach (rownanie 6).

## Details

Sciezka analizy:

- [`przygotuj_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/przygotuj_mnar.md)
  zamienia dane na tablice prawdopodobienstw,

- [`granice_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/granice_mnar.md)
  wyznacza granice ryzyk i kontrastu,

- [`wrazliwosc_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/wrazliwosc_mnar.md)
  i
  [`siatka_wrazliwosci`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/siatka_wrazliwosci.md)
  zaweza granice przy jawnych zalozeniach o brakach,

- [`generuj_mnar`](https://bbochenczak19d.github.io/BrakiDanychUX/reference/generuj_mnar.md)
  tworzy dane o znanym efekcie.

## References

Pena, J. M. (2024). Bounds and sensitivity analysis of the causal effect
under outcome-independent MNAR confounding. arXiv 2410.06726, wersja 2.
[doi:10.48550/arXiv.2410.06726](https://doi.org/10.48550/arXiv.2410.06726)

## See also

Useful links:

- <https://github.com/BBochenczak19D/BrakiDanychUX>

- <https://bbochenczak19d.github.io/BrakiDanychUX/>

- Report bugs at
  <https://github.com/BBochenczak19D/BrakiDanychUX/issues>

## Author

**Maintainer**: Barbara Bocheńczak
<90689570+BBochenczak19D@users.noreply.github.com>

Other contributors:

- Marek Deja ([ORCID](https://orcid.org/0000-0003-0015-2322)) \[thesis
  advisor\]
