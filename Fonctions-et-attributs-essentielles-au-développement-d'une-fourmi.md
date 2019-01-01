# Queen

## self.SPAWNS[]

### Description
C'est une liste contenant les 8 points de création de fourmi possibles pour sa reine.

## self.SpawnAnt("name",type,position) <img src="https://raw.githubusercontent.com/Pyrofoux/SentiAnt/master/wiki/ant%20icon.png" width="20">

### Convention de nommage
QueenNOM_DE_LA_CLASSE
### Description
Fait apparaître une nouvelle fourmi à côté de la reine
### Paramètre
* name: identifiant (5 caractères maximum)
* type: type de la fourmi (quelle classe utilise t-elle?)
* position: self.SPAWNS[entier de 1 à 8]

# Ant

## Methode nouveau tour

### Syntaxe : 
   def newTurn(self,FOV,pheromones):

### Description
Permet de déclarer au jeu les actions de la fourmi et pour la fourmi de récupérer son FOV (champ de vision) et les phéromones qu'elle peut sentir. Il faut appeler les fonctions ci-dessous à l'intérieur de cette méthode.


La matrice FOV[0][x][y] permet de connaître un type de bloc proche d'une fourmi (à distance de 7 cases maximum).
FOV[1][x][y] voit les ressources : pains et cookie.
La matrice pheromones[x][y] répertorie les phéromones que la fourmi peut sentir avec la valeur associée, ou None si la case n'a pas de phéromone.
Ces coordonnées en x,y sont relatives à la position de la fourmi.

## Exemple

if FOV[1][1][2]=="Bread"

permet de tester si la fourmi voit du pain 1 case à sa droite et à 2 en bas de sa position acelle.

## self.Move(direction) <img src="https://github.com/Pyrofoux/SentiAnt/blob/master/wiki/d%C3%A9placement.png" width="20">

### Description
la fourmi se déplace dans la direction désignée.
### Paramètre
* direction: "up" ou "down" ou "right" ou "left"

## self.Attack(direction) <img src="https://github.com/Pyrofoux/SentiAnt/blob/master/wiki/attack.png" width="20">

### Description
la fourmi attaque la fourmi dans la direction désignée.
### Paramètre
* direction: "up" ou "down" ou "right" ou "left"

## self.Dig(direction) <img src="https://github.com/Pyrofoux/SentiAnt/blob/master/wiki/dig.png" width="20">

### Description
la fourmi creuse le bloc de mur dans la direction désignée.
### Paramètre
* direction: "up" ou "down" ou "right" ou "left"

## self.Pickup() <img src="https://github.com/Pyrofoux/SentiAnt/blob/master/wiki/icon%20brouette%20pleine.png" width="20">
### Description
La fourmi récupère la ressource sur sa case

## self.Drop() <img src="https://github.com/Pyrofoux/SentiAnt/blob/master/wiki/icon%20brouette%20vide.png" width="20">
### Description
La fourmi pose la ressource transportée sur sa case.

## self.Sleep <img src="https://github.com/Pyrofoux/SentiAnt/blob/master/wiki/sleep.png" width="20">
### Description
La fourmi passe son tour.

## self.Phero(scent) <img src="https://github.com/Pyrofoux/SentiAnt/blob/master/wiki/pheromone.png" width="20">

### Description
la fourmi place une phéromone sur sa case.
### Paramètre
* scent: 0 à 31

## self.getHP()
### Description
Permet de récupérer le nombre de PV restants de la fourmi

## self.getHolding()
### Description
Permet de récupérer l'objet transporté par la fourmi

### Valeurs possibles
None si la fourmi ne transporte rien

"bread" si elle transporte du pain

"cookie" si elle transporte le cookie