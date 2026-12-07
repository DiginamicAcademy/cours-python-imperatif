<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/Logo-diginamic-color-blk.png">
    <img src="assets/Logo-diginamic-color.svg" alt="Diginamic Formation" width="358">
  </picture>
</p>

# Python impératif — les fondamentaux

> Apprendre à programmer avec **Python**, dans l'approche impérative · **aucun prérequis** en programmation

## Pourquoi ce cours

Programmer, c'est écrire à la machine une suite d'instructions assez claire pour qu'elle les exécute sans qu'on ait à la relire. Ce cours prend le temps de poser cette idée brique par brique : ranger des valeurs dans des variables, les transformer, décider, répéter, regrouper dans des fonctions — puis garder chaque projet dans son propre environnement Python.

On commence par situer ce qu'on apprend ici : un programme peut s'organiser de plusieurs façons, appelées paradigmes. Ce cours prend l'approche impérative.

## À l'issue de ce cours

Vous serez capable de :

- **Écrire** des scripts Python qui lisent des valeurs, les transforment et les affichent correctement.
- **Choisir** le type qui convient à une donnée : chaîne, nombre, booléen, liste, tuple, dictionnaire, set.
- **Expliquer** ce que devient une variable quand on la passe à une fonction, selon qu'elle est muable ou immuable.
- **Formater** du texte avec les méthodes de chaînes et les littéraux de formatage (`f-strings`).
- **Traduire** un énoncé en conditions et en boucles, en évitant les pièges classiques (`break`, `continue`, boucle qui ne s'arrête jamais).
- **Découper** un programme en fonctions lisibles, avec arguments par défaut, `*args`, `**kwargs` et annotations de type.
- **Mobiliser** les modules standards, lire une documentation et installer un paquet tiers dans un environnement virtuel.
- **Mener** seul une analyse de données de l'ingestion au résultat affiché.

## Prérequis

- **Aucun prérequis en programmation.** Ni algorithme, ni autre langage, ni mathématiques au-delà du collège.
- **Python 3.11 ou plus récent.** C'est le minimum que demande le TP de fin de cours (dictionnaires ordonnés, annotations `X | Y`). Le chapitre [00.3](00-03-installation-du-poste-de-travail.md) installe la bonne version.
- **VS Code recommandé**, parce que les captures d'écran du cours le montrent ; n'importe quel éditeur de texte convient.
- **Droits d'installation de logiciels** sur la machine, et un accès réseau pour le TP (`pip install quote certifi`) — à défaut, le repli hors-ligne est fourni dans le dossier `tp/`.

## Sommaire

| # | Chapitre | # | Chapitre |
| --- | --- | --- | --- |
| 00.1 | [Deux paradigmes : impératif et objet](00-01-deux-paradigmes-programmation.md) | 12 | [Les modules standards de Python](12-les-modules-standards-de-python.md) |
| 00.2 | [Introduction à Python](00-02-introduction-a-python.md) | 13 | [Les objets muables et immuables](13-les-objets-muables-et-immuables.md) |
| 00.3 | [Installation du poste de travail](00-03-installation-du-poste-de-travail.md) | 14 | [Les listes](14-les-listes.md) |
| 01 | [Les variables](01-les-variables.md) | 15 | [Les tuples](15-les-tuples.md) |
| 02 | [Les chaînes de caractères](02-les-chaines-de-caracteres.md) | 16 | [Les boucles](16-les-boucles.md) |
| 03 | [Les nombres](03-les-nombres.md) | 17 | [Les dictionnaires](17-les-dictionnaires.md) |
| 04 | [Les booléens](04-les-booleens.md) | 18 | [Les sets](18-les-sets.md) |
| 05 | [Les variables, notions plus avancées](05-variables-notions-plus-avancees.md) | 19 | [Les fonctions](19-les-fonctions.md) |
| 06 | [Les constructeurs de types](06-les-constructeurs-de-types.md) | 20 | [Les arguments flexibles](20-les-arguments-flexibles.md) |
| 07 | [Intéragir avec l'utilisateur](07-interaction-avec-lutilisateur.md) | 21 | [Les annotations de type](21-les-annotations-de-type.md) |
| 08 | [Les méthodes de chaînes de caractères](08-les-methodes-de-chaines-de-caracteres.md) | 22 | [Les différentes documentations](22-les-differentes-documentations.md) |
| 09 | [Les opérateurs mathématiques](09-les-operateurs-mathematiques.md) | 23 | [Les modules](23-les-modules.md) |
| 10 | [Formatter les chaînes de caractères](10-formatter-les-chaines-de-caracteres.md) | 24 | [Les environnements virtuels](24-les-environnements-virtuels.md) |
| 11 | [Les structures conditionnelles](11-les-structures-conditionnelles.md) |  |  |

### Et après les chapitres

|  | Support |
| --- | --- |
| 🔴 | [TP-01 - Analyser deux jeux de données](tp/TP-01-analyse-donnees.md) |
