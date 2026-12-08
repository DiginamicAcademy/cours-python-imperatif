[← Chapitre précédent](18-les-sets.md) · [Sommaire](Readme.md) · [Chapitre suivant →](20-les-arguments-flexibles.md)

# 19 - Les fonctions

## 0. Introduction

Jusqu'ici vous donniez vos instructions à l'ordinateur, ligne par ligne. Une
fonction, c'est un morceau de code que vous nommez une fois pour l'appeler
autant de fois que vous voulez — et que vous pouvez oublier une fois écrit.
Tout le reste du cours, et tout programme un peu honnête, repose dessus.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Au programme :

- [I. Définitions](#19-i-définitions)
- [II. Le mot clé `return`](#19-ii-le-mot-clé-return)
- [III. Valeur de retour d'une fonction](#19-iii-valeur-de-retour-dune-fonction)
- [IV. Les paramètres d'une fonction](#19-iv-les-paramètres-dune-fonction)
- [V. Hiérarchie du code](#19-v-hiérarchie-du-code)
- [VI. Les fonctions `lambda`](#19-vi-les-fonctions-lambda)
- [VII. Passage d'un paramètre par référence](#19-vii-passage-dun-paramètre-par-référence)
- [VIII. Récursivité](#19-viii-récursivité)
- [IX. Exercices](#19-ix-exercices)
- [X. Aller plus loin](#19-x-aller-plus-loin)

<a id="19-i-définitions"></a>

## I. Définitions

Les fonctions sont des **instructions préalablement définies** et qui s'appliqueront dans le code lorsque la fonction sera **appelée**.

Tout comme pour la création d'une variable (voir [le chapitre sur les variables](01-les-variables.md)), le cycle de vie d'une fonction se constitue de plusieurs étapes.

- **Définition de la fonction** : le code de la fonction est défini, en précisant ses éventuels paramètres, le code que la fonction exécute, ainsi que son éventuelle valeur de retour. Ce code est complètement isolé de l'extérieur.
- **Appel de la fonction** : le moment où le code préalablement défini par la fonction est exécuté et a un impact dans le fonctionnement du script.

```python
# Définition de la fonction
def add(a, b):
    return a + b

# Appel de la fonction
result = add(2, 3)
print(result)
```

<a id="19-ii-le-mot-clé-return"></a>

## II. Le mot clé `return`

Le mot clé `return` permet de signaler à la fonction qu'elle doit **retourner une valeur**. Une fois le `return` exécuté, nous **sortons** de la fonction et toute ligne de code qui se situerait à la suite de cette instruction `return` ne sera **jamais exécutée**.

```python
def increment(x):
    x += 1
    return x
    print("Je ne serai jamais éxécuté :(")

print(increment(2))
```

Une signature peut aussi annoncer ce que la fonction rend, avec une flèche :

```python
def increment(x: int) -> int:
    x += 1
    return x
```

`-> int` se lit « rend un entier ». C'est de la documentation, pas une contrainte :
Python n'empêche pas de rendre autre chose. Le chapitre des annotations de type
y revient en détail.

<a id="19-iii-valeur-de-retour-dune-fonction"></a>

## III. Valeur de retour d'une fonction

Une fonction retourne **toujours** quelque chose, même s'il n'y a pas de `return` dans sa définition. Ainsi la valeur retournée dans ce cas sera `None`.
`None`, c'est la valeur du rien en Python.

```python
def do_nothing():
    pass # le mot clé pass signifie que cette ligne de code ne donne aucune instruction

print(do_nothing())
```

<a id="19-iv-les-paramètres-dune-fonction"></a>

## IV. Les paramètres d'une fonction

### A. Paramètres obligatoires

Une fonction peut avoir de 0 à plusieurs paramètres. Ces paramètres représentent des **abstractions** qui symbolisent les futurs objets concrets que la fonction va rencontrer lorsque celle-ci sera **appelée**.

```python
def multiply(a, b): # a et b n'existent pas, ce sont des abstractions
    return a * b   # pour tout a et b, la fonction multiply me retournera a * b

result = multiply(2, 3) # 2 et 3 sont des objets concrets lors de l'appel de la fonction
print(result) # 6
```

### B. Paramètres par défaut

On peut définir des **paramètres par défaut**, qui seront **optionnels**, et qui prendront une certaine valeur s'ils ne sont pas présents lors de la phrase d'appel de la fonction.

```python
def dire_bonjour(name = "mystérieux inconnu"):
    return f"Coucou {name} !"

print(dire_bonjour("Stéphane")) # Coucou Stéphane !
print(dire_bonjour())           # Coucou mystérieux inconnu !
```

> ⚠️ Si vous définissez des paramètres par défaut avec des paramètres obligatoires, vous devez vous assurer que les paramètres par défaut sont déclarés après tous les paramètres requis.

<a id="19-v-hiérarchie-du-code"></a>

## V. Hiérarchie du code

### A. Ordre de déclaration et d'appel

L'interpréteur Python va exécuter le script de haut en bas. Ainsi la définition d'une fonction doit toujours se produire **avant** l'appel de cette fonction.

```python
dire_coucou()


def dire_coucou():
    print("coucou !") # name 'dire_coucou' is not defined
```

### B. Espace global et espace local

Comme explicité au début du cours, le code de **définition** d'une fonction n'est **pas accessible** depuis l'extérieur. Cet espace propre à la fonction est appelé l'**espace local**. Le code en dehors de la fonction est appelé l'**espace global**.

L'espace global est disponible pour l'espace local d'une fonction, mais les objets définis dans l'espace local d'une fonction **ne sont pas accessibles** depuis l'espace global.

```python
x = 15 # une variable x définie dans l'espace global
ma_liste = []

def truc():
# python va chercher x dans l'espace local et si il ne le trouve pas, il cherchera x dans l'espace global 
    return x

def alterer_une_liste(element):
# on peut même altérer les objets muables définis dans l'espace global depuis l'espace local
    ma_liste.append(element)

truc()
alterer_une_liste(12)

print(x)        # 15
print(ma_liste) # [12]
```

### C. Les fonctions `globals()` et `locals()`

Ces fonctions permettent de dresser la liste des objets définis dans l'espace global et dans l'espace local.

```python
from pprint import pprint

def faire_un_truc():
    variable_local = 12
    print("\nEspace local de l'intérieur de la fonction faire_un_truc: ")
    pprint(locals())

    print("\nEspace global vu depuis la fonction faire_un_truc: ")
    pprint(globals())
    
    return f"Je fais un truc avec {pi}."

pi = 3.14
faire_un_truc()

print("\nEspace global: ")
pprint(globals())

print("\nEspace local de l'espace global, c'est la même chose en fait: ")
pprint(locals())
```

On voit ici que `variable_local` n'est pas accessible depuis l'espace global, mais que l'intégralité de l'espace global depuis l'intérieur de la fonction `faire_un_truc()` est disponible.

<a id="19-vi-les-fonctions-lambda"></a>

## VI. Les fonctions `lambda`

Les fonctions `lambda` ou fonctions anonymes sont des fonctions n'ayant pas de nom et qui sont placées en paramètres d'autres fonctions. Elles sont alors appelées des `callback`.

Les fonctions anonymes sont présentes dans l'exemple de la méthode `filter()` du chapitre sur [les listes](14-les-listes.md), et dans le chapitre pour [trier un dictionnaire](16-les-dictionnaires.md).

<a id="19-vii-passage-dun-paramètre-par-référence"></a>

## VII. Passage d'un paramètre par référence

Comme nous l'avons vu lorsque nous avons parlé des [objets muables et immuables](13-les-objets-muables-et-immuables.md), certains objets sont passés par **valeur**, d'autres par **référence**. Les objets [immuables](13-les-objets-muables-et-immuables.md) comme les nombres sont passés par **valeur**, c'est-à-dire qu'une **copie** de l'objet est créée lorsqu'ils sont appelés dans la fonction, et l'objet originel **n'est pas altéré**.

Au contraire, les listes qui sont des objets **muables**, vont être passées par **référence**, c'est-à-dire par **adresse mémoire**, et seront altérées dans la fonction. On en a vu un exemple dans le code du titre « Espace global et espace local ».

<a id="19-viii-récursivité"></a>

## VIII. Récursivité

### A. Définition

Une fonction est dite **récursive** lorsqu'elle **s'appelle elle-même** à l'intérieur de sa propre définition.

```python
def factorielle(nb):
    if nb == 1:
        return 1
    else:
        return nb * factorielle(nb-1)

print(factorielle(5)) # 120 --> 5! == 5 * 4 * 3 * 2 * 1 
```

Dans cet exemple, la fonction va être appelée autant de fois que le nombre donné.

### B. Exemple concret : la recherche dichotomique

La recherche dichotomique est un algorithme de recherche pour trouver la position d'un élément dans un tableau trié. Le principe est le suivant : comparer l'élément avec la valeur de la case au milieu du tableau ; si les valeurs sont égales, la tâche est accomplie, sinon on recommence dans la moitié du tableau pertinente.

```python
liste = [1, 3, 5, 6, 7, 9, 12, 15, 18, 19, 23, 27, 30]  
  
def binary_search(li, mini, maxi, elem):
    if maxi - mini == 1:
        if li[mini] == elem:
            return mini
        return maxi

    # On teste l'élément du milieu  
    milieu = (maxi + mini) // 2  
    if li[milieu] == elem:  
        # On a eu de la chance, on est tombé sur l'élément du premier coup  
        return milieu  
    if li[milieu] > elem:  
        # L'élément au milieu de la liste est > à ce qu'on recherche  
        # Comme la liste est triée, notre élément est forcément avant le milieu
        return binary_search(li, mini, milieu - 1, elem)  
    if li[milieu] < elem:  
        # L'élément au milieu de la liste est < à ce qu'on recherche  
        # Comme la liste est triée, notre élément est forcément après le milieu
        return binary_search(li, milieu + 1, maxi, elem)
  
print(binary_search(liste, 0, len(liste) - 1, 30))
```

> 📌 Cet algorithme mériterait des améliorations, notamment une gestion de l'erreur si l'élément n'est même pas présent dans la liste.

### C. Exemple concret : parcours d'une arborescence

Parcours de l'arborescence courante.

Écrire une fonction récursive qui affiche les noms des fichiers et qui se rappelle si un répertoire est rencontré, en incrémentant l'indentation.
Pour cet exemple, vous aurez besoin d'utiliser le slash (`/`) opérateur qui, dans le cadre de `pathlib`, permet de concaténer un chemin de manière compatible avec tous les systèmes d'exploitation.

```python
import os
from pathlib import Path

def show_tree(dir=".", indent=""):
    p = Path(dir)
    if not p.is_dir():
        print(f"{indent}{dir}")
        return  # Il faut ajouter un return ici pour arrêter l'exécution si ce n'est pas un répertoire

    list_files_dirs = os.listdir(p)
    for fd in list_files_dirs:
        full_path = p / fd  # Construction du chemin complet
        print(f"{indent}{fd}")
        if full_path.is_dir():  # Utilisez full_path.is_dir() pour vérifier si c'est un répertoire
            show_tree(full_path, indent + "-- ")  # On appelle la même fonction avec le nouveau chemin

show_tree()
```

<a id="19-ix-exercices"></a>

## IX. Exercices

## Exercices

### Exercice 1 — Une fonction racine carrée

```python
# Définir une fonction square_root qui prend un paramètre et retourne la racine carrée de ce nombre (vous pouvez importer le module math)
# Appeler la fonction avec un nombre donné et afficher sa valeur de retour
```

<a id="corrections"></a>

<details>
<summary>Voir la correction</summary>

```python
# Définir une fonction square_root qui prend un paramètre et retourne la racine carrée de ce nombre (vous pouvez importer le module math)
# Appeler la fonction avec un nombre donné et afficher sa valeur de retour

import math
def square_root(number):
    return math.sqrt(number)

print(square_root(4))
```

</details>

### Exercice 2 — Une fonction qui ne retourne rien

```python
# Définir une fonction extendator qui ne prend aucun paramètre et qui ne retourne rien.
# Faire en sorte qu'elle modifie la liste déclarée dans l'espace global, en l'étendant de la liste [4, 5, 6]

liste_depart = [1, 2, 3]
```

<details>
<summary>Voir la correction</summary>

```python
# Définir une fonction extendator qui ne prend aucun paramètre et qui ne retourne rien.
# Faire en sorte qu'elle modifie la liste déclarée dans l'espace global, en l'étendant de la liste [4, 5, 6]

liste_depart = [1, 2, 3]

def extendator():
    liste_depart.extend([4, 5, 6])

extendator()

print(liste_depart)
```

C'est le cas d'école vu plus haut : la liste est un objet muable de l'espace global, il est passé par référence, donc la fonction l'altère durablement — alors qu'aucune valeur n'est retournée.

</details>

### Exercice 3 — Composer deux fonctions

```python
# Définir une fonction add qui prend deux nombres en paramètres et retourne la somme de ces deux nombres
# Définir une fonction carre qui prend un nombre en paramètre et retourne ce nombre élevé au carré
# À l'aide de ces deux fonctions, calculer la somme des carrés de 2 et 3 (2² + 3²)
# Appeler les deux fonctions et afficher le résultat
```

<details>
<summary>Voir la correction</summary>

```python
# Définir une fonction add qui prend deux nombres en paramètres et retourne la somme de ces deux nombres
# Définir une fonction carre qui prend un nombre en paramètre et retourne ce nombre élevé au carré
# À l'aide de ces deux fonctions, calculer la somme des carrés de 2 et 3 (2² + 3²)
# Appeler les deux fonctions et afficher le résultat

def add(x, y):
    return x + y

def carre(x):
    return x * x

print(add(carre(2), carre(3)))
```

</details>

### Exercice 4 — Le labyrinthe (facultatif)

```python
# Le labyrinthe
# Partant de maze[0][0] (8) dans le labyrinthe, définir une fonction récursive capable de trouver la sortie (9)
# Les 0 présents dans le labyrinthe sont les murs infranchissables
# Les 1 sont des chemins possibles
# Le parcours en diagonale est interdit
# L'entrée du labyrinthe se trouve toujours à l'indice [0][0]
# La fonction fonctionne quelle que soit la longueur et la largeur du labyrinthe
# La fonction ne prévoit pas le cas de figure suivant, où quatre 1 sont côte à côte :
# [[8, 1, 1*, 1*]
#  [0, 0, 1*, 1*] -> *quatre 1 en carré interdit boucle infinie probable
#  [0, 0, 0, 9]]

#    x = 0  1  2  3  4  5      y
maze = [[8, 1, 1, 1, 1, 0],  # 0
        [1, 0, 1, 0, 1, 0],  # 1
        [1, 0, 1, 1, 1, 1],  # 2 
        [1, 0, 0, 0, 1, 0],  # 3 
        [1, 1, 1, 0, 1, 0],  # 4      
        [0, 1, 0, 0, 1, 9]]  # 5
```

<details>
<summary>Voir la correction</summary>

```python
#    x = 0  1  2  3  4  5      y
maze = [[8, 1, 1, 1, 1, 0],  # 0
        [1, 0, 1, 0, 1, 0],  # 1
        [1, 0, 1, 1, 1, 1],  # 2 
        [1, 0, 0, 0, 1, 0],  # 3 
        [1, 1, 1, 0, 1, 0],  # 4      
        [0, 1, 0, 0, 1, 9]]  # 5

def find_maze_exit(m: list[list[int]], x: int, y: int) -> None:  
    print("Exploration aux indexs:", x, y)  
  
    if m[y][x] == 9:  
        print(x, y)  
        exit()  
  
    m[y][x] = -1  
  
    # on explore à gauche  
    if x > 0:
        # On s'assure de ne pas sortir des limites du labyrinthe  
        if m[y][x - 1] >= 1: 
            find_maze_exit(m, x - 1, y)  
  
    # on explore à droite  
    if x < len(m[0]) - 1:  
        if m[y][x + 1] >= 1:  
            find_maze_exit(m, x + 1, y)  
  
    # on explore en haut  
    if y > 0:  
        if m[y - 1][x] >= 1:  
            find_maze_exit(m, x, y - 1)  
  
    # on explore en bas  
    if y < len(m) - 1:  
        if m[y + 1][x] >= 1:  
            find_maze_exit(m, x, y + 1)  
  
  
find_maze_exit(maze, 0, 0)
```

Le marquage `m[y][x] = -1` est la clé : la case visitée cesse d'être un chemin possible, ce qui empêche la fonction de repartir en arrière et de boucler indéfiniment. C'est exactement le piège des « quatre 1 en carré » annoncé dans l'énoncé.

</details>

<a id="19-x-aller-plus-loin"></a>

## X. Aller plus loin

- La recherche dichotomique et le parcours d'arborescence de ce chapitre sont deux visages de la même idée : un problème se résout en rappelant la même fonction sur une partie plus petite du problème.
- La signature `def find_maze_exit(m: list[list[int]], x: int, y: int) -> None:` de la correction facultative annonce le chapitre suivant sur les [annotations de type](21-les-annotations-de-type.md) : vous pouvez déjà la lire comme « `m` est une liste de listes d'entiers, `x` et `y` sont des entiers ».

---

[← Chapitre précédent](18-les-sets.md) · [Sommaire](Readme.md) · [Chapitre suivant →](20-les-arguments-flexibles.md)
