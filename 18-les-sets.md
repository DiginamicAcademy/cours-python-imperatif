[← Chapitre précédent](17-les-tuples.md) · [Sommaire](Readme.md) · [Chapitre suivant →](19-les-fonctions.md)

# 18 - Les sets

> ⏭️ **Facultatif.** Ce chapitre peut être sauté sans casser la suite : rien de ce qui suit n'en dépend. Il est là pour ceux qui veulent aller plus loin.


## 0. Introduction

Un set répond à une question très concrète : « qu'est-ce que j'ai, enlevant les
doublons ? ». Ni ordre, ni répétition : juste une collection de valeurs
différentes, et des opérations pour les comparer entre elles.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Au programme :

- [I. Définition](#18-i-définition)
- [II. Valeurs identiques interdites](#18-ii-valeurs-identiques-interdites)
- [III. Méthodes de sets entre eux](#18-iii-méthodes-de-sets-entre-eux)
- [IV. Exercices](#18-iv-exercices)
- [V. Aller plus loin](#18-v-aller-plus-loin)

<a id="18-i-définition"></a>

## I. Définition

Le set est un type de Collection dans Python. Il n'est **pas ordonné**, c'est-à-dire que l'ordre des éléments n'est pas préservé, et **non modifiable**. On ne peut ni ajouter, ni enlever des éléments après son initialisation. Il s'initialise avec des accolades. Il peut contenir tout type de données primitives (les collections sont exclues).

```python
mon_set = {"mon", "super", "set"}
```

<a id="18-ii-valeurs-identiques-interdites"></a>

## II. Valeurs identiques interdites

La grande force du set, c'est que les valeurs identiques y sont interdites ; on peut ainsi s'assurer qu'une collection ne contient aucun doublon en l'initialisant ou en la convertissant en set.

```python
duplicats_interdit = {1, 2, 3, 1}
print(duplicats_interdit) # {1, 2, 3}
```

```python
my_list = [1, 2, 3, 1]
print(set(my_list)) # {1, 2, 3}
```

<a id="18-iii-méthodes-de-sets-entre-eux"></a>

## III. Méthodes de sets entre eux

### A. `set.difference`

Retourne la différence du `set` devant la fonction avec un « . » par rapport aux `set` dans les parenthèses.

```python
set_1 = {'a', 'b', 'c', 'd', 'e', 'f'}
set_2 = {'d', 'e'}
set_3 = {'c', 'd'}

diff = set_1.difference(set_2, set_3)
print(diff) # {'a', 'b', 'f'}
```

### B. `set.intersection`

Retourne les éléments communs entre le `set` devant la fonction avec un « . » et plusieurs `set` passés dans les parenthèses.

```python
set_1 = {5, 10, 15, 20}
set_2 = {5, 35, 40}
set_3 = {5, 50, 15}

intersect = set_1.intersection(set_2, set_3)
print(intersect) # {5}
```

### C. `set_1.union(set_2)`

Retourne la réunion des deux sets sans doublons.

```python
set_1 = {"banane", "kaki", "pomme", "poire"}
set_2 = {"pomme", "orange", "rhubarbe"}

union = set_1.union(set_2)
print(union) # {'rhubarbe', 'kaki', 'orange', 'banane', 'poire', 'pomme'}
```

> 📌 [Liste exhaustive des méthodes de set](https://www.w3schools.com/python/python_sets_methods.asp).

<a id="18-iv-exercices"></a>

## IV. Exercices

## Exercices

### Exercice 1 — Union, éléments communs, éléments distincts

```python
# En appelant une méthode de set :
# Calculer l'union des deux sets
# Calculer les éléments communs aux deux sets
# Calculer les éléments qui ne sont pas en commun entre les deux sets
# Afficher chaque résultat au fur et à mesure

set_1 = {"coucou", True, 2, 't', 76, False, "test"}
set_2 = {"python", 2.2, 'x', False, "test", 76, "la réponse D"}
```

<a id="corrections"></a>

<details>
<summary>Voir la correction</summary>

```python
# En appelant une méthode de set :
# Calculer l'union des deux sets
# Calculer les éléments communs aux deux sets
# Calculer les éléments qui ne sont pas en commun entre les deux sets
# Afficher chaque résultat au fur et à mesure

set_1 = {"coucou", True, 2, 't', 76, False, "test"}
set_2 = {"python", 2.2, 'x', False, "test", 76, "la réponse D"}

print(set_1.union(set_2))
print(set_1.intersection(set_2))
print(set_1.symmetric_difference(set_2))
```

Deux particularités de ce jeu de données méritent un arrêt : `True` et `1` d'une part, `False` et `0` d'autre part, se valent en Python — un set contenant `True` et `1` ne garderait qu'une de ces deux valeurs. Et `2` (entier) comme `2.2` (flottant) sont deux valeurs différentes, toutes deux conservées.

</details>

<a id="18-v-aller-plus-loin"></a>

## V. Aller plus loin

- La liste exhaustive des méthodes de set ([w3schools](https://www.w3schools.com/python/python_sets_methods.asp)) couvre notamment `symmetric_difference()`, `isdisjoint()` et `issubset()` : la correction de l'exercice 1 en utilise une que le chapitre ne détaille pas.

---

[← Chapitre précédent](17-les-tuples.md) · [Sommaire](Readme.md) · [Chapitre suivant →](19-les-fonctions.md)
