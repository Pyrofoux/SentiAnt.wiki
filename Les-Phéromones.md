# Les Phéromones

## Introduction

La production et l'usage de phéromone est une caractéristique propre des insectes eusociaux. La structure sociale, la cohésion des congénères, la productivité de la colonie dépendent de ces molécules odorantes.

## Usage

Lorsque vous êtes amenez à communiquer une information à plusieurs de vos fourmis, un moyen efficace emploie l'application de phéromone. Ainsi une fourmis peut placer une phéromone sur sa case : elle pourra être sentie par les autre fourmis dans un rayon de 7 (distance initial - en nombre de mouvement).

### Placer une phéromone dans le monde :

Les différents types de phéromones sont identifiées par les entiers de 0 à 15 (inclus).
Lorsqu'une fourmi applique une phéromone à sa position, toute phéromone précédente est totalement écrasée.

### Sentir une phéromone environnante :

L’odeur dégagée par une phéromone a une portée de 5 cases en distance : ci-dessous est représenté une phéromone qui a perdu 2 rangs de portée. L’odeur porte au-delà des murs et rochers.

<img src="https://raw.githubusercontent.com/Pyrofoux/SentiAnt/master/wiki/example_pheromone.png" width="250">

Lorsqu’une fourmi est à portée d’une phéromone (zone verte), celle-ci est ajoutée à la liste de phéromones perçues. Elle fait ainsi partie des paramètres d’entrée de l’algorithme des fourmis.

### Interagir avec une phéromone au sol :

Une phéromone disparaît progressivement à chaque fois qu’une fourmi passe dessus : sa portée diminue d'une unitée.
Lorsque la portée d'une phéromone est nulle, elle disparait définitivement.

## Voir aussi

[]()

