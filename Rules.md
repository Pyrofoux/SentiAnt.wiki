# Le Monde

## Introduction
Le monde de SentiAnt est organisé en grille fermée (le contour de la grille est un mur infranchissable).

## Composition
On y trouve 3 type de cases différentes :
* Les cases libres
* Les murs
* Les rochers

## Ressources du monde
Sur la carte du monde sont initialement répartis une nombre limité de ressources. Celles-ci sont instancier lors de la génération de manière **aléatoire** et **équitable**.

# Case Libre
<img src="https://raw.githubusercontent.com/Pyrofoux/SentiAnt/master/wiki/floor.png" width="100">

Une fourmis peut évoluer sur cette case.
On peut y trouver au plus une resource et les fourmis peuvent y placer au plus une phéromone.

# Les murs (ou Dirt)
<img src="https://raw.githubusercontent.com/Pyrofoux/SentiAnt/master/wiki/walll.png" width="100">

Un mur est une case sur laquelle une fourmis ne peut se déplacer. Néanmoins, elle peut prendre le temps de la creuser pour pouvoir ensuit s'y déplacer. Ainsi, elle peut y découvrir une ressource enterrée.

# Les Rochers
<img src="https://raw.githubusercontent.com/Pyrofoux/SentiAnt/master/wiki/square-rock.png" width="100">

Un rocher sur une case ne peut être impacté par une fourmis adjacente :
* elle ne peut pas s'y déplacer
* elle ne peut pas le creuser
* elle ne peut pas y appliquer une phéromone

# Ressource

<img src="https://raw.githubusercontent.com/Pyrofoux/SentiAnt/master/wiki/bread.png" width="100">

## Description
Les ressources permettent à la reine de créer des fourmis.

## Emplacement
Les ressources apparaissent sur des cases vides au début du jeu et au cours de la partie.

## Prix de création de fourmi
Par défaut: 

Ressource | Nombre de ressource | Nombre de fourmi
--- | --- | ---
Pain | 1 | 1

# Cookie
<img src="https://raw.githubusercontent.com/Pyrofoux/SentiAnt/master/wiki/cookie.jpg" width="100">

## Description
Le cookie est une entité unique du jeu. Ramener le cookie à la reine de sa fourmilière fait gagner la partie à cette fourmilière. Le cookie peut être porter par une fourmi.

## Emplacement
Le cookie est situé au milieu de la map.

# Reine
## Description
La reine est une unité immobile qui ne peut que créer des fourmis en consommant une ressource adjacent.

# Fourmi

<img src="https://raw.githubusercontent.com/Pyrofoux/SentiAnt/master/wiki/ant.png" width="100">

## Description
Les fourmis sont les unités à tous faire de la fourmilière. Le comportement de celle-ci est dicté par un script donné par le joueur.

## Donnée visible entre fourmis
Chaque fourmi possède une chaîne de caractère qui est visible par les autres fourmis. Cette chaîne sera limité en longueur.

## Point de vie
Chaque fourmi possède un certain nombre de point de vie (Par défaut : 2)

## Action
Les fourmis peuvent: 
### Se déplacer 
**Coûte une action**
### Creuser
**Coûte une action**
### Porter des ressources
**Coûte une action**
Chaque fourmi peut porter une ressource sur elle.
### Ramasser des ressources
**Coûte une action**
Pour ramasser une ressource, la fourmi doit être positionné sur la même case que cette ressource et ne pas avoir déjà une ressource sur elle.
### Poser des ressources
**Coûte une action**
Une fourmi peut poser la ressource qu'elle porte si elle en porte une.
### Attaquer d'autre fourmis
**Coûte une action**
### Poser des phéromones
**Ne coûte pas son tour à la fourmis.**
Cette action peut être réalisé en parallèle à une autre des action ci-dessus.
La fourmis applique une phéromone sur sa position.
### Passer son tour
**Coûte une action**

## Champs de vision d'une fourmi
Le champs de vision de la fourmi est limité à un carré centré sur elle. (Par défaut : 7x7)

# Les Phéromones
## Introduction

La production et l'usage de phéromone est une caractéristique propre des insectes eusociaux. La structure sociale, la cohésion des congénères, la productivité de la colonie dépendent de ces molécules odorantes.

## Usage

Lorsque vous êtes amenez à communiquer une information à plusieurs de vos fourmis, un moyen efficace emploie l'application de phéromone. Ainsi une fourmis peut placer une phéromone sur sa case : elle pourra être sentie par les autre fourmis dans un rayon de 7 (distance initial - en nombre de mouvement).

### Placer une phéromone dans le monde :

Les différents types de phéromones sont identifiées par les entiers de 0 à 31 (inclus).
Lorsqu'une fourmi applique une phéromone à sa position, toute phéromone précédente est totalement écrasée.

### Sentir une phéromone environnante :

L’odeur dégagée par une phéromone a une portée de 5 cases en distance : ci-dessous est représenté une phéromone qui a perdu 2 rangs de portée. L’odeur porte au-delà des murs et rochers.

<img src="https://raw.githubusercontent.com/Pyrofoux/SentiAnt/master/wiki/example_pheromone.png" width="250">

Lorsqu’une fourmi est à portée d’une phéromone (zone verte), celle-ci est ajoutée à la liste de phéromones perçues. Elle fait ainsi partie des paramètres d’entrée de l’algorithme des fourmis.

### Interagir avec une phéromone au sol :

Une phéromone disparaît progressivement à chaque fois qu’une fourmi passe dessus : sa portée diminue d'une unitée.
Lorsque la portée d'une phéromone est nulle, elle disparaît définitivement.

## Ordre et priorité des actions des fourmis
Les actions des fourmis sont simultanées sur toute la carte suivant cet ordre:
* Phéromones : Placer les phéromones - Effacer une phéromone
* Creuser : Retirer les bouts de terres creuser
* Attaquer: Retirer les HP aux fourmis, retirer les fourmis mortes
* Ramasser les bouts de pains ou cookie
* Déposer les bouts de pains ou cookie
* Déplacements : Déplacer les fourmis -> Effectuer le calcul de dégâts si collision + Retirer les fourmis mortes + Mettre un dégât à la phéromone sur laquelle on marche
* Apparition des nouvelles fourmis
* La Reine mange une ressource et une nouvelle apparaît sur la map
