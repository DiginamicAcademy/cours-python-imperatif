[← Chapitre précédent](03-les-nombres.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-variables-notions-plus-avancees.md)

# 04 - Les booléens

## Objectifs

Une valeur qui ne peut être que vraie ou fausse semble trop simple pour être
utile. En réalité, tout le programme en dépend : ce sont les booléens qui
décident, et ils se cachent dans des endroits surprenants.

À l'issue de ce chapitre, vous serez capable de :

- **Écrire** les deux seules valeurs booléennes de Python.
- **Expliquer** pourquoi `bool` est une sous-classe de `int` et ce que ça implique.
- **Utiliser** la fonction `bool()` pour déterminer la « véracité » d'une valeur.
- **Retenir** quelles valeurs sont considérées fausses dans chaque type.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## I. Deux valeurs, et pas une de plus

Un **booléen** (type `bool`) ne peut avoir que deux valeurs, **vraie** ou
**fausse** :

```python
bool_true = True
bool_false = False
```

Attention à l'écriture : `True` et `False` prennent une majuscule initiale, et ce
sont des mots réservés du langage — vous ne pouvez pas les utiliser comme noms de
variables. `true`, `TRUE` ou `vrai` soulèveraient une erreur.

---

## II. Le booléen, un entier qui s'ignore

### A. `bool` est une sous-classe de `int`

Les booléens sont une **sous-classe des nombres entiers** : `True` est équivalent
à `1` et `False` à `0`. Pour s'en convaincre, l'interpréteur Python nous retourne
`True` à la question :

```python
true_or_false = issubclass(bool, int)

print(true_or_false) # True
```

### B. On peut additionner un booléen et un entier

Grâce aux fonctionnalités de **transtypage implicite** de Python — la conversion
faite automatiquement par le langage, sans que vous l'écriviez — on peut additionner
des `bool` avec des `int` :

```python
print(True + 3) # 4
```

Ce n'est pas une coquetterie : vous manipulerez cette propriété sans le savoir
quand vous compterez des éléments valides — chaque valeur vraie comptant pour 1.
Le chapitre 11, sur les conditions, rendra ce réflexe utile.

---

## III. La fonction `bool()` : une valeur est-elle « vraie » ?

La fonction `bool()` permet de savoir si une valeur est vraie ou fausse, quel que
soit son type. Chaque type a sa manière de considérer une valeur comme **fausse** :

```python
print(bool(""))       # False
print(bool("Python")) # True pour n'importe quelle string non vide

print(bool(0))        # False
print(bool(12))       # True pour n'importe quel int différent de 0

print(bool(0.0))      # False
print(bool(-1.2))     # True pour n'importe quel float différent de 0.0

print(bool([]))       # False
print(bool([0]))      # True pour n'importe quelle liste non vide

print(bool({}))       # False
print(bool({0:0}))    # True pour n'importe quel dictionnaire non vide
```

Le motif se répète d'un type à l'autre : **le vide et le zéro sont faux, tout le
reste est vrai**. Un point de détail qui a son importance : `[0]` est **vraie**,
alors que `0` est fausse — c'est la liste qui est pleine, pas la valeur qu'elle
contient qui compte.

Retenez cette table, car elle commande les conditions : une chaîne lue au clavier
vide, une liste sans élément et un zéro se testeront tous les trois de la même
façon.

---

## Points clés

- Un booléen vaut `True` ou `False`, **avec une majuscule** ; ce sont des mots réservés.
- `bool` est une **sous-classe de `int`** : `True` vaut `1`, `False` vaut `0`.
- Le transtypage implicite autorise `True + 3`, qui donne `4`.
- `bool(valeur)` répond vrai ou faux : **le vide et le zéro sont faux**, tout le
  reste est vrai.
- `bool([0])` est `True` : c'est le **contenant** qui est jugé, pas le contenu.

---

[← Chapitre précédent](03-les-nombres.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-variables-notions-plus-avancees.md)
