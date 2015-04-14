# PyHockey Wiki

## Praca z GITem
Jeśli ktoś czuje potrzebę przypomnienia sobie podstawowych komend bardzo polecam stronę:

[Git - The simple guide](http://rogerdudler.github.io/git-guide/)

## Testy
Wszelkie funkcjonalności pokrywamy testami jednostkowymi (unittest).

[Python - Unittest](https://docs.python.org/2/library/unittest.html)

Jeśli funkcjonalność wykorzystuje inne aspekty (to jest metody/zmienne globalne itp), które są pokryte innymi testami bądź mogą zmieniać się dynamicznie, imitujemy ich funkcjonalność na potrzeby tego testu przy wykorzystaniu mocków (np. definiujemy co dana metoda ma zwracać albo ile razy ma się wywołać).

[Python - Mock](http://www.voidspace.org.uk/python/mock/index.html)

Przy czym istnieją najczęściej dwie sytuacje mianowicie gdy chcielibyśmy za-mockować funkcjonalność w obrębie jednego testu (jedna funkcja) - wtedy najlepiej wykorzystać dekorator. Natomiast jeśli potrzebowalibyśmy za-mockować funkcjonalność w całym zestawie funkcji (cała klasa) - wtedy wykorzystujemy patchery które startujemy przy SetUp-ie testu.

Testy pozwalają nam zapanować nad projektem kiedy staje się on coraz większy i mała zmiana w kodzie może często zupełnie nieświadomie dla programisty zepsuć coś zupełnie innego.

## VirtualEnv
Jest to bardzo przydatne narzędzie, pozwalające stworzyć środowisko izolowane dla danego projektu. Instalacja oraz konfiguracja zajmuje około 10 min natomiast dzięki temu zyskujemy całkowitą kontrolę nad pakietami które dołączamy do projektu (ich wersjami), nie śmiecimy po całym systemie oraz co bardzo ważne możemy równolegle pracować nad wieloma projektami bez żadnych kolizji.

[VirtualEnv](https://virtualenv.pypa.io/en/latest/)

## VirtualWrapper
Tylko jako dodatek, jednak bardzo ułatwia włączanie, przełączanie pomiędzy wirtualnymi środowiskami stworzonymi przez VirutalEnv.

[VirtualEnvWrapper](https://virtualenvwrapper.readthedocs.org/en/latest/)