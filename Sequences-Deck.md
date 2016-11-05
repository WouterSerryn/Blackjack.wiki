# Sequences van de Deck-class

### Constructor

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/new%20sequence%20diagrams/Deck/Sequence_Deck_Deck.png)

Constructor van Deck instantieert de cards als een nieuwe ArrayList van Card-objecten.

### clear

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/new%20sequence%20diagrams/Deck/Sequence_Deck_clear.png)

Deze methode stelt cards gelijk aan een nieuwe ArrayList van Card-objecten. Hierdoor wordt de ArrayList als het ware geleegd.

### drawCard

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/new%20sequence%20diagrams/Deck/Sequence_Deck_drawCard.png)

Deze methode haalt de bovenste kaart uit de ArrayList.

### fillDeck

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/new%20sequence%20diagrams/Deck/Sequence_Deck_fillDeck.png)

We itereren de Ranks-enumeratie binnen de iteratie van de Suit-enumeratie. Wanneer de rank niet gelijk is aan SmallAce, creëren we een nieuwe card en voegen we die toe aan de ArrayList van kaartobjecten.

### removeCard

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/new%20sequence%20diagrams/Deck/Sequence_Deck_removeCard.png)

Verwijdert de bovenste kaart uit de ArrayList van kaartobjecten.

### shuffle

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/new%20sequence%20diagrams/Deck/Sequence_Deck_shuffle.png)

Deze methode gebruikt de Collection-class om de ArrayList van kaartobjecten door elkaar te schudden.
