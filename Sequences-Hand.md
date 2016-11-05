# Sequences van de Hand-class

### Constructor

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/new%20sequence%20diagrams/Hand/Sequence_Hand_Hand.png)

Deze methode instantieert de property cards als een nieuwe ArrayList van card-objecten.

### addCard

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/new%20sequence%20diagrams/Hand/Sequence_Hand_addCard.png)

Deze methode verwacht een card-object en steekt die in de ArrayList van card-objecten.

### clear

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/new%20sequence%20diagrams/Hand/Sequence_Hand_clear.png)

Deze methode herinstantiëert de property cards als een nieuwe ArrayList van card-objecten. Zo wordt de lijst als het ware geleegd.

### evaluate

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/new%20sequence%20diagrams/Hand/Sequence_Hand_evaluate.png)

Deze methode controleert of de value van de hand en wijzigt eventueel de handstate. Wanneer de value groter is dan 21 en de hand bezit een Ace, wordt deze gewijzigd naar een SmallAce. Wanneer er geen Aces zijn, wordt de handstate op’Busted’ geplaatst. Wanneer de som van de kaarten 2 is en de value van de kaarten 21, wordt de handstate op ‘Blackjack’ geplaatst. Wanneer de value van de hand 21 is en het aantal kaarten groter dan 2, wordt de handstate op Stand geplaatst.

### getValue

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/new%20sequence%20diagrams/Hand/Sequence_Hand_getValue.png)

Deze methode itereert alle kaarten in een hand an retourneert de som van de waarden.
