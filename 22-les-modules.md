[← Chapitre précédent](21-les-differentes-documentations.md) · [Sommaire](Readme.md) · [Chapitre suivant →](23-les-environnements-virtuels.md)

# 22 - Les modules

## 0. Introduction

Vous avez déjà appelé `math.sqrt()` et `input()` sans jamais écrire ces
fonctions. Elles vivent dans des **modules** : des fichiers Python que l'on
importe au lieu de les réécrire. Ce chapitre ouvre la bibliothèque livrée avec
Python - celle qu'on télécharge jamais, mais qu'on oublie souvent d'aller
regarder.

Vous savez écrire des fonctions. Un module, c'est le moment où vous acceptez
qu'elles vivent dans un autre fichier que celui que vous avez sous les yeux -
et où vous découvrez que quelqu'un a déjà écrit la moitié de ce que vous alliez
écrire.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Au programme :

- [I. Ce qu'est un module](#22-i-ce-quest-un-module)
- [II. Importer un module](#22-ii-importer-un-module)
- [III. La fonction `dir()`](#22-iii-la-fonction-dir)
- [IV. Les modules de la bibliothèque standard](#22-iv-les-modules-de-la-bibliothèque-standard)
- [V. Créer son propre module](#22-v-créer-son-propre-module)
- [VI. Installer, lister et désinstaller un package avec `pip`](#22-vi-installer-lister-et-désinstaller-un-package-avec-pip)

<a id="22-i-ce-quest-un-module"></a>

## I. Ce qu'est un module

Un **module** en Python est un fichier contenant des déclarations et des définitions de fonctions, de classes, de variables et d'instructions. Ces éléments peuvent être réutilisés dans d'autres programmes Python. Les modules sont une manière efficace d'organiser et de structurer le code pour le rendre plus lisible et réutilisable.

**Pourquoi découper en modules ?** Python ne charge rien d'avance : au démarrage, l'interpréteur n'a en mémoire qu'une poignée de modules internes, et chaque `import` va chercher le fichier au moment où le programme en a besoin. La bibliothèque standard compte près de 300 modules ; les charger tous au démarrage coûterait du temps et de la mémoire à chaque lancement, y compris pour un programme qui n'en utilise aucun. Un module importé n'est d'ailleurs chargé qu'une fois : le second `import` de la même ligne ne relit rien, Python retrouve l'objet déjà en mémoire.

```python
import sys

print("math" in sys.modules)  # False : pas encore chargé
import math
print("math" in sys.modules)  # True : chargé, et gardé pour la suite
```

> 📓 [Pypi](https://pypi.org) est un site qui propose un catalogue exhaustif des modules créés par la communauté Python afin d'étendre ses fonctionnalités.

### A. Les deux types de modules

1. **Modules intégrés (built-in modules)** : Ce sont des modules intégrés dans Python et disponibles par défaut. Par exemple, le module `math` pour les opérations mathématiques.

2. **Modules personnalisés (user-defined modules)** : Ce sont des modules que vous créez vous-même pour organiser votre code en le divisant en fichiers séparés.

<a id="22-ii-importer-un-module"></a>

## II. Importer un module

### A. L'instruction `import`

Pour utiliser un module dans votre code, vous devez l'importer à l'aide de l'instruction `import`. Par exemple, pour importer le module `math`, vous pouvez faire ceci :

```python
import math
```

### B. Les alias d'import de module

Vous pouvez importer un module sous un alias (un autre nom) en utilisant le mot-clé `as`. Par exemple, pour importer le module `math` sous l'alias `m`, vous pouvez faire ceci :

```python
import math as m
```

### C. Importer uniquement certains éléments d'un module

Si vous n'avez besoin que de certains éléments d'un module, vous pouvez les importer individuellement. Par exemple, pour importer uniquement la fonction `sqrt` du module `math`, vous pouvez faire ceci :

```python
from math import sqrt
```

```python
from random import randint

print(randint(0, 5))
```

> ⚠️ **Syntaxe déconseillée.**
>
> Sauf circonstance exceptionnelle, cette dernière syntaxe est à éviter pour deux
> raisons. Si vous créez une variable portant le même nom que la fonction
> importée, vous allez écraser cette fonction. En second lieu, les bonnes
> pratiques Python précisées dans [The Zen of Python](https://peps.python.org/pep-0020/)
> établissent qu'il faut toujours privilégier l'explicite à l'implicite, quitte à
> écrire plus de code. Ici, en précisant à chaque fois le nom du module quand on
> utilise une de ses fonctions, on est plus explicite, et notre code Python est de
> meilleure qualité.

<a id="22-iii-la-fonction-dir"></a>

## III. La fonction `dir()`

Permet de dresser une liste des fonctions disponibles dans un module. Utile pour savoir quelles fonctionnalités offre un module.

```python
import random

print(dir(random)) # Les fonctions avec des underscores _ ne sont pas utilisables
```

Les noms entourés de doubles underscores (`__name__`, `__doc__`, …) appartiennent au fonctionnement interne du module : ce sont les noms « publics », sans underscore, que vous pouvez appeler.

> 📌 Je vous renvoie à [la fonction `help`](08-les-methodes-de-chaines-de-caracteres.md) pour obtenir une aide sur la fonction particulière d'un module : `help(random.randint)` affiche la documentation de cette seule fonction.

<a id="22-iv-les-modules-de-la-bibliothèque-standard"></a>

## IV. Les modules de la bibliothèque standard

Ces modules sont inclus avec Python lors de son installation dans votre système. Pour les utiliser, vous n'avez rien à télécharger, mais vous devrez les **inclure** dans votre fichier Python avec le mot-clé `import`.

### A. Le module `random`

Permet de générer des données aléatoires.

```python
import random as rd

print(rd.randint(1, 5))         # génère un entier aléatoire entre 1 et 5 inclus
print(rd.uniform(0, 1))         # génère un float aléatoire entre 0 et 1 inclus
print(rd.randrange(0, 101, 10)) # génère un entier aléatoire entre 0 et 101 exclus avec un pas de 10
```

Ici, `import random as rd` renomme le module : on écrit `rd.randint()` au lieu de `random.randint()`. Court, mais moins lisible à la relecture.

On remarque que l'opérateur `.` signifie dans `random.randint()` que l'on utilise la fonction `randint` du module `random`.

| Méthode                                                                              | Description                                                                      |
| ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| [`random()`](https://docs.python.org/3/library/random.html#random.random)            | Génère un nombre aléatoire à virgule flottante entre 0 (inclus) et 1 (exclus).   |
| [`randint(a, b)`](https://docs.python.org/3/library/random.html#random.randint)      | Génère un nombre aléatoire entier entre `a` (inclus) et `b` (inclus).            |
| [`choice(sequence)`](https://docs.python.org/3/library/random.html#random.choice)    | Sélectionne un élément aléatoire dans une séquence.                              |
| [`shuffle(sequence)`](https://docs.python.org/3/library/random.html#random.shuffle)  | Mélange aléatoirement les éléments d'une séquence.                               |
| [`sample(sequence, k)`](https://docs.python.org/3/library/random.html#random.sample) | Sélectionne `k` éléments uniques aléatoires dans une séquence sans remplacement. |
| [`random.seed()`](https://docs.python.org/3/library/random.html#random.seed)         | Initialise le générateur de nombres aléatoires avec une valeur de départ.        |

### B. Le module `os`

Permet d'accéder aux ressources du système d'exploitation.

```python
import os

chemin = "/home/digi/Documents"

# Création d'un nouveau dossier dans mes Documents
# Documents/nouveau_dossier/os
# La fonction join gère les '\' sous windows ou les '/' sous linux et mac
dossier = os.path.join(chemin, "nouveau_dossier", "os") # "/home/digi/Documents/nouveau_dossier/os"
if not os.path.exists(dossier):
    os.makedirs(dossier)

# Suppression de l'architecture de dossier nouvellement créée
if os.path.exists(dossier):
    os.removedirs(dossier)
```

Retrouvez le `if not …` du chapitre 11 : on ne crée pas ce qui existe déjà, on ne supprime pas ce qui n'existe pas.

### C. Le module `pathlib`

Disponible depuis la version 3.6, il propose une modernisation du module `os` avec une meilleure syntaxe.

```python
from pathlib import Path

chemin  = "/home/user/Documents/doc.txt"

p = Path(chemin)         # Création d'un objet Path
p.touch(exist_ok=True)   # Création du fichier txt dans le dossier Documents
p.write_text("Coucou !") # Écrit du texte dans le fichier
print(p.read_text())     # Lecture du contenu du fichier

print(p.name)            # Print le nom du fichier
print(p.suffix)          # Print l'extension du fichier
```

Un `Path` est un **objet** qui connaît son nom, son extension, son contenu : on manipule un chemin au lieu de bricoler une chaîne de caractères. C'est l'écriture à préférer aujourd'hui. Notez que l'exemple suppose que le dossier `Documents` existe déjà : `touch()` crée un fichier, pas les dossiers qui le précèdent.

### D. Le module `math`

```python
import math

x = math.factorial(5) # factorielle vu plus tôt
y = math.sqrt(25)  # Racine carrée
z = math.sin(math.pi)  # Sinus

print(x, y, z)
```

| Méthode                                                             | Description                              |
| ------------------------------------------------------------------- | ---------------------------------------- |
| [`sqrt(x)`](https://docs.python.org/3/library/math.html#math.sqrt)  | Calcule la racine carrée de `x`.         |
| [`pow(x, y)`](https://docs.python.org/3/library/math.html#math.pow) | Calcule `x` élevé à la puissance `y`.    |
| [`exp(x)`](https://docs.python.org/3/library/math.html#math.exp)    | Calcule l'exponentielle de `x`.          |
| [`log(x)`](https://docs.python.org/3/library/math.html#math.log)    | Calcule le logarithme naturel de `x`.    |
| [`cos(x)`](https://docs.python.org/3/library/math.html#math.cos)    | Calcule le cosinus de `x` (en radians).  |
| [`sin(x)`](https://docs.python.org/3/library/math.html#math.sin)    | Calcule le sinus de `x` (en radians).    |
| [`tan(x)`](https://docs.python.org/3/library/math.html#math.tan)    | Calcule la tangente de `x` (en radians). |

### E. Le module `re`

Le module `re` est utilisé pour travailler avec des **expressions régulières** ou **expressions rationnelles**. Les expressions régulières sont des motifs de texte qui permettent de rechercher, de filtrer et de manipuler des chaînes de caractères de manière complexe.

| Méthode                                                                               | Description                                                               |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [`re.search(pattern, string)`](https://docs.python.org/3/library/re.html#re.search)   | Recherche la première occurrence de `pattern` dans `string`.              |
| [`re.match(pattern, string)`](https://docs.python.org/3/library/re.html#re.match)     | Vérifie si `string` commence par `pattern`.                               |
| [`re.findall(pattern, string)`](https://docs.python.org/3/library/re.html#re.findall) | Trouve toutes les occurrences de `pattern` dans `string`.                 |
| [`re.sub(pattern, repl, string)`](https://docs.python.org/3/library/re.html#re.sub)   | Remplace les occurrences de `pattern` par `repl` dans `string`.           |
| [`re.compile(pattern)`](https://docs.python.org/3/library/re.html#re.compile)         | Compile un modèle d'expression régulière pour une utilisation ultérieure. |
| [`re.split(pattern, string)`](https://docs.python.org/3/library/re.html#re.split)     | Divise `string` en une liste en utilisant `pattern` comme séparateur.     |

**Expressions régulières**

Les expressions régulières sont des motifs de texte qui permettent de décrire des modèles de caractères. Par exemple, l'expression régulière `\d` correspond à un chiffre. Les expressions régulières sont très puissantes pour rechercher et manipuler des chaînes de caractères.

Les expressions régulières utilisent des **métacaractères** pour définir des modèles. Voici quelques métacaractères courants :

| Métacaractère | Description                                                                      |
| ------------- | -------------------------------------------------------------------------------- |
| `.`           | Correspond à n'importe quel caractère, sauf un saut de ligne.                    |
| `*`           | Correspond à zéro ou plusieurs occurrences du caractère précédent.               |
| `+`           | Correspond à une ou plusieurs occurrences du caractère précédent.                |
| `?`           | Correspond à zéro ou une occurrence du caractère précédent.                      |
| `\`           | Permet d'échapper un métacaractère pour le traiter comme un caractère ordinaire. |
| `[]`          | Permet de spécifier un ensemble de caractères valides.                           |
| `\|`          | Permet de spécifier une alternative.                                             |

<a id="22-v-créer-son-propre-module"></a>

## V. Créer son propre module

Pour créer son propre module il suffit de créer un nouveau fichier Python. Dans le fichier où l'on veut importer ce module, un simple `import nom_du_fichier` suffit à importer tout son contenu.

Concrètement : vous écrivez vos fonctions dans `outils.py`, et n'importe quel autre script du même dossier fait `import outils` puis `outils.ma_fonction()`. Vous pratiquez ce mécanisme dès que vous découpez un exercice en deux fichiers.

> ⚠️ **Nommage du fichier.** Attention à ne pas nommer votre fichier avec le même
> nom qu'un module standard de Python comme `random.py` ou `math.py`, sous peine
> d'écraser tout leur contenu : c'est votre fichier qui serait importé à la place
> du vrai module, et l'erreur se propage loin de sa cause.

<a id="22-vi-installer-lister-et-désinstaller-un-package-avec-pip"></a>

## VI. Installer, lister et désinstaller un package avec `pip`

### A. Installer un package avec `pip`

Cf <https://pypistats.org/top>

Pour installer un package avec pip (le gestionnaire de paquets livré avec Python, qui télécharge depuis PyPI, le catalogue en ligne) sur le terminal, il suffit de rentrer la commande suivante.

```shell
pip install nom_du_package
```

Pour obtenir la liste des modules installés :

```shell
pip list
```

### B. Figer et réinstaller les dépendances

`pip freeze` écrit dans un fichier la liste exacte des packages installés, versions comprises. Ce fichier se garde avec le projet et se rejoue sur n'importe quelle machine.

```shell
pip freeze > requirements.txt
```

```shell
pip install -r requirements.txt
```

### C. Désinstaller un package

```shell
pip uninstall nom_du_package 
```

> Sous Linux, la commande s'appelle parfois `pip3` : certaines distributions réservent encore `pip` à Python 2. Si `pip` n'est pas reconnu, essayez `pip3`.

## Exercices

### Exercice 47 - Cinq nombres dans un fichier

```python
# Écrivez un script Python qui déclare cinq variables et affecte à chacune un entier aléatoire entre 0 et 100, puis écrit ces valeurs dans un fichier .txt de votre dossier "Documents"
# Le fichier doit contenir exactement cette ligne : "Voici mes 5 nombres aléatoires: X, X, X, X et X"

# Lisez le fichier et affichez son contenu avec print()

# Supprimez le fichier
```

📌 [Documentation pathlib](https://docs.python.org/fr/3/library/pathlib.html)

<details>
<summary>Corrigé</summary>

```python
import random
import pathlib

random_1 = random.randint(0, 100)
random_2 = random.randint(0, 100)
random_3 = random.randint(0, 100)
random_4 = random.randint(0, 100)
random_5 = random.randint(0, 100)

path = pathlib.Path.home() / "Documents" / "doc.txt"
path.write_text(f"Voici mes 5 nombres aléatoires: {random_1}, {random_2}, {random_3}, {random_4} et {random_5}")

# Lisez le fichier et affichez son contenu avec print()
print(path.read_text())

# Supprimez le fichier
path.unlink()
```

Trois remarques :

- `Path.home() / "Documents" / "doc.txt"` construit le chemin **selon le système** : pas besoin de savoir si le séparateur est `\` ou `/`, et le script reste valable où qu'il soit rendu. Si votre dossier personnel ne s'appelle pas `Documents` (langue ou configuration différente), adaptez simplement ce segment.
- `randint(a, b)` inclut **les deux** bornes : `randint(0, 100)` peut donc tomber sur 0 comme sur 100.
- `unlink()` supprime le fichier. Sans argument, elle échoue si le fichier n'existe pas.

*Cette version diffère volontairement de la correction d'origine*, qui écrivait un chemin Windows en dur (`C:\Users\Digivic\Documents\doc.txt`) et utilisait `randint(0, 101)` - soit un tirage possible jusqu'à 101, hors de l'intervalle demandé.

</details>

### Exercice 48 - Un âge avec `datetime`

```python
# Avec le module datetime, convertissez la chaîne de date de naissance ci-dessous en date, puis affichez l'âge de cette personne

date_naissance = "1998-04-23"
```

📌 [Documentation datetime](https://docs.python.org/fr/3/library/datetime.html)

<details>
<summary>Corrigé</summary>

```python
# Avec l'aide du module datetime, printer l'âge en années de la personne possédant la date de naissance suivante

date_naissance = "1998-04-23"
import datetime

time_delta = datetime.datetime.now() - datetime.datetime.fromisoformat(date_naissance)

print(time_delta.days//365)
```

La date est une **chaîne** au format ISO (`AAAA-MM-JJ`) : `fromisoformat()` la convertit en objet `datetime`. La soustraction de deux dates renvoie un `timedelta`, dont on lit le nombre de jours, qu'on divise par 365 en **division entière**.

Le résultat arrondit l'année bissextile au plus juste sur de longues périodes : la valeur exacte dépend du jour où vous lancez le script, puisque `now()` change à chaque exécution.

</details>

### Exercice 49 - Un trieur de fichiers (facultatif)

```python
# Importez le module zipfile et extrayez l'archive sources.zip
# Avec le module pathlib (ou os) et une boucle, parcourez les fichiers extraits et rangez-les en 5 dossiers (Musique, Videos, Images, Documents, Divers) selon les règles suivantes
# 1.  mp3, wav, flac : Musique
# 2.  avi, mp4, gif : Videos
# 3.  bmp, png, jpg : Images
# 4.  txt, pptx, csv, xls, odp, pages : Documents
# 5.  autres : Divers
```

**Préparation.** L'archive n'étant pas fournie avec le cours, fabriquez-la vous-mêmes avec ce script : il crée douze fichiers vides dans un dossier `data/`, puis les range dans `sources.zip`.

```python
import pathlib
import zipfile

racine = pathlib.Path("data")
racine.mkdir(exist_ok=True)

for index, extension in enumerate([".mp3", ".wav", ".flac", ".avi", ".mp4", ".gif",
                                   ".bmp", ".png", ".jpg", ".txt", ".csv", ".xyz"]):
    racine.joinpath(f"fichier-{index}{extension}").touch()

with zipfile.ZipFile("sources.zip", "w") as archive:
    for fichier in racine.iterdir():
        archive.write(fichier, arcname=f"data/{fichier.name}")
```

📌 [Documentation ZipFile](https://docs.python.org/fr/3/library/zipfile.html)

<details>
<summary>Corrigé</summary>

```python
import zipfile  
import pathlib  
# Extraction des fichiers contenus dans l'archive
root = zipfile.ZipFile("sources.zip", "r")  
root.extractall()  

# Instanciation d'un objet path sur la racine
root = pathlib.Path("data")  
# Création d'un objet path pour chacun des futurs dossiers
musique   = root.joinpath("Musique")  
videos    = root.joinpath("Videos")  
images    = root.joinpath("Images")  
documents = root.joinpath("Documents")  
divers    = root.joinpath("Divers")  

# Itération sur tous les éléments contenus dans la racine
for file in root.iterdir():
    # iterdir() retient aussi les dossiers, on ne veut que les fichiers
    if file.is_file():  
        match file.suffix:  
            case ".mp3" | ".wav" | ".flac":
                musique.mkdir(exist_ok=True)  
                file.rename(musique / file.name)  
            case ".avi" | ".mp4" | ".gif": 
                videos.mkdir(exist_ok=True) 
                file.rename(videos / file.name)  
            case ".bmp" | ".png" | ".jpg":  
                images.mkdir(exist_ok=True)  
                file.rename(images / file.name)  
            case ".txt" | ".pptx" | ".csv" | ".xls" | ".odp" | ".pages":
                documents.mkdir(exist_ok=True)   
                file.rename(documents / file.name)  
            case _:  
                divers.mkdir(exist_ok=True) 
                file.rename(divers / file.name)
```

Ce corrigé réunit trois chapitres :

- `match case` du chapitre 11, avec l'alternative `|` qui regroupe plusieurs valeurs dans un seul cas, et `case _` qui joue le rôle du `default` ;
- `Path.suffix` (vu plus haut) qui donne l'extension, avec le point ;
- `iterdir()` qui parcourt le dossier, filtré par `is_file()` - sinon le trieur tenterait de déplacer les dossiers qu'il vient de créer.

Les fichiers de préparation portent l'extension `.xyz` pour l'un d'eux : il doit terminer dans `Divers`, ce qui prouve que le `case _` travaille.

</details>

### Exercice 50 - Créer un module de calcul

1. Créez un module `calcul.py` qui définit des fonctions de base pour les opérations mathématiques : addition, soustraction, multiplication, et division. Utilisez des annotations de type et des docstrings pour chaque fonction.

2. Créez un fichier `main.py` qui importe le module `calcul` et appelle ses fonctions. Assurez-vous d'utiliser des annotations de type pour les variables et les fonctions.

<details>
<summary>Voir la correction</summary>

`calcul.py` :

```python
"""
Ce module contient des fonctions pour effectuer des opérations mathématiques de base.
"""

def addition(a: int, b: int) -> int:
    """
    Renvoie la somme de deux nombres.

    Args:
        a (int): Le premier nombre.
        b (int): Le deuxième nombre.
    Returns:
        int: La somme des deux nombres.
    """
    return a + b

def soustraction(a: int, b: int) -> int:
    """
    Renvoie la différence entre deux nombres.

    Args:
        a (int): Le premier nombre.
        b (int): Le deuxième nombre.
    Returns:
        int: La différence entre les deux nombres.
    """
    return a - b

def multiplication(a: int, b: int) -> int:
    """
    Renvoie le produit de deux nombres.

    Args:
        a (int): Le premier nombre.
        b (int): Le deuxième nombre.
    Returns:
        int: Le produit des deux nombres.
    """
    return a * b

def division(a: int, b: int) -> float:
    """
    Renvoie le quotient de la division de deux nombres.

    Args:
        a (int): Le dividende.
        b (int): Le diviseur.

    Returns:
        float: Le quotient de la division.

    Raises:
        ZeroDivisionError: Si le diviseur est égal à zéro.
    """
    if b == 0:
        raise ZeroDivisionError("Impossible de diviser par zéro.")
    return a / b
```

`main.py` :

```python
from calcul import addition, soustraction, multiplication, division

x: int = 10
y: int = 5

somme: int = addition(x, y)
difference: int = soustraction(x, y)
produit: int = multiplication(x, y)
quotient: float = division(x, y)

print(f"{x} + {y} = {somme}")
print(f"{x} - {y} = {difference}")
print(f"{x} * {y} = {produit}")
print(f"{x} / {y} = {quotient}")
```

L'exercice referme le cours sur un objet complet : des fonctions (chapitre 18), leurs annotations de type (chapitre 20), leurs docstrings (chapitre 21), le tout rangé dans un module importable (ce chapitre).

</details>

---

[← Chapitre précédent](21-les-differentes-documentations.md) · [Sommaire](Readme.md) · [Chapitre suivant →](23-les-environnements-virtuels.md)

