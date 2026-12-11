[← Chapitre précédent](09-les-operateurs-mathematiques.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-les-structures-conditionnelles.md)

# 10 - Formatter les chaînes de caractères

## 0. Introduction

Afficher `"Résultat : 42"` ne se fait pas de la même main qu'afficher
`"Résultat : " + str(42)`. Le premier écrit un **modèle** où la valeur vient se
glisser ; le second empile des morceaux et compte sur vous pour les bonnes
conversions. Ce chapitre présente les cinq façons de faire, de la plus utilisée
à la plus artisanale.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Au programme :

- [I. Injecter des variables avec les f-strings](#10-i-injecter-des-variables-avec-les-f-strings)
- [II. Réutiliser une chaîne avec la méthode `format()`](#10-ii-réutiliser-une-chaîne-avec-la-méthode-format)
- [III. Les options de formatage](#10-iii-les-options-de-formatage)
- [IV. Concaténer avec l'opérateur `%`](#10-iv-concaténer-avec-lopérateur)
- [V. Concaténer avec l'opérateur `+`](#10-v-concaténer-avec-lopérateur)

<a id="10-i-injecter-des-variables-avec-les-f-strings"></a>

## I. Injecter des variables avec les f-strings

Pour **concaténer plusieurs variables** dans une f-string (de l'anglais *formatted string*, « chaîne formatée »), il suffit de précéder la chaîne de la lettre `f` et d'englober les variables entre `{}`.

```python
x = 2
y = 3

# va nous donner le résultat "L'addition de 2 et 3 est égale à 5"
print(f"L'addition de {x} et {y} est égale à {x + y}")

x = [1, 2, 3]

# va nous donner le résultat "la string de la liste [1, 2, 3]"
print(f"la string de la liste {x}")
```

Notez `{x + y}` : entre accolades, on peut mettre une **expression**, pas seulement un nom de variable. Et une liste s'affiche telle quelle, sans conversion manuelle.

On peut également faire des f-string multilignes.

```python
x = 12

phrase = f"""Longue phrase 
avec une variable {x}
dedans.
"""

print(phrase)
```

> 📘 **Compatibilité.** Les f-strings sont apparues avec la version 3.7 de Python
> et sont maintenant la méthode à privilégier.

<a id="10-ii-réutiliser-une-chaîne-avec-la-méthode-format"></a>

## II. Réutiliser une chaîne avec la méthode `format()`

La méthode `format()` était la méthode principale utilisée pour concaténer des variables dans une chaîne avant l'arrivée des f-strings. Reprenons l'exemple précédent.

```python
x = 2
y = 3

print("L'addition de {premier} et {second} est égale à {addition}".format(premier=x, second=y, addition=x+y))
```

On peut également l'utiliser sans nommer les paramètres, à condition de suivre quelques règles.

```python
ceci = "ceci"
cela = "cela"

# il faut le même nombre de paramètres que de {}
print("Je peut printer {} et {}".format(ceci, cela))

# ou alors on utilise des indices
print("Je peut printer {0} et {0}".format(ceci))
```

Avec les indices, un même argument peut servir plusieurs fois : c'est ce que `{0}` répété va chercher deux fois le premier paramètre.

> 📘 La fonction `format()` est toujours pertinente.
>
> Dans certains cas, elle est plus intéressante que les f-strings lorsque l'on
> veut **préparer la chaîne avant l'existence des variables** à concaténer : le
> modèle `"Bonjour {prenom}"` peut vivre dans un fichier de configuration, puis
> être rempli plus tard. Une f-string, elle, a besoin de la variable au moment où
> elle s'écrit.

<a id="10-iii-les-options-de-formatage"></a>

## III. Les options de formatage

Ces options fonctionnent avec les f-strings et avec la fonction `format()`. Elles suivent toutes la syntaxe suivante : `f"{valeur:formatage}"` - un deux-points, puis le code de formatage.

### A. « Padder » un nombre

```python
x = 123
formatage = f"formatage de {x:04d} pour être sûr qu'il est composé de 4 chiffres"
print(formatage)
```

Explications : la traduction de *to pad* est « compléter ».

- le `0` indique que l'expression doit être complétée, le cas échéant, par des zéros ;
- le `4` indique que l'expression doit contenir au moins 4 chiffres ;
- le `d` indique que l'expression doit être formatée comme un entier décimal.

> 📌 **Exemple d'utilisation.** Lorsque l'on veut harmoniser les données dans un
> tableau, ou lors du stockage de fichiers numérotés : `facture-0007.txt` se range
> dans l'ordre, `facture-7.txt` non.

### B. Formater une date

```python
from datetime import date

date_us = date(2022, 12, 24) # création d'un object date

date_fr = f"Avec des slashs, c'est quand même plus lisible : {date_us:%d/%m/%Y}"

print(date_fr)
```

Ici nous utilisons les spécifications de formatage d'un objet `date` issu de `datetime`. Vous trouverez plus de détails sur les spécifications de format de date à l'adresse suivante : <https://docs.python.org/3/library/datetime.html#datetime.date.strftime>

Résumé :

![Résumé des codes de formatage d'un objet date](assets/formatage_date.png)

### C. Tronquer une chaîne de caractères

```python
flute_a_bec = """
Souvent moquée et montrée du doigt, la flûte à bec est généralement mise de côté quand il s'agit d'être choisie quand on veut commencer un instrument. Jugée trop simple, petite, pas Rock'n Roll, et surtout associée aux cours de musique à l'école, la flûte n'a pas bonne réputation.
"""

print(f"{flute_a_bec:.35}...") # n'affichera que les 35 premiers caractères suivie de ...
```

Le point suivi d'un nombre (`:.35`) limite donc la longueur affichée : pratique pour tenir une ligne dans un tableau ou un titre.

<a id="10-iv-concaténer-avec-lopérateur"></a>

## IV. Concaténer avec l'opérateur `%`

On peut utiliser le caractère `%` pour intégrer des variables dans une chaîne préparée.

```python
age = 12

concat = "Bonjour j'ai %d ans" % age
print(concat) # sera casté en integer

concat = "Bonjour j'ai %f ans" % age
print(concat) # sera casté en float
```

Cette écriture, héritée du langage C, se lit encore dans beaucoup de scripts : `%d` pour un entier, `%f` pour un à virgule. Elle n'a plus de raison d'être dans du code neuf, mais il faut la reconnaître.

<a id="10-v-concaténer-avec-lopérateur"></a>

## V. Concaténer avec l'opérateur `+`

Fastidieux, et vulnérable aux erreurs de conversion.

```python
x = 1
y = 2

print("Je concatene " + str(x) + " et " + str(y) + " avec +, quel plaisir.")
```

Chaque valeur qui n'est pas déjà une chaîne doit passer par `str()`, faute de quoi Python refuse d'additionner du texte et un nombre. C'est précisément ce travail que les quatre écritures précédentes font à votre place.

Python 3.14 ajoute les **template strings** (`t"..."`), hors programme : trop récentes pour être partout installées.
## Exercices

### Exercice 17 - Le bulletin de naissance

```python
# Sans modifier les variables déclarées plus bas, formatez cette chaîne pour obtenir exactement le résultat suivant :
# "Bonjour, je m'appelle Bobby, j'ai 0030 ans, je suis né le May 26 1992."

# Affichez la chaîne obtenue avec print()

from datetime import date 

prenom         = "bobby"
age            = 30
date_naissance = date(1992, 5, 26)
```

*Pour aller plus loin (facultatif).* Refaites la même phrase avec la méthode `format()` et des paramètres nommés, sans f-string.

<details>
<summary>Corrigé</summary>

```python
# Sans modifier les variables déclarées plus bas, formatez cette chaîne pour obtenir exactement le résultat suivant :
# "Bonjour, je m'appelle Bobby, j'ai 0030 ans, je suis né le May 26 1992."
# Affichez la chaîne obtenue avec print()

from datetime import date 

prenom         = "bobby"
age            = 30
date_naissance = date(1992, 5, 26)

print(f"Bonjour, je m'appelle {prenom.capitalize()}, j'ai {age:04d}, je suis né le {date_naissance:%b %d %Y}")
```

Trois mécanismes du chapitre sont mobilisés d'un coup :

- `prenom.capitalize()` remet la première lettre en majuscule (méthode de chaîne, vue au chapitre précédent - rappelez-vous qu'elle **retourne** une nouvelle chaîne) ;
- `{age:04d}` comble avec des zéros pour atteindre 4 chiffres ;
- `{date_naissance:%b %d %Y}` applique les codes de `strftime` : mois abrégé, jour, année.

**Sur le mois en anglais.** L'abréviation renvoyée par `%b` dépend de la locale configurée sur la machine. Par défaut, Python n'applique pas la locale système : le mois sort donc en anglais (`May`), ce qui est exactement ce que l'énoncé attend. Si vous localizez votre environnement, la sortie changera - ce n'est pas une erreur de votre code.

</details>

---

[← Chapitre précédent](09-les-operateurs-mathematiques.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-les-structures-conditionnelles.md)
