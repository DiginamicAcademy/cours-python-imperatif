[← Chapitre précédent](19-les-fonctions.md) · [Sommaire](Readme.md) · [Chapitre suivant →](21-les-annotations-de-type.md)

# 20 - Les arguments flexibles

> ⏭️ **Facultatif.** Ce chapitre peut être sauté sans casser la suite : rien de ce qui suit n'en dépend. Il est là pour ceux qui veulent aller plus loin.


## 0. Introduction

Vous savez écrire `add(2, 3)`. Mais que fait-on quand on ne sait pas combien
de valeurs l'appelant va transmettre, ou quand on veut accepter des options
nommées sans multiplier les paramètres ? Deux écritures règlent ça, et vous les
croiserez dans presque toute la documentation de Python.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Au programme :

- [I. Introduction](#20-i-introduction)
- [II. `*args` : arguments de fonction positionnels](#20-ii-args -arguments-de-fonction-positionnels)
- [III. `**kwargs` : arguments de fonction par mot-clé](#20-iii-kwargs -arguments-de-fonction-par-mot-clé)
- [IV. Combinaison de `*args` et `**kwargs`](#20-iv-combinaison-de-args-et-kwargs)
- [V. Utilisations courantes](#20-v-utilisations-courantes)
- [VI. Exercices](#20-vi-exercices)
- [VII. Aller plus loin](#20-vii-aller-plus-loin)

<a id="20-i-introduction"></a>

## I. Introduction

En Python, `*args` et `**kwargs` sont des concepts puissants pour gérer les arguments de fonction de manière flexible. Ils permettent de traiter un nombre variable d'arguments positionnels (`*args`) et d'arguments par mot-clé (`**kwargs`) dans une fonction.

<a id="20-ii-args -arguments-de-fonction-positionnels"></a>

## II. `*args` : arguments de fonction positionnels

`*args` permet de passer un nombre variable d'arguments positionnels à une fonction. Lorsque vous utilisez `*args`, vous permettez à une fonction de recevoir un nombre arbitraire d'arguments, qui seront rassemblés dans un **tuple**.

```python
def ma_fonction(*args):
    for argument in args:
        print(argument)

ma_fonction(1, 2, 3, 4, 5)
```

Dans cet exemple, la fonction `ma_fonction` accepte un nombre variable d'arguments positionnels, puis les affiche un par un.

<a id="20-iii-kwargs -arguments-de-fonction-par-mot-clé"></a>

## III. `**kwargs` : arguments de fonction par mot-clé

`**kwargs` permet de passer un nombre variable d'arguments par mot-clé à une fonction. Lorsque vous utilisez `**kwargs`, vous permettez à une fonction de recevoir un nombre arbitraire d'arguments sous forme de **dictionnaire**.

Voici comment vous pouvez utiliser `**kwargs` :

```python
def ma_fonction(**kwargs):
    for cle, valeur in kwargs.items():
        print(f"{cle}: {valeur}")

ma_fonction(nom="Alice", age=30, ville="Paris")
```

Dans cet exemple, la fonction `ma_fonction` accepte un nombre variable d'arguments par mot-clé, puis les affiche avec leur nom et leur valeur.

<a id="20-iv-combinaison-de-args-et-kwargs"></a>

## IV. Combinaison de `*args` et `**kwargs`

Il est possible d'utiliser à la fois `*args` et `**kwargs` dans une même fonction pour gérer à la fois les arguments positionnels et les arguments par mot-clé :

```python
def ma_fonction(arg1, *args, **kwargs):
    print(f"arg1: {arg1}")
    for argument in args:
        print(argument)
    for cle, valeur in kwargs.items():
        print(f"{cle}: {valeur}")

ma_fonction("Premier", 2, 3, nom="Alice", age=30, ville="Paris")
```

Dans cet exemple, `arg1` est un argument positionnel, `*args` reçoit les arguments positionnels supplémentaires, et `**kwargs` reçoit les arguments par mot-clé.

<a id="20-v-utilisations-courantes"></a>

## V. Utilisations courantes

`*args` et `**kwargs` sont couramment utilisés pour créer des fonctions flexibles qui peuvent traiter un nombre variable d'arguments. Voici quelques utilisations courantes :

- Créer des wrappers de fonctions pour ajouter des fonctionnalités supplémentaires sans connaître à l'avance le nombre d'arguments que la fonction d'origine peut recevoir.
- Créer des fonctions de log pour enregistrer des informations sur les appels de fonctions, notamment les arguments et les valeurs de retour.
- Créer des fonctions utilitaires qui doivent interagir avec un grand nombre d'arguments.

<a id="20-vi-exercices"></a>

## VI. Exercices

## Exercices

### Exercice 1 — Somme et affichage avec `*args`

```python
# 1. Définissez une fonction `addition` qui prend un nombre variable d'arguments et retourne leur somme, puis appelez-la pour la tester.

# 2. Définissez une fonction `liste_arguments` qui prend un nombre variable d'arguments et les affiche, puis appelez-la pour la tester.
```

<a id="corrections"></a>

<details>
<summary>Voir la correction</summary>

```python
# 1. Définissez une fonction `addition` qui prend un nombre variable d'arguments et retourne leur somme.
def addition(*args):
    somme = sum(args)
    return somme

# Testez la fonction avec différentes séries d'arguments.
print(addition(1, 2, 3))           # Devrait afficher 6
print(addition(4, 5))              # Devrait afficher 9
print(addition(1, 2, 3, 4, 5, 6))  # Devrait afficher 21

# 2. Définissez une fonction `liste_arguments` qui prend un nombre variable d'arguments et les affiche.
def liste_arguments(*args):
    for arg in args:
        print(arg)

# Testez la fonction avec différentes séries d'arguments.
liste_arguments('a', 'b', 'c')  # Devrait afficher chaque caractère sur une nouvelle ligne
liste_arguments(1, 2, 3, 4)     # Devrait afficher chaque nombre sur une nouvelle ligne
```

</details>

### Exercice 2 — Informations et produit avec `**kwargs`

```python
# 1. Définissez une fonction `infos_personnelles` qui prend un nombre variable d'arguments par mot-clé et affiche ces informations, puis appelez-la pour la tester.

# 2. Définissez une fonction `multiplication_kwargs` qui multiplie les valeurs des arguments par mot-clé qui sont des nombres, puis appelez-la pour la tester.

# Exemple :
print(multiplication_kwargs(a=2, b=3, c=4)) # 2 * 3 * 4 => 24
print(multiplication_kwargs(a=2, b="toto", c=4)) # 2 * 4 => 8
```

<details>
<summary>Voir la correction</summary>

```python
# 1. Définissez une fonction `infos_personnelles` qui prend un nombre variable d'arguments par mot-clé et affiche ces informations.
def infos_personnelles(**kwargs):
    for cle, valeur in kwargs.items():
        print(f"{cle}: {valeur}")

# Testez la fonction avec différentes séries d'arguments.
infos_personnelles(nom="Alice", age=30, ville="Paris")
# Devrait afficher :
# nom: Alice
# age: 30
# ville: Paris

infos_personnelles(prenom="Bob", profession="Ingénieur")
# Devrait afficher :
# prenom: Bob
# profession: Ingénieur

# 2. Définissez une fonction `multiplication_kwargs` qui multiplie les valeurs des arguments par mot-clé qui sont des nombres.
def multiplication_kwargs(**kwargs):
    resultat = 1
    for cle, valeur in kwargs.items():
        if isinstance(valeur, (int, float)):
            resultat *= valeur
    return resultat

# Testez la fonction avec différentes séries d'arguments.
print(multiplication_kwargs(a=2, b=3, c=4))  # Devrait afficher 24
print(multiplication_kwargs(x=1, y=10, z=0.5))  # Devrait afficher 5.0
```

`isinstance(valeur, (int, float))` est la pièce maîtresse de la seconde fonction : c'est le test qui écarte `"toto"` sans émettre la moindre erreur.

</details>

### Exercice 3 — Tout combiner

```python
# 1. Définissez une fonction `affiche_details` qui accepte un argument positionnel, un nombre variable d'arguments positionnels et un nombre variable d'arguments par mot-clé, puis appelez-la pour la tester.
```

<details>
<summary>Voir la correction</summary>

```python
# 1. Définissez une fonction `affiche_details` qui accepte un argument positionnel, un nombre variable d'arguments positionnels et un nombre variable d'arguments par mot-clé.
def affiche_details(arg1, *args, **kwargs):
    print(f"arg1: {arg1}")
    for argument in args:
        print(f"Argument supplémentaire: {argument}")
    for cle, valeur in kwargs.items():
        print(f"{cle}: {valeur}")

# Testez la fonction avec différentes combinaisons d'arguments.
affiche_details("Principal", 1, 2, 3, nom="Alice", age=30)
# Devrait afficher :
# arg1: Principal
# Argument supplémentaire: 1
# Argument supplémentaire: 2
# Argument supplémentaire: 3
# nom: Alice
# age: 30

affiche_details("Test", a=10, b=20)
# Devrait afficher :
# arg1: Test
# a: 10
# b: 20
```

Le second appel, `affiche_details("Test", a=10, b=20)`, montre que `*args` peut fort bien ne rien recevoir du tout : le tuple est simplement vide.

</details>

<a id="20-vii-aller-plus-loin"></a>

## VII. Aller plus loin

- `sum()` employée dans la correction de l'exercice 1 est une fonction intégrée qui additionne les éléments d'une séquence : elle remplace avantageusement l'accumulateur écrit à la main dans un `for`.
- Les wrappers et les fonctions de log évoqués plus haut deviennent concrets quand on découvre les décorateurs, dans le cours consacré à la programmation orientée objet.

---

[← Chapitre précédent](19-les-fonctions.md) · [Sommaire](Readme.md) · [Chapitre suivant →](21-les-annotations-de-type.md)
