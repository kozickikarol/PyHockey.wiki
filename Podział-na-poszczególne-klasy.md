TODO: Add descriptions
## Logika gry
### Boisko - Pitch
- Tło
- Ograniczenia
- Bramki

### Bramka - Goal
- Ograniczenia
- Player

### Dysk - Disc
- Obrazek
- Promień
- Położenie
- Prędkość

### Obijak - Mallet
- Obrazek (2 kolory)
- Promień
- Położenie - ograniczone do swojej połowy boiska
- Prędkość

### Gracz - Player
- Nazwa
- Punkty
- Obijak

### Gra - Game
- Timer
- sprawdzanie czy gra się ma skończyć (Timer, Score)

### Tablica wyników - ScoreBoard
- wyświetlanie punktów graczy
- wyświetlanie czasu (Timer)

## Fizyka gry
- kolizje dysku z ograniczeniami boiska, obijakiem (zderzenie niecentralne dwóch kul) - utrata prędkości przy odbiciu (stały współczynnik)
- implementacja dynamiki - przespieszenia + predkosc
- tarcie

## Kontroler ruchu
- Wykrywanie przedmiotu w zależności od koloru
- Zakomunikowanie gracza jeśli nie wykrywa przedmiotu

## Komunikacja przez sieć (później)
Proponuję wymianę informacji pomiędzy graczami przy użyciu formatu json
* Server
* Client