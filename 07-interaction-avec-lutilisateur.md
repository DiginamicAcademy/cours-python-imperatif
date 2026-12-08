[← Chapitre précédent](06-les-constructeurs-de-types.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-les-methodes-de-chaines-de-caracteres.md)

# 07 - Intéragir avec l'utilisateur

## 0. Introduction

Jusqu'ici vos programmes ne savaient que réciter. Avec `input()`, ils posent une
question. Et avec cette question arrive le premier piège du parcours : tout ce
que tape l'utilisateur est du texte.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

<a id="07-i-la-fonction-input"></a>

## I. La fonction `input()`

### A. Poser une question, stocker la réponse

La fonction `input()` permet de stocker dans une variable le contenu de la chaîne de
caractères **saisie par l'utilisateur dans le terminal**. Sa signature le dit
d'entrée :

```python
input(prompt='') -> str
```

Lue de gauche à droite : elle prend une invite facultative, et la flèche annonce ce
qu'elle renvoie, `str`. C'est le format de la documentation Python ; il revient à
chaque fonction du parcours.

```python
nombre = input("Veuillez taper un nombre : ")
# une fois que l'utilisateur a appuyé sur Entrée, nombre contient ce qu'il a écrit
print(nombre)
```

Le texte passé en argument est l'**invite** : il s'affiche sur la même ligne, pendant
que l'utilisateur tape. Le programme **s'arrête** là : il attend qu'Entrée soit
appuyée pour reprendre.

Sans argument, `input()` attend silencieusement, sans rien afficher — ce qui
déroute souvent l'utilisateur, qui ne sait pas qu'on l'interroge. Écrivez toujours
une invite.

### B. Le piège : une saisie est toujours une chaîne

> ⚠️ **La fonction `input()` retourne toujours une chaîne de caractères.**

Même si l'utilisateur tape `42`, votre variable contient `"42"`, du texte. Vous
voulez un nombre ? Vous le convertissez **explicitement**, avec ce que le chapitre
précédent vous a donné :

```python
nombre = int(input("Veuillez taper un nombre entier : "))
```

L'écriture est emboîtée : `input()` lit le texte, `int()` le convertit, l'affectation
range le résultat. C'est la forme que vous écrirez couramment. Tant que vous ne
maîtrisez pas les conditions (chapitre 11), cette conversion peut échouer si
l'utilisateur tape autre chose qu'un nombre : le programme s'arrête sur une erreur,
et c'est acceptable à ce stade.

## Exercices

### Exercice 1 — Recueillir une fiche

Complétez le script : demandez le nom, le prénom et l'âge de l'utilisateur, puis
affectez chaque réponse à une variable, puis affichez toutes les informations à la fin du script.

```python
# Appeler la fonction input pour recueillir le nom, le prénom et l'âge

# Afficher toutes les informations à la fin du script
```

<a id="corrections"></a>

<details>
<summary>Corrigé</summary>

```python
nom     = input("Insérez votre nom : ")
prenom  = input("Insérez votre prénom : ")
age     = input("Insérez votre âge : ")

print(nom)
print(prenom)
print(age)
```

On peut aussi tout afficher en une ligne : `print(nom, prenom, age)`. Remarquez
qu'`age` reste une **chaîne** : elle ne permet aucun calcul tant qu'elle n'est pas
convertis en `int`.

</details>

### Exercice 2 — Calculer à partir d'une saisie

Complétez le script : demandez à l'utilisateur un nombre entier, puis affichez ce
nombre auquel vous aurez préalablement ajouté `3.14`.

```python
# Appeler la fonction input pour demander à l'utilisateur de donner un nombre entier

# Afficher la valeur obtenue à laquelle on a préalablement ajouté 3.14
```

<details>
<summary>Corrigé</summary>

```python
nombre = input("Donnez un nombre entier : ")
print(int(nombre) + 3.14)
```

Sans le `int(...)`, l'interpréteur tenterait `"25" + 3.14` et lèverait une erreur de
types : on ne additionne pas une chaîne et un flottant. Notez aussi le résultat : un
`int` additionné à un `float` donne un `float`.

Pour s'en convaincre, remplacez un instant `print(int(nombre) + 3.14)` par
`print(type(int(nombre) + 3.14))`.

</details>

---

[← Chapitre précédent](06-les-constructeurs-de-types.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-les-methodes-de-chaines-de-caracteres.md)
