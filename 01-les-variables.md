[← Chapitre précédent](00-03-installation-du-poste-de-travail.md) · [Sommaire](Readme.md) · [Chapitre suivant →](02-les-chaines-de-caracteres.md)

# 01 - Les variables

## 0. Introduction

Une variable, c'est une étiquette collée sur une valeur. Toute la programmation
tient presque dans cette image : on range, on retrouve, on remplace.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Au programme :

- [I. Ce que fait une variable](#01-i-ce-que-fait-une-variable)
- [II. Des noms de variables valides](#01-ii-des-noms-de-variables-valides)
- [III. Affecter, et voir ce qu'on manipule](#01-iii-affecter-et-voir-ce-quon-manipule)
- [IV. Aller plus loin](#01-iv-aller-plus-loin)

<a id="01-i-ce-que-fait-une-variable"></a>

## I. Ce que fait une variable

### A. Stocker pour réutiliser

Les variables permettent de **stocker des données** pour les réutiliser plus tard.

```python
ma_variable = 4
print(ma_variable + 3) # 7
```

Le nom `ma_variable` désigne la valeur `4`. Partout ailleurs dans le programme,
`ma_variable + 3` vaut donc `7`. Écrire `4 + 3` fonctionnerait aussi ; la variable
devient indispensable dès que la valeur arrive d'un calcul, d'un fichier ou du
clavier de l'utilisateur, ou dès qu'elle sert plusieurs fois.

### B. Le cycle de vie d'une variable

Les grandes étapes du cycle de vie d'une variable en Python sont les suivantes :

1. **Déclaration** de son nom. L'interpréteur Python se charge alors de lui donner
   un type : c'est le **typage dynamique**, vous n'écrivez jamais le type.
2. **Affectation** (ou **assignation**) d'une valeur. Le nom pointe vers une zone
   mémoire qui stocke cette valeur. Réaffecter la variable modifie son contenu.
3. **Lecture** de la variable, autant de fois que nécessaire.
4. **Suppression** automatique, gérée par Python dès qu'elle n'est plus utilisée.

Python libère ainsi toutes les variables dont on ne se sert plus, grâce au
**ramasse-miettes** (*garbage collector*).

Cette facilité d'utilisation et ce travail réalisé dans l'ombre donnent à Python un
confort de développement certain, en contrepartie d'une perte de performance :
vous ne gérez jamais la mémoire vous-même, et vous payez ce service en vitesse
d'exécution.

<a id="01-ii-des-noms-de-variables-valides"></a>

## II. Des noms de variables valides

### A. Les règles imposées par le langage

Python n'est **pas entièrement permissif** sur le nommage des variables. Certains
noms soulèvent une erreur :

- un nom ne peut pas commencer par un chiffre ;
- un nom ne peut pas contenir d'espaces ;
- un nom ne peut contenir que des caractères alphanumériques (`A-z`, `0-9`) et le
  caractère `_` ;
- certains mots sont **réservés** par le langage, comme `print`, `bool`, `break`.

Pour obtenir la liste complète des mots réservés, on utilise le module `keyword` :

```python
import keyword
print(keyword.kwlist)
```

### B. Les conventions choisies par les développeurs

Au-delà de ce qui est légal, il existe ce qui est **attendu**. La convention
retenue par la communauté Python est le format
[snake case](https://fr.wikipedia.org/wiki/Snake_case) : des mots en minuscules
reliés par des `_`, comme `nombre_de_commandes`. D'autres langages préfèrent le
[camel case](https://fr.wikipedia.org/wiki/Camel_case) (`nombreDeCommandes`) ou
d'autres syntaxes. En Python, écrivez en `snake_case` : votre code deviendra
immédiatement reconnaissable comme du Python.

<a id="01-iii-affecter-et-voir-ce-quon-manipule"></a>

## III. Affecter, et voir ce qu'on manipule

### A. Les affectations simples

Python propose **plusieurs manières** d'affecter des valeurs à des variables. Ces
méthodes sont pertinentes quand elles sont utilisées avec bon sens, en privilégiant
toujours la lisibilité du code. La première d'entre elles, l'affectation simple :

```python
a = 2
b = 3
```

Les autres formes (affectations multiples et parallèles) sont étudiées au
chapitre 05, une fois que vous aurez rencontré les tuples et les dictionnaires.

### B. Votre variable est déjà un objet

**Toute variable en Python est un `objet`.** C'est pour cela que le code suivant
s'exécute sans erreur :

```python
hello = "Hello World"
print(hello.__len__())
```

On appelle une **méthode** — ici `__len__()`, qui renvoie la longueur de la chaîne —
directement sur la valeur. Vous avez rencontré ce vocabulaire au chapitre 00.1 :
une variable Python possède des caractéristiques et sait faire des choses. Nous
n'irons pas plus loin sur ce point dans ce cours, mais gardez-le en tête : quand
vous écrivez `ma_chaine.upper()`, vous utilisez exactement le même mécanisme.

## Exercices

### Exercice 1 — Créer ses premières variables

Complétez le script suivant, puis exécutez-le.

```python
# Déclarer la variable prenom et lui affecter votre prénom

# Déclarer la variable age et lui affecter votre âge

# Déclarer la variable majeur et lui affecter un booléen, selon que vous êtes majeur(e) ou non

# Déclarer la variable voie et lui affecter le nombre à virgule (float) 9.75

# Afficher la valeur de chaque variable
```

<a id="corrections"></a>

<details>
<summary>Corrigé</summary>

```python
# Déclarer la variable prenom et lui affecter votre prénom
prenom = "Victor"

# Déclarer la variable age et lui affecter votre âge
age = 30

# Déclarer la variable majeur et lui affecter un booléen, selon que vous êtes majeur(e) ou non
majeur = True

# Déclarer la variable voie et lui affecter le nombre à virgule (float) 9.75
voie = 9.75

# Afficher la valeur de chaque variable
print(prenom, age, majeur, voie)
```

Remarquez deux pièges : le booléen s'écrit `True` avec une majuscule (le `true` des
autres langages lèverait une erreur), et le nombre à virgule s'écrit avec un point —
`9,75` serait interprété comme deux valeurs séparées par une virgule.

</details>

### Exercice 2 — Repérer les noms invalides

Le script ci-dessous ne s'exécute pas : certaines déclarations portent un nom de
variable invalide. Supprimez-les, jusqu'à ce que le script s'exécute sans erreur.

```python
break    = 3
_var     = "coucou"
123var_  = 123
%coucou% = 'ça marche là'
var_2    = 'toujours pas, non...'

print("Plus d'erreurs à signaler (ง ͠° ͟ل͜ ͡°)ง")
```

<details>
<summary>Corrigé</summary>

```python
_var  = "coucou"
var_2 = 'toujours pas, non...'

print("Plus d'erreurs à signaler ദ്ദി(˵ •̀ ᴗ - ˵ )")
```

Trois lignes ont dû disparaître :

| Nom supprimé | Règle violée |
| --- | --- |
| `break` | mot réservé par le langage |
| `123var_` | commence par un chiffre |
| `%coucou%` | contient `%`, caractère non alphanumérique |

Les deux noms conservés sont parfaitement valides : un nom peut commencer par `_`,
et un chiffre en **deuxième** position ou plus est autorisé. Le contenu du texte
affecté à `var_2` n'a aucune incidence sur la validité du nom.

</details>

<a id="01-iv-aller-plus-loin"></a>

## IV. Aller plus loin

- Référence sur les variables et les types en Python :
  <https://www.learnpython.org/en/Variables_and_Types>
- La liste des mots réservés change d'une version de Python à l'autre : comparez
  `print(keyword.kwlist)` sur votre machine avec la documentation officielle de
  votre version.

---

[← Chapitre précédent](00-03-installation-du-poste-de-travail.md) · [Sommaire](Readme.md) · [Chapitre suivant →](02-les-chaines-de-caracteres.md)
