# PyHockey - wstępnie

## Cel
Celem naszego kodzenia będzie napisanie gry która będzie jak najbardziej przypominała AirHockeya. Głownym założeniem jest możliwość komunikacji z grą za pomocą kamery.

## Wykorzystywane oprogramowanie
Do obsługi kamery wykorzystamy OpenCV. Najlepiej aby każdy zapoznał się z pakietem, przykładowy tutorial.

[Python - OpenCV](https://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_tutorials.html)

Wtępnie mieliśmy używać OpenCV także do rysowania jednak po głębszej analizie prościej będzie wykorzystać pakiet PyGame, ponieważ wiele, rzeczy jest tam już gotowych do użycia.

[PyGame](http://pygame.org/news.html)

## Milestones
* Stworzenie boiska, dysku, obijaka :), gracza + zaimplementowanie ich podstawowych funkcjonalności, kolizje
* Dodanie obsługi kamery - wykrywanie kolorowego przedmiotu bądź bardzo jasnego punktu (obstawiałbym za kolorowym gdyż wtedy możliwe jest granie w gre bez świecenia jakąś diodą) + powiązanie ruchu z ruchem obijaka.
* Dodanie obsługi dwóch graczy - każdy obijak zsynchronizowany jest z ruchem swojego punktu - aby uniknąć niewykluczonej podmiany graczy można np. wykrywać inny kolor przedmiotu dla każdego gracza.
* Dodanie logiki gry AirHockey - czas/punkty
* Dodanie obsługi gry poprzez sieć - implementacja komunikacji serwer/client - pełnoprawny tryb multiplayer przez sieć - każdy ma swoją kamerę.