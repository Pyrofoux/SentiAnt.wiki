# Case Libre

Une fourmis peut évoluer sur cette case.
On peut y trouver _au plus_ une resource et les fourmis peuvent y placer _au plus_ une phéromone.

# Cookie

## Description
Le cookie est une entité unique du jeu. Ramener le cookie à la reine de sa fourmilière fait gagner la partie à cette fourmilière. Le cookie peut être porter par une fourmi.
## Emplacement
Le cookie est situé au milieu de la map.

# Fourmi

## Description
Les fourmis sont les unités à tous faire de la fourmilière. Le comportement de celle-ci est dicté par un script donné par le joueur.
## Donnée visible entre fourmis
Chaque fourmi possède une chaîne de caractère qui est visible par les autres fourmis. Cette chaîne sera limité en longueur.
## Point de vie
Chaque fourmi possède un certain nombre de point de vie (Par défaut : 2)
## Action
Les fourmis peuvent: 
* se déplacer
* creuser
* porter des ressources
* ramasser des ressources
* poser des ressources
* attaquer d'autre fourmis
* poser des phéromones](https://github.com/Pyrofoux/SentiAnt/wiki/Les-Action#appliquer-une-phéromone)
* passer son tour
## Champs de vision d'une fourmi
Le champs de vision de la fourmi est limité à un carré centré sur elle. (Par défaut : 7x7)

# Le Monde
## Introduction
Le monde de SentiAnt est organisé en grille fermée (le contour de la grille est un mur infranchissable).
### Composition
On y trouve 3 type de cases différentes :
* [Les cases libres](https://github.com/Pyrofoux/SentiAnt/wiki/Case-Libre)
* [Les murs](https://github.com/Pyrofoux/SentiAnt/wiki/Les-murs)
* [Les rochers](https://github.com/Pyrofoux/SentiAnt/wiki/Les-rochers)
### Ressources du monde
Sur la carte du monde sont initialement répartis une nombre limité de [ressources](https://github.com/Pyrofoux/SentiAnt/wiki/Ressource). Celles-ci sont instancier lors de la génération de manière **aléatoire** et **équitable**.

# Les Action d'une fourmis

## Se déplacer

**Coute une action**

## Attaquer

**Coute une action.**

## Creuser

**Coute une action.**

## Ramasser une [ressource](https://github.com/Pyrofoux/SentiAnt/wiki/Ressource)

**Coute une action.**
Pour ramasser une ressource, la fourmi doit être positionné sur la même case que cette ressource et ne pas avoir déjà une ressource sur elle.

## Porter une [ressource](https://github.com/Pyrofoux/SentiAnt/wiki/Ressource)

**Coute une action.**
Chaque fourmi peut porter une ressource sur elle.

## Poser une [ressource](https://github.com/Pyrofoux/SentiAnt/wiki/Ressource)

**Coute une action.**
Une fourmi peut poser la ressource qu'elle porte.

## Appliquer une phéromone

**Ne coute pas son tour à la fourmis.**
Cette action peut être réalisé en parallèle à une autre des action ci-dessus.
La fourmis applique une [phéromone](https://github.com/Pyrofoux/SentiAnt/wiki/Les-Phéromones) sur sa position.

# Les murs (ou Dirt)

un mur est une case sur laquelle une fourmis ne peut se déplacer. Néanmoins, elle peut prendre le temps de la [creuser](https://github.com/Pyrofoux/SentiAnt/wiki/Les-Action#creuser) pour pouvoir ensuit s'y déplacer. Ainsi, elle peut y découvrir une [ressource](https://github.com/Pyrofoux/SentiAnt/wiki/Ressource) enterrée.

## Voir également

* [Le Monde](https://github.com/Pyrofoux/SentiAnt/wiki/Le-Monde) - pour les autre types de cases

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

# Les Rochers

Un rocher sur une case ne peut être impacté par une fourmis adjacente :
* elle ne peut pas s'y [déplacer](https://github.com/Pyrofoux/SentiAnt/wiki/Les-Action#se-déplacer)
* elle ne peut pas le [creuser](https://github.com/Pyrofoux/SentiAnt/wiki/Les-Action#creuser)
* elle ne peut (_évidement_) pas y [appliquer une phéromone](https://github.com/Pyrofoux/SentiAnt/wiki/Les-Action#appliquer-une-phéromone).

## Voir également

* [Le Monde](https://github.com/Pyrofoux/SentiAnt/wiki/Le-Monde) - pour les autre types de cases

# Reine
## Description
La reine est une unité immobile qui ne peut que créer des [fourmis](https://github.com/Pyrofoux/SentiAnt/wiki/Fourmi) en consommant une [ressource](https://github.com/Pyrofoux/SentiAnt/wiki/Ressource#prix-de-création-de-fourmi) adjacent.

# Ressource
## Description
Les ressources permettent à la reine de créer des fourmis.

## Emplacement
Les ressources apparaissent sur des cases vides au début du jeu et au cours de la partie.

## Prix de création de fourmi
Par défaut: 

Ressource | Nombre de ressource | Nombre de fourmi
--- | --- | ---
Pain | 1 | 1
