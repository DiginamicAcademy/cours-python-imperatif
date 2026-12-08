---
marp: true
theme: default
style: |
  section {background-color: #121114; font-size: 20px}
  h1,h2,h3 {color: #8393f0}
  p,ul,li,td,th {color: #ccc}
  section table {font-size: 0.85em}
  section table td {background-color: #121114}
  section table th {background-color: #272133; font-weight: bolder}
  pre {background-color: #17151a; color: #ccc}
  blockquote {border: 2px green solid; border-left-width: 15px; padding: 0.5em 15px;font-style: italic }
  section.lead {text-align: center}
  section.lead h1 {font-size: 2em}
  section.section {text-align: center}
  section.statement {text-align: center}
  section.exercise {border-top: 10px solid #4a90d9}
  section.correction {border-top: 10px solid #67b26f}
  section.synthese {border-top: 10px solid #8393f0}
  section.synthese .synthese-label {
    position: absolute;
    top: 1.1em;
    right: 2.4em;
    margin: 0;
    font-size: 0.55em;
    letter-spacing: 0.22em;
    color: #8393f0;
  }
paginate: true
header: "Python impératif — les fondamentaux"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"

---

<!-- _class: lead -->

# Python impératif — les fondamentaux

## De la variable à l'environnement virtuel

---

<!-- _class: statement -->

> On n'apprend pas Python. On apprend à décrire des étapes, et Python exécute ce qu'on écrit — littéralement.

---

## Ce que couvre ce cours

- Les briques que vous retrouverez dans tous les langages et tous les projets.
- Un travail pratique clos le cours : il mobilise l'ensemble de ces briques sur un jeu de données réel.

---

## Le programme des 24 chapitres

| # | Chapitre | # | Chapitre | # | Chapitre |
|---|---|---|---|---|---|
| 00.1 | Deux paradigmes | 07 | Interagir avec l'utilisateur | 16 | Les dictionnaires |
| 00.2 | Introduction à Python | 08 | Méthodes de chaînes | 17 | Les tuples |
| 00.3 | Installation du poste | 09 | Opérateurs mathématiques | 18 | Les sets |
| 01 | Les variables | 10 | Formater les chaînes | 19 | Les fonctions |
| 02 | Les chaînes de caractères | 11 | Conditions | 20 | Arguments flexibles |
| 03 | Les nombres | 12 | Modules standards | 21 | Annotations de type |
| 04 | Les booléens | 13 | Muable et immuable | 22 | Documentation |
| 05 | Les affectations | 14 | Les listes | 23 | Les modules |
| 06 | Constructeurs de types | 15 | Les boucles | 24 | Environnements virtuels |

---

<!-- _class: lead -->

# 00.1 - Deux paradigmes de programmation

## Comment on organise un programme

---

## La programmation impérative

- Un paradigme qui utilise des instructions pour modifier l'**état** d'un programme.
- Le programmeur décrit explicitement les étapes, la machine les exécute dans l'ordre.
- La métaphore de la recette : on écrit tout, du préchauffage du four à la sortie du four.
- L'ordinateur est un cuisinier très obéissant et très littéral.
- **C'est le paradigme de ce cours.**

---

## Impératif, déclaratif, objet

**Impératif** : les étapes, dans l'ordre.

```python
total = 0
total = total + 3
print(total)
```

**Déclaratif** : le résultat voulu, la machine choisit comment.

```sql
SELECT nom FROM clients WHERE ville = 'Lyon';
```

**Objet** : des responsabilités, pas des étapes.

```python
class Chien:
    def aboyer(self):
        print("Wouf")
```

---

<!-- _class: lead -->

# 00.2 - Introduction à Python

## Un langage interprété, et alors ?

---

## Interprété, et donc lisible

- Créé par **Guido van Rossum**, version 1.0 publiée en **1991** ; exécuté ligne par ligne par un **interpréteur**, sans phase de compilation.
- Vous écrivez un fichier `.py` et vous le lancez directement.
- L'interpréteur s'arrête où est le problème et affiche un message qui dit où chercher.
- Le prix du confort : une exécution généralement plus lente qu'un programme compilé.
- **Syntaxe lisible** proche de l'anglais, **polyvalence** : web, données, automatisation, tests, administration système.
- **Grande communauté**, **bibliothèques puissantes** (NumPy, Django, TensorFlow) et **multiplateforme**.

---

<!-- _class: lead -->

# 00.3 - Installation du poste de travail

## Python, Git, VS Code, Obsidian

---

## Installer Python

1. python.org, onglet **Downloads**, dernière version de **Python 3** (3.11 ou plus récent).
2. Dès le premier écran, cocher **« Add Python 3.x to PATH »**.
3. **Customize installation**, toutes les cases cochées, puis **Install for all users**.
4. À la fin, **Disable path length limit**.
5. Tapez `python` (ou `py`) dans une invite de commande, puis `exit()`.

![w:420 Ajouter Python au PATH](assets/installPath.png)

---

## Vérifier que l'interpréteur répond

```shell
python --version    # Windows
python3 --version   # macOS et Linux
```

![w:760 Invite de commandes Python](assets/invitePython.png)

---

## Installer et configurer VS Code

- Extension **Python** (publiée par `ms-python`), puis un fichier `.py` et `print('Coucou')`.
- Le triangle d'exécution, en haut à droite, lance le script : `Coucou` s'affiche dans le terminal intégré.

---

## Créer un projet et déboguer

Depuis la page d'accueil de VS Code, l'éditeur propose de créer le dossier, d'y installer un environnement virtuel et les outils de base.

![w:700 Page d'accueil de VS Code et création d'un environnement](assets/accueilVSC.png)

---

## Exécuter pas à pas avec le débogueur

- Un **point d'arrêt** dans la gouttière, à gauche du numéro de ligne.
- La flèche verte lance : la colonne de gauche affiche les valeurs des variables, ligne par ligne.

![w:820 Débogage dans VS Code avec un point d'arrêt](assets/debugVSC.png)

C'est l'outil le plus utile de votre apprentissage : au lieu de deviner ce que contient une variable, vous la regardez.

---

## Préparer son espace de notes : Obsidian

- Notes en Markdown, gratuite, qui **exécute** des blocs de code.
- Créer un **coffre**, désactiver le **Restricted mode**, installer **Execute Code** et **Editor Syntax Highlight**.
- Créer un dossier `Python` et y `git clone` le dépôt du cours : c'est là que vous reprenez votre travail d'une session à l'autre.

![w:760 Désactiver le mode restreint](assets/turnOffRestrictedMode.png)

---

<!-- _class: lead -->

# 01 - Les variables

## Stocker pour réutiliser

---

## Ce que fait une variable

```python
ma_variable = 4
print(ma_variable + 3) # 7
```

- Le nom `ma_variable` désigne la valeur `4`.
- Elle devient indispensable dès que la valeur arrive d'un calcul, d'un fichier ou du clavier.
- Cycle de vie : déclaration, affectation, lecture, suppression automatique (**ramasse-miettes**).

---

## Un type, dès la première variable

```python
nombre: int = 42
```

- Le type s'écrit après le nom, avant le `=`.
- Il ne change rien à l'exécution : Python reste dynamique.
- Il documente la variable, et l'éditeur s'en sert pour signaler une erreur.
- Les détails viendront plus loin, au chapitre des annotations.

---

## Des noms de variables valides

Le langage impose :

- pas de chiffre en tête, pas d'espace, que des caractères alphanumériques et `_` ;
- des mots **réservés** (`print`, `bool`, `break`).

```python
import keyword
print(keyword.kwlist)
```

Et l'usage impose le **snake_case** : `nombre_de_commandes`, pas `nombreDeCommandes`.

---
<!-- _class: exercise -->

## Les deux exercices du chapitre

- **1.** Noms invalides : supprimer les noms que Python refuse, parmi `break`, `_var`, `123var_`, `%coucou%`, `var_2`.
- **2.** Premières variables : poser `prenom`, `age`, `majeur` et `voie` (9.75), puis les afficher.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **1.** Trois noms tombent : `break` réservé, `123var_` en chiffre, `%coucou%` non alphanumérique
- **2.** `prenom: str = "Victor"`, `majeur: bool = True`, `voie: float = 9.75` : un point, pas une virgule

Le code complet de chaque correction est au chapitre 01 du support.

---

<!-- _class: lead -->

# 02 - Les chaînes de caractères

## Délimiter, multilignes, échapper

---

## Une chaîne, c'est une suite de caractères

```text
   "  P    y    t    h    o    n  "
      0    1    2    3    4    5
```

```python
mot = "Python"
print(mot[0], mot[-1])   # P n
```

- Chaque caractère a sa **place**, numérotée à partir de 0 : on y accède comme dans une liste.
- On la parcourt de la même façon : `for lettre in mot`.
- Cette idée d'un tableau de caractères indexé vient du **C** : en Python, une chaîne n'est pas un objet opaque, c'est une suite de caractères.


---

## Simple quote ou double quote

```python
simple_quote = 'En simple quote, on doit échapper l\'apostrophe'
double_quote = "En double quote, l'apostrophe est conservée tel quel"
print(simple_quote)
```

- Les deux écrivent la même chose.
- Les doubles quotes évitent d'échapper l'apostrophe : **c'est l'habitude à prendre**.
- En C, Java ou C#, la simple quote est réservée à un caractère isolé.

---

## Multilignes, caractères spéciaux, chaînes brutes

- **Triples quotes** `"""…"""` ou `'''…'''` : chaîne multilignes qui conserve la mise en forme.
- `\n`, `\t`, `\b` : le `\` **échappe** le caractère suivant.
- `r"…"` : chaîne **brute**, les anti-slashs restent littéraux — précieux pour les chemins Windows.
- Pour écrire un anti-slash dans une chaîne normale, on écrit `\\`.

---

<!-- _class: lead -->

# 03 - Les nombres

## `int` et `float`, deux types seulement

---

## Ce qu'il faut retenir des nombres

```python
nombre_entier_positif = 68_373_433 # population de la France au 1er janvier 2024 (INSEE)
print(nombre_entier_positif)
```

- **`int`** pour les entiers, **`float`** pour les décimaux.
- La taille d'un `int` dépend de la **mémoire disponible**, pas d'une limite 32 ou 64 bits.
- Un flottant s'écrit avec un **point** : `-23.0` est un `float`, `-23` est un `int`.
- Un `float` est une approximation binaire : on ne le compare pas à l'égalité stricte.
- Les underscores sont **ignorés** par l'interpréteur : un commentaire écrit dans le nombre.

---

<!-- _class: lead -->

# 04 - Les booléens

## Deux valeurs, et pas une de plus

---

## `bool` est une sous-classe de `int`

```python
true_or_false = issubclass(bool, int)

print(true_or_false)
```

```python
print(True + 3)
```

- `True` vaut `1`, `False` vaut `0` : **transtypage implicite**.
- En `bool()`, **tout entier non nul vaut `True`** : `2`, `3`, `-4`, et `0` vaut `False`.
- Vous compterez des valeurs vraies sans le savoir.

---

## La fonction `bool()` : une valeur est-elle « vraie » ?

- Une chaîne vide, une liste vide, un dictionnaire vide, `0` : **faux**.
- `[0]` est une liste **non vide**, donc **vraie** : le `0` qu'elle contient n'est pas jugé.
- Réflexe : avant une conversion, on teste ce qu'on a.

---

<!-- _class: lead -->

# 05 - Les affectations multiples et parallèles

## Une valeur, ou plusieurs, sur une seule ligne

---

## Les affectations multiples et parallèles

- **Affectation simple** : `a = 2`.
- **Multiple** : une seule valeur pour plusieurs noms.
- **Parallèle** : plusieurs valeurs, plusieurs noms, sur la même ligne — avec des entiers, un tuple, ou un dictionnaire.

```python
a = b = c = 0    # multiple : une valeur pour trois noms
x, y = 2, 3      # parallèle : deux valeurs, deux noms
x, y = y, x      # l'échange, sans variable temporaire
```

L'exemple **à ne pas copier** :

```python
infos, name, address = message.content.split(':')[0], message.content.split('[')[0], message.content.split(';')[4]
```

Une seule ligne, trois découpes différentes, trois variables : personne ne pourra la relire six mois plus tard.

---
<!-- _class: exercise -->

## Les deux exercices du chapitre

- **3.** Même valeur, puis messages : `a = b = c` à 0, `message1` et `message2` posés puis échangés en une ligne.
- **4.** Échange sans temporaire : `message1 = "Hello"` et `message2 = "World"` posés en une ligne, puis échangés.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **3.** `a = b = c = 0`, puis `message1, message2 = "Hello", "World"`
- **4.** `message1, message2 = message2, message1` : le côté droit se construit avant l'affectation

Le code complet de chaque correction est au chapitre 05 du support.

---

<!-- _class: lead -->

# 06 - Les constructeurs de types

## Un type est une classe

---

## Déclarer une variable, c'est instancier

```python
number = 12
number = int(12) # ceci est une instanciation explicite de la classe int
```

- Chaque **type** en Python est une **classe**.
- Les deux écritures sont **équivalentes** ; on garde la première, plus lisible.
- La seconde devient indispensable quand le type n'est pas devinable : une conversion.

---

## Converter d'un type à un autre

```python
int_to_str = str(5)   # nous donnera "5"
str_to_int = int("2") # nous donnera 2

print(int_to_str, type(int_to_str)) # 5 <class 'str'>
print(str_to_int, type(str_to_int)) # 2 <class 'int'>
```

- Les noms de types sont aussi des **fonctions de conversion** : `str()`, `int()`, `float()`, `bool()`.
- `type()` est votre instrument de contrôle permanent.

---

## Une conversion peut échouer

```python
error = int("Python") # lève une erreur
```

`ValueError: invalid literal for int() with base 10: 'Python'`

- Lisez le message **jusqu'au bout** : il dit quelle erreur, et sur quelle valeur.
- Une chaîne qui ne décrit pas un nombre ne devient pas un nombre.
- À garder en tête pour le chapitre 07 : tout ce que saisit un utilisateur arrive en chaîne.


<small>*La gestion des erreurs n'est pas un détail : c'est un sujet capital, et le cours orienté objet lui consacre un chapitre entier.*</small>

---

<!-- _class: synthese -->

<div class="synthese-label">SYNTHÈSE</div>

## Ce que vous savez des types

- Quatre types de base : `int`, `float`, `str`, `bool`, et leurs conversions.
- Le type se déduit de la valeur, et peut s'annoncer : `nombre: int = 42`.
- `True` vaut `1`, `False` vaut `0` : le booléen est un entier qui s'ignore.
- Nommer une variable, la lire, la réaffecter, et poser plusieurs valeurs d'un coup.

---
<!-- _class: exercise -->

## L'exercice du chapitre

- **5.** Types et conversions : compléter les trois `print()` vides, sur `boolean = True` et `nombre_entier = 12`.
- Clé : `issubclass(bool, int)`, puis `str(nombre_entier)` et `type(nombre_entier)`

Le code complet de la correction est au chapitre 06 du support.

---

<!-- _class: lead -->

# 07 - Intéragir avec l'utilisateur

## `input()`, et son piège

---

## La fonction `input()`

Poser une question, stocker la réponse dans une variable : la saisie arrive
toujours sous forme de chaîne de caractères.

```python
input(prompt='') -> str
```

- Ce que l'utilisateur tape n'est jamais un nombre : il faut le **convertir** explicitement.
- C'est le chapitre 06 qui fournit la clé : `int()`, `float()`.

---
<!-- _class: exercise -->

## Les deux exercices du chapitre

- **6.** Recueillir une fiche : trois `input()` pour le nom, le prénom et l'âge, puis tout afficher.
- **7.** Saisie calculée : demander un nombre entier, puis afficher ce nombre auquel on ajoute `3.14`.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **6.** `nom = input("Insérez votre nom : ")`, trois fois, et `age` reste une chaîne
- **7.** `print(int(nombre) + 3.14)`, le `int()` fait toute la différence

Le code complet de chaque correction est au chapitre 07 du support.

---

<!-- _class: lead -->

# 08 - Les méthodes de chaînes de caractères

## Votre premier contact avec les méthodes d'un objet

---

## Toutes les familles de méthodes de chaîne

| Famille | Méthodes |
|---|---|
| Casser / mettre en casse | `upper()`, `lower()`, `capitalize()`, `title()` |
| Remplacer | `replace()` |
| Nettoyer | `strip()`, `rstrip()`, `lstrip()` |
| Séparer / joindre | `split()`, `join()` |
| Contrôler | `islower()`, `isupper()`, `isdigit()`, `startswith()`, `endswith()` |
| Compter | `count()` |
| Chercher | `find()`, `rfind()`, `index()` |
| Se renseigner | `help()` |

Une méthode s'appelle **sur la chaîne** : `crier.lower()`.

---

## 1. La casse

```python
minuscule = "minuscule"
majuscule = minuscule.upper()

print(majuscule) # "MINUSCULE"

crier  = "PAS LA PEINE DE CRIER!"
parler = crier.lower()

print(parler) # "pas la peine de crier!"
```

La chaîne d'origine n'est pas modifiée : la méthode **renvoie une nouvelle chaîne**.

---

## 2. Remplacer et nettoyer

```python
bonjour = "Bonjour"

print(bonjour.replace("jour", "soir")) # "Bonsoir"
```

```python
plein_d_espaces     = " Coucou "
caracteres_speciaux = "\tj'adore faire des tabs\t"

print(plein_d_espaces.strip())     # "Coucou"
print(caracteres_speciaux.strip()) # "j'adore faire des tabs"
```

`rstrip()` et `lstrip()` ne travaillent que d'un côté.

---

## 3. Séparer et joindre

```python
string = "1, 2, 3, 4, 5"
liste  = string.split(", ")

print(liste) # ['1', '2', '3', '4', '5']
```

```python
liste = ['1', '2', '3', '4', 5]
join  = ", ".join(liste)

print(join) # "1, 2, 3, 4, 5"
```

`join()` n'accepte que des **listes de chaînes** : une liste d'entiers fait refuser la méthode.

---

## 4. Contrôler, compter, chercher

- Contrôler : `islower()`, `isupper()`, `isdigit()`, `startswith()`, `endswith()`.
- Compter : `count()` — respecte la casse, recherche littérale.
- Chercher : `find()` et `rfind()` renvoient l'**index**, ou `-1` ; `index()` **lève une erreur**.
- `isdigit()` est le contrôle réflexe avant une conversion — le chapitre 11 l'utilisera.

La règle du parcours : une méthode qui peut échouer a souvent une variante tolérante.

---

## 5. `help()` : ne pas retenir, savoir chercher

```python
help('str.join')
```

- Il existe énormément de méthodes, impossible de toutes les retenir.
- En cas de doute, `help()` plutôt qu'un moteur de recherche : plus rapide, source sûre.
- La liste complète des méthodes de chaîne est rappelée dans l'annexe du cours.

---
<!-- _class: exercise -->

## Les quatre exercices du chapitre

- **8.** Compter une lettre : combien de `e` dans `phrase`, puis afficher le total.
- **9.** Nettoyer une chaîne : rendre `phrase` exactement égale à `Python c'est trop cool`, en une seule ligne.
- **10.** Compter des phrases : combien de phrases dans `texte_super_interessant`, puis afficher le total.
- **11.** Chaîner les remplacements : faire passer `base` de `Au clair de la lune` à `Au clair du soleil`.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **8.** `phrase.count('e')`
- **9.** `phrase.replace("\t", " ").replace("\n", " ").replace("xx", "").strip().capitalize()`
- **10.** `texte_super_interessant.count('.')`
- **11.** `base.replace("lune", "soleil").replace("de", "du").replace(" la", "")`

Le code complet de chaque correction est au chapitre 08 du support.

---

<!-- _class: lead -->

# 09 - Les opérateurs mathématiques

## Sept opérateurs couvrent l'essentiel

---

## Les opérateurs de base

| Opérateur | Opération | Exemple |
| --- | --- | --- |
| `+` | addition | `15 + 23` |
| `-` | soustraction | `57 - 42` |
| `/` | division | `100 / 25` |
| `*` | multiplication | `6 * 9` |
| `%` | modulo (reste de la division) | `29 % 5` |
| `//` | division entière | `29 // 5` |
| `**` | puissance | `2 ** 10` |

`29 / 5`, `29 // 5` et `29 % 5` portent sur la même division et ne répondent pas à la même question.

---

## Toutes les familles d'opérateurs du chapitre

| Famille | Ce qu'elle regroupe |
|---|---|
| Arithmétiques | `+` `-` `/` `*` `%` `//` `**` |
| Avancées | les fonctions de la bibliothèque `math` |
| Assignation | `x += 1`, et ses consœurs composées |
| Comparaison | `==`, `!=`, `<`, `>`, `<=`, `>=` |
| Appartenance | `in` |

À noter : la notation `x++` n'existe pas en Python.

---
<!-- _class: exercise -->

## Les cinq exercices du chapitre

- **12.** Fonctions de `math` : la racine carrée de 81, 7.8 arrondi à l'entier inférieur, 7.2 à l'entier supérieur.
- **13.** Assignations composées : `a` 10 `+= 5`, `b` 20 `-= 7`, `c` 3 `*= 4`, `d` 50 `/= 2`, `e` 9 `%= 4`.
- **14.** Opérateurs de comparaison : `15` et `10`, `8` et `8`, `20` et `25`, `30` et `30`, `Bonjour` et `bonjour`.
- **15.** Opérateur d'appartenance : `'a'` dans `programmation`, `5` dans `[1, 2, 3, 4, 6]`, `'z'` absent d'`éducation`.
- **16.** Calculs de base : les sept opérateurs sur 15 et 23, 57 et 42, 6 et 9, 100 et 25, 29 et 5, puis `2 ** 10`.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **12.** `math.sqrt(81)`, `math.floor(7.8)`, `math.ceil(7.2)`
- **13.** `a += 5`, `b -= 7`, `c *= 4`, `d /= 2`, `e %= 4`
- **14.** `15 > 10`, `8 <= 8`, `20 == 25`, `30 != 30`, puis `"Bonjour" is "bonjour"`
- **15.** `'a' in "programmation"`, et `'z' not in "éducation"` pour une absence
- **16.** `29 % 5` pour le reste, `29 // 5` pour la division entière, `2 ** 10` pour la puissance

Le code complet de chaque correction est au chapitre 09 du support.

---

<!-- _class: lead -->

# 10 - Formatter les chaînes de caractères

## Les quatre façons d'injecter une valeur

---

## Toutes les façons de formater

| Écriture | Ce qu'elle est |
|---|---|
| f-string `f"…{x}…"` | la méthode à privilégier, depuis Python 3.7 |
| `"…{}…".format(a, b)` | réutilisable, paramètres nommés possibles |
| Options de formatage | `{x:05}`, dates, alignements, arrondis |
| `%` | la vieille concaténation, vous la croiserez |
| `+` | la concaténation naïve, à limiter |

---

## I. Les f-strings

```python
x = 2
y = 3

# va nous donner le résultat "L'addition de 2 et 3 est égale à 5"
print(f"L'addition de {x} et {y} est égale à {x + y}")

x = [1, 2, 3]

# va nous donner le résultat "la string de la liste [1, 2, 3]"
print(f"la string de la liste {x}")
```

Entre accolades, on peut mettre une **expression**, pas seulement un nom.

---

## II, III, IV et V : les autres écritures

- **`format()`** : une chaîne modèle réutilisable, avec des paramètres nommés.
- **Les options de formatage** : largeurs, zéros de remplissage, codes de date.
- **`%`** et **`+`** : à reconnaître, pas à adopter.

```python
x, y = 2, 3

# des + partout : convertir chaque nombre, surveiller chaque espace
print("L'addition de " + str(x) + " et " + str(y) + " est égale à " + str(x + y))

# format() : le gabarit reste lisible
modele = "L'addition de {} et {} est égale à {}"
print(modele.format(x, y, x + y))
```

![Codes de formatage d'un objet date w:240](assets/formatage_date.png)

- Python 3.14 ajoute les **template strings** (`t"..."`), hors programme : trop récentes pour être partout installées.

---
<!-- _class: exercise -->

## L'exercice du chapitre

- **17.** Bulletin de naissance : `prenom`, `age` et `date_naissance` formatés en `Bobby`, `0030 ans`, `May 26 1992`.
- Clé : `{prenom.capitalize()}`, `{age:04d}` et `{date_naissance:%b %d %Y}` dans une seule f-string.

Le code complet de la correction est au chapitre 10 du support.

---

<!-- _class: lead -->

# 11 - Les structures conditionnelles

## Un pilier de la programmation

---

## Toutes les formes de conditions du chapitre

| Forme | À quoi elle sert |
|---|---|
| `if` | une branche, testée |
| `if… else` | une seule branche exécutée, quoiqu'il arrive |
| `if… elif… else` | plusieurs branches mutuellement exclusives |
| l'indentation | ce qui rattache un bloc à sa condition |
| l'opérateur ternaire | une valeur choisie sur une ligne |
| les opérateurs logiques | `and`, `or`, `not` |
| `match case` | valeurs déterminées, motifs, conditions gardes |

---

## Une condition, c'est un arbre

```text
        age >= 18 ?
        ├── vrai ──► « majeur »
        └── faux ──► « mineur »
```

```text
        note >= 10 ?
        ├── vrai ──► « admis »
        └── faux ──► note >= 8 ?
                     ├── vrai ──► « rattrapage »
                     └── faux ──► « refusé »
```

- Une question posée une fois, **deux** branches, une seule exécutée.
- Une branche peut poser sa propre question : c'est `elif` dans le code. L'arbre grandit par le bas.

---

## Écrire une branche

```python
condition = ((2 + 2) == 4)
if condition: # condition jugée vraie
    print("2 + 2 est bien égal à 4.") # code de la branche exécuté
```

```python
age = 17
if age >= 18:       # sera évaluée comme False
    print("majeur")
else:
    print("mineur") # le code sera exécuté sans même évaluer la condition
```

Le deux-points final n'est pas décoratif.

## `elif`, ou des `if` à la suite ?

```python
note = 8

# elif : on s'arrête au premier vrai
if note >= 10:
    print("admis")
elif note >= 8:
    print("rattrapage")   # seule cette ligne sort
```

```python
# des if indépendants : chacun pose sa question
if note >= 8:
    print("rattrapage")
if note < 10:
    print("pas admis")    # les deux sortent
```

- `elif` n'évalue la suite que si tout ce qui précède est faux.
- Deux `if` séparés n'ont aucun lien entre eux : les deux peuvent s'exécuter.

---

## Le `match case`

```python
mot = "toto"

match mot:
    case "titi":
        print("titi")
    case "tata":
        print("tata")
    case "toto":
        print("toto")
```

Depuis Python 3.10. Au-delà de l'égalité de valeur : l'**égalité de motif** et les **conditions gardes**.

---
<!-- _class: exercise -->

## Les trois exercices du chapitre

- **18.** Le OU exclusif : sur un mot saisi, `Boop` si une seule des lettres `a` ou `e`, `Beep` si les deux.
- **19.** Couleurs en `match case` (facultatif) : les sept tuples de `colors` en `RGB`, `RGBA`, noir ou blanc.
- **20.** Pair, impair, ou n'importe quoi : un nombre saisi, pair ou impair, et le refus si ce n'est pas un nombre.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **18.** `("a" in mot) ^ ("e" in mot)` donne `Boop`, le `and` des deux donne `Beep`
- **19.** La longueur du motif trie : `[r, g, b]` ou `[r, g, b, a]`, les gardes `if` avant le cas général
- **20.** `if not nombre.isdigit():` d'abord, puis `int(nombre) % 2 == 0`

Le code complet de chaque correction est au chapitre 11 du support.

---

<!-- _class: lead -->

# 12 - Les modules standards de Python

## Ce qui est déjà là quand Python s'installe

---

## Les modules du chapitre, et ce qu'ils font

| Module | Ce qu'il apporte |
|---|---|
| `random` | des données aléatoires : `randint()`, `uniform()`, `randrange()` |
| `os` | parler au système d'exploitation |
| `pathlib` | manipuler des chemins de fichiers |
| `datetime` | dates et heures |
| `math` | les fonctions mathématiques avancées |

Et la fonction `dir()` pour lister ce qu'un module contient.

---

## Le module `random`, et deux façons d'importer

```python
import random as rd

print(rd.randint(1, 5))         # génère un entier aléatoire entre 1 et 5 inclus
print(rd.uniform(0, 1))         # génère un float aléatoire entre 0 et 1 inclus
print(rd.randrange(0, 101, 10)) # génère un entier aléatoire entre 0 et 101 exclus avec un pas de 10
```

```python
from random import randint

print(randint(0, 5))
```

`from … import …` est **déconseillé** : on écrase la fonction importée, et l'implicite nuit à la lisibilité.

---
<!-- _class: exercise -->

## Les trois exercices du chapitre

- **21.** Un âge avec `datetime` : à partir de `"1998-04-23"`, l'âge en années.
- **22.** Trieur de fichiers (facultatif) : extraire `sources.zip`, ranger chaque fichier par extension.
- **23.** Cinq nombres dans un fichier : cinq entiers tirés au hasard, écrits puis relus dans un `.txt`.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **21.** `(datetime.datetime.now() - datetime.datetime.fromisoformat(date_naissance)).days // 365`
- **22.** `match file.suffix:` avec l'alternative `|` par famille, et `case _:` pour `Divers`
- **23.** `path.write_text(...)`, `path.read_text()` puis `path.unlink()`, sur `Path.home() / "Documents"`

Le code complet de chaque correction est au chapitre 12 du support.

---

<!-- _class: lead -->

# 13 - Les objets muables et immuables

## La distinction qui explique la moitié de vos bugs

---

## Muable ou immuable : ce que ça change

- **Muables**, modifiés en mémoire : listes, dictionnaires, sets.
- **Immuables**, les méthodes retournent une **copie** : chaîne de caractères, nombres, tuples.

```python
string_immuable = "coucou ca va ?"
string_immuable.upper()
print(string_immuable)  # inchangée : la méthode a rendu une copie

liste_muable = [1, 4, 3, 2]
liste_muable.sort()
print(liste_muable)     # [1, 2, 3, 4] : triée en mémoire

nombre = 10
nombre + 1
print(nombre)           # 10 : rien n'a été stocké
```

- Le réflexe pour chaque méthode : **modifie-t-elle sur place, ou retourne-t-elle un nouvel objet ?**

---

<!-- _class: exercise -->

## Question de clôture

Un collègue écrit `notes.sort()` puis `print(sorted(notes))` et s'étonne du résultat affiché. Que lui répondez-vous ?

- A. Que `sorted()` trie la liste à l'envers
- B. Que les deux trient, mais que `sort()` retourne une nouvelle liste sans toucher à l'ancienne
- C. Que la liste avait déjà été triée sur place par `sort()` : `sorted()` ne peut que la retrouver triée
- D. Que `sort()` ne fonctionne que sur des chaînes de caractères

---

<!-- _class: lead -->

# 14 - Les listes

## La collection que vous utiliserez tous les jours

---

## Toutes les méthodes du chapitre, en un coup d'œil

| Ce qu'on veut faire | Méthode |
|---|---|
| Ajouter un élément à la fin | `append()` |
| Ajouter plusieurs éléments | `extend()` |
| Insérer à une position | `insert()` |
| Retirer par valeur | `remove()` |
| Retirer par index (et récupérer) | `pop()` |
| Connaître la longueur | `len()` |
| Chercher une valeur | `index()`, `count()` |
| Trier sur place | `sort()` — et `sorted()` pour une copie |
| Filtrer | `filter()` |
| Passer de la chaîne à la liste | `split()` / `join()` |
| Produire une suite de nombres | `range()` |
| Découper | les **slices** `[début:fin:pas]` |

---

## Ajouter ou retirer

```python
ma_liste: list[int] = [1, 2, 3]   # list[type des éléments]

ma_liste.append(4)
print(ma_liste) #  [1, 2, 3, 4]

ma_liste.extend([5, 6, 7])
print(ma_liste) #  [1, 2, 3, 4, 5, 6, 7]
```

`insert(0, "début")` place ailleurs, `remove(3)` retire la **première** occurrence trouvée, `pop()` travaille par **index** et **retourne** l'élément retiré.

---

## Récupérer un élément

```python
ma_liste = [1, 2, 3, 4, 5, [10, 11]]

print(ma_liste[3])     # 4
print(ma_liste[5][1])  # 11
print(ma_liste[-1])    # Retourne le dernier élément de la liste
print(ma_liste[-2])    # Retourne l'avant-dernier élément de la liste
```

L'indice du premier élément est toujours `0`. On enchaîne les crochets autant de niveaux que nécessaire.

---

## Les slices

```python
ma_liste = [1, 2, 3, 4, 5, 6]
print(ma_liste[3:5])   # [4, 5] - exclusion de l'index 5
print(ma_liste[:2])    # [1, 2] - depuis le début jusqu'à l'index 2 exclu
print(ma_liste[2:-1])  # [3, 4, 5] - depuis l'index 2 jusqu'au dernier élément exclu (-1 représente le dernier élément)
```

**Début inclus, fin exclue** — la convention de Python partout où l'on découpe.

---

## Le troisième index : le pas

```python
ma_liste = [1, 2, 3, 4, 5, 6]

print(ma_liste[::2])   # [1, 3, 5] - entièreté de la liste avec un pas de 2 (1 chiffre sur 2)
print(ma_liste[2:5:2]) # [3, 5] depuis l'index 2 jusqu'à l'index 5 avec un pas de 2
print(ma_liste[::-1])  # [6, 5, 4, 3, 2, 1] - entièreté de la liste en sens inverse
```

`[::-1]` retourne une liste en trois caractères, sans tri et sans copie manuelle.

---

## Trier et filtrer

```python
liste_int = [23, 1, 2, 75, 54, 2, 42]
liste_int.sort()

print(liste_int) # [1, 2, 2, 23, 42, 54, 75]
```

```python
ma_liste = [1, 2, 33, 477, 5, 61, 73, 8]

filtre = filter(lambda x: x > 100, ma_liste)  # lambda : une fonction sans nom
print(list(filtre))                           # [477]

def superieur_a_100(x):
    return x > 100

filtre = filter(superieur_a_100, ma_liste)    # la même chose, avec un nom
print(list(filtre))                           # [477]
```

- `lambda x: x > 100` est une **fonction anonyme** : pas de nom, pas de `return`, une seule expression.
- Dès qu'elle sert deux fois, ou qu'elle dépasse une ligne, donnez-lui un nom : `filter()` accepte n'importe quelle fonction.
- `sort()` ne retourne **rien** : écrire `ma_liste = ma_liste.sort()` détruit la liste.

---

## Les ranges

```python
range_pas_1 = range(1, 10)
print(list(range_pas_1)) # [1, 2, 3, 4, 5, 6, 7, 8, 9]

range_pas_2 = range(1, 10, 2)
print(list(range_pas_2)) # [1, 3, 5, 7, 9]
```

Même convention que les slices : la borne de fin est exclue. Sans `list()`, on affiche l'objet `range`, pas les nombres.

---
<!-- _class: exercise -->

## Les trois exercices du chapitre

- **24.** Plonger dans une liste : afficher `5` depuis `[1, 2, [3, 4, [5, 6, 7]]]`, puis `[3, 4]` par une slice.
- **25.** Un texte, des phrases : découper `texte` en phrases, inverser l'ordre par slice, joindre avec un antislash.
- **26.** Insérer et filtrer : sur `li`, ajouter `2` en fin, `31` en tête, `100` au milieu, puis filtrer à `<= 30`.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **24.** `liste[2][2][0]` pour descendre d'un niveau par crochet, puis `liste[2][:2]` pour la slice
- **25.** `texte.split('. ')`, puis `phrases[::-1]` et `"\\".join(...)` pour recoller les morceaux
- **26.** `append(2)`, `insert(0, 31)`, `insert(len(li) // 2, 100)`, puis `filter(lambda x: x <= 30, li)`

Le code complet de chaque correction est au chapitre 14 du support.

---

<!-- _class: lead -->

# 15 - Les boucles

## Répéter sans se répéter dans le code

---

## Toutes les formes de boucles du chapitre

| Forme | Quand l'utiliser |
|---|---|
| `for` | parcourir une collection |
| `enumerate()` | parcourir en gardant les index |
| `for… else` | savoir si on est allé au bout |
| `while` | attendre qu'une condition soit remplie |
| `continue` | abandonner le tour en cours |
| `break` | quitter la boucle entière |
| compréhensions de listes | produire une nouvelle liste en une ligne |

---

## La boucle `for`

```python
ma_liste = [1, 2, 3, 4]
for nb in ma_liste:
    print(nb + 2) # Nous printons chaque chiffre dans ma_liste en ajoutant 2

ma_string = "python"
for char in ma_string:
    print(f"la lettre {char} !")

for x in range(5):
    print(x)
```

Même forme partout : `for <élément> in <collection>:`. **Aucun compteur à écrire.**

---

## Retrouver les index avec `enumerate()`

```python
ma_liste = ['a', 'b', 'c', 'd', 'e']
for index, char in enumerate(ma_liste):
    print(f"la lettre {char} est à l'index {index}.")
```

Deux variables après le `for`, parce que `enumerate()` fournit un couple `(index, valeur)` à chaque tour.

---

## La boucle `for… else`

```python
ma_liste = [False, False, False, False, False]

for booleen in ma_liste:
    if booleen is True:
        print("élément vrai trouvé!")
        break
else:
    print("Tous les éléments de la liste sont faux 🥲")
```

Le `else` répond à « **suis-je allé au bout ?** », pas à « le test a-t-il échoué ? ».

---

## La boucle `while`

```python
total = 20
x = 0

while x < total:
    print(x)
    x += 1 # on n'oublie pas d'incrémenter x à chaque itération
```

- Sans incrément, **boucle infinie**.
- Des éléments à parcourir → `for`. Une condition à attendre → `while`.
- Un compteur écrit à la main dans un `while` est souvent un `for` qui demande à sortir.

---

## `continue` et `break`

```python
ma_liste = ["COUCOU", "PYTHON", "lowercase"]

# Chaque fois qu'on croise une string en uppercase on passe à l'itération suivante sans exécuter le reste du code
for string in ma_liste:
    if string.isupper():
        continue
    print(string) # nous ne printons que "lowercase"
```

`continue` saute le **tour**, `break` quitte la **boucle**.

---

## Les compréhensions de listes

```python
ma_liste = [1, 2, 3, 4, 5]
liste_paire = []

for x in ma_liste:
    if x % 2 == 0: # modulo, permet de calculer le reste de la division euclidienne entre x et 2
        liste_paire.append(x*2)

print(liste_paire) # [4, 8]
```

```python
ma_liste = [1, 2, 3, 4, 5]

# structure : [<ACTION TRUE> for <ELEMENT> in <LISTE> if <CONDITION>]
liste_paire = [x*2 for x in ma_liste if x % 2 == 0]

print(liste_paire) # [4, 8]
```

Compact ne rime pas avec qualité.

---
<!-- _class: exercise -->

## Les huit exercices du chapitre

- **27.** La somme, sans `sum()` : additionner `liste_somme` avec une boucle.
- **28.** Le factoriel de 10 : une boucle et un `range`, résultat 3 628 800.
- **29.** Oui, ou non : redemander `Taper oui, ou non.` tant que la réponse n'est pas `non`, et signaler une saisie invalide.
- **30.** Index et valeurs : afficher `L'élément à l'index 0 est a` pour chaque élément de la liste.
- **31.** Compréhension avec `else` : multiple de 5 multiplié par 2, sinon division entière par 3, en une seule compréhension.
- **32.** Aplatir et trier (facultatif) : aplatir `[1, 3, 7, [4, 6, [5, 2]]]` par boucles imbriquées, puis trier à l'envers.
- **33.** L'intrus : trouver `"intrus"` dans la liste, l'annoncer et quitter la boucle.
- **34.** Tous les palindromes : afficher une seule fois `True` si toutes les chaînes en sont, `False` sinon.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **27.** `total = 0`, puis `for nombre in liste_somme: total += nombre`
- **28.** `resultat = 1`, puis `for i in range(1, 11): resultat *= i`
- **29.** `while saisie != "non":`, avec un `if saisie not in ("oui", "non")` qui affiche l'erreur
- **30.** `for index, valeur in enumerate(ma_liste): print(f"L'élément à l'index {index} est {valeur}")`
- **31.** `[n * 2 if n % 5 == 0 else n // 3 for n in liste_de_base]`
- **32.** Deux boucles imbriquées, `append()` puis `extend()`, et `flat.sort(reverse=True)`
- **33.** `for nom in liste:` puis `if nom == "intrus":` afficher et `break`
- **34.** Comparer chaque mot à `mot[::-1]`, et sortir dès qu'un seul échoue

Le code complet de chaque correction est au chapitre 15 du support.

---

<!-- _class: lead -->

# 16 - Les dictionnaires

## L'association clé - valeur

---

## Tout ce qu'on fait d'un dictionnaire

| Ce qu'on veut faire | Comment |
|---|---|
| Créer | `{ "clé": valeur }` — ordonné et muable, clés uniques |
| Lire | `dict[clé]` — erreur si la clé manque |
| Lire prudemment | `dict.get(clé, message)` |
| Modifier | `dict[clé] = valeur` |
| Ajouter | `dict["nouvelle"] = valeur` (créée à la volée) |
| Supprimer | `del dict[clé]`, après contrôle `in` |
| Boucler sur les clés | `for cle in dict` ou `dict.keys()` |
| Boucler sur les valeurs | `dict.values()` |
| Boucler sur les deux | `dict.items()` |
| Trier | `sorted(dict.items(), key=lambda x: x[1])` |

---

## Créer et lire

```python
mon_dict: dict[str, str] = {      # dict[type des clés, type des valeurs]
    "nom"   : "Bouchard",
    "prenom": "Gérard"
}
```

```python
print(mon_dict["admin"])                # True
print(mon_dict["enfants"][0]["prenom"]) # Timothée
```

Syntaxe proche du JSON quand les clés sont des chaînes : très adapté au web.

---

## Lire sans planter : `get()`

```python
mon_dict = {
    0: "titi",
    1: "tata",
    2: "toto"
}

print(mon_dict.get(2, "La clé demandée n'existe pas !")) 
print(mon_dict.get(3, "La clé demandée n'existe pas !"))
```

`get()` permet de boucler sur une liste de dictionnaires aux données incomplètes sans risquer de planter la boucle.

---

## Modifier, ajouter, supprimer

```python
mon_dict["a"] = False        # modifier une valeur existante
mon_dict["prod"] = [7, 8, 9] # ajouter une clé à la volée
```

```python
if 2 in mon_dict: # contrôler la présence de la clé pour éviter de soulever une erreur 
    del mon_dict[2]
```

On ne peut **pas** se servir de `get()` pour modifier ou ajouter une clé.

---

## Boucler sur un dictionnaire

```python
for cle in mon_dict: # boucle sur les clés
    print(cle) # affiche la clé
    print(mon_dict[cle]) # affiche le contenu de la clé
```

```python
for key, value in mon_dict.items(): # Séparation de la clé et la valeur en 2 variables
    print(f"la clé {key} a pour valeur {value}")
```

`for` seul boucle sur les **clés** ; `items()` fournit des tuples `(clé, valeur)`.

---

## Trier un dictionnaire

```python
mon_dict = {
    "stat_1": 23423,
    "stat_2": 432,
    "stat_3": 7823,
    "stat_4": 212310,
    "stat_5": 70,
    "stat_6": 6439267
}

# Tri par défaut par ordre croissant
# x[1]: on trie par les valeurs car dans la liste de tuples obtenue avec dict.items(), les valeur sont à l'indice 1 de chaque tuple
sorted_dict = sorted(mon_dict.items(), key=lambda x: x[1])
print(dict(sorted_dict))
```

---
<!-- _class: exercise -->

## Les quatre exercices du chapitre

- **35.** Ajouter un utilisateur : dans "Mon super site", un nom, un prénom, une naissance, des abonnés, puis `pprint`.
- **36.** Supprimer une abonnée : retirer Patricia Kaas des utilisateurs et afficher le dictionnaire avec `pprint`.
- **37.** Moyenne d'âge : calculer la moyenne des âges en années depuis `date_naissance`, autour de `32.5`.
- **38.** Somme des abonnés : additionner `nombre_abonnes` de chaque utilisateur de chaque site, résultat `16583728`.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **35.** `mes_sites[0]["utilisateurs"].append({...})`, puis `pprint(mes_sites)`
- **36.** `del mes_sites[0]["utilisateurs"][1]`, puis `pprint(mes_sites)`
- **37.** `datetime.fromisoformat(...)` puis `(now - naissance).days // 365.25`, et `total / compteur` pour la moyenne
- **38.** Deux boucles : `mes_sites.values()` puis `site["utilisateurs"]`, et `total += utilisateur["nombre_abonnes"]`

Le code complet de chaque correction est au chapitre 16 du support.

---

<!-- _class: lead -->

# 17 - Les tuples

## Des collections ordonnées, mais immuables

*Facultatif : peut être sauté sans casser la suite.*

---

## Définir un tuple

```python
# Les tuples s'initialisent comme des listes mais en utilisant les parenthèses (optionnelles mais fortement conseillées pour la lisibilité)
mon_tuple: tuple[int, int, int] = (1, 2, 3)   # tuple[type, type, type]
mon_tuple_mix = ("coucou", True, 45, [1, 2, 3])
```

- Comme une liste : types différents, collections imbriquées, **ordonné** — `mon_tuple[0]` vaut `1`, `mon_tuple[-1]` vaut `3`.
- Ce qui change est ce que vous avez le droit de faire **après** : ni ajout, ni retrait, ni remplacement — `mon_tuple_mix[1] = 200` lève une `TypeError`.

---

## Convertir, et le piège de l'immuabilité

```python
mon_tuple = (1, 2, 3)

print(list(mon_tuple))  # [1, 2, 3]
print(tuple([1, 2, 3])) # (1, 2, 3)
```

```python
mon_tuple_mix[3][0] = 42 # Pour rappel une liste est un objet muable
print(mon_tuple_mix)     # ('coucou', True, 45, [42, 2, 3])
```

Le tuple garantit ses **références**, pas le contenu des objets muables qu'il héberge. Aller-retour en liste, modifier, reconvertir : c'est l'exercice 39.

---
<!-- _class: exercise -->

## Les trois exercices du chapitre

- **39.** Créer, convertir, reconvertir : `(10, 20, 30, 40)` en liste, le premier élément à 15, puis un nouveau tuple.
- **40.** Modifier sans modifier : sur `("bonjour", 100, [1, 2, 3])`, le 1 de la liste à 10, puis tenter `[1] = 200`.
- **41.** Tuple ou liste (facultatif) : `tuple(range(1, 1001))`, puis comparer les temps de création avec `time`.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **39.** `ma_liste = list(mon_tuple)`, puis `ma_liste[0] = 15` et `nouveau_tuple = tuple(ma_liste)`
- **40.** `mon_tuple_mix[2][0] = 10` passe, `mon_tuple_mix[1] = 200` lève une `TypeError`
- **41.** `time.time()` avant et après chaque création, puis `fin - debut` : une mesure pour la liste, une pour le tuple

Le code complet de chaque correction est au chapitre 17 du support.

---

<!-- _class: lead -->

# 18 - Les sets

## Des ensembles de valeurs uniques

*Facultatif : peut être sauté sans casser la suite.*

---

## Deux propriétés, et les opérations entre ensembles

- Définition : `{1, 2, "coucou", "pomme"}` ; `set()` pour un set **vide**.
- On le type `set[str]` : `tags: set[str] = {"a", "b"}`.
- **Valeurs identiques interdites** — et pas d'index.
- Un set ne peut contenir que des éléments **hachables** : pas de liste à l'intérieur.

| Opération | Code |
|---|---|
| Intersection | `set_a & set_b` |
| Union | `set_a \| set_b` |
| Différence | `set_a - set_b` |

---

<!-- _class: synthese -->

<div class="synthese-label">SYNTHÈSE</div>

## Ce que vous savez des collections

- Quatre conteneurs : liste, tuple, dictionnaire, set, chacun avec son usage.
- La liste se modifie en place, le tuple non : le muable et l'immuable en pratique.
- Parcourir, filtrer, trier, et choisir la structure qui raccourcit le code.

---
<!-- _class: exercise -->

## L'exercice du chapitre

- **42.** Union, éléments communs, distincts : sur `set_1` et `set_2`, trois opérations de set, une par question.
- Clé : `set_1.union(set_2)`, puis `set_1.intersection(set_2)`, puis `set_1.symmetric_difference(set_2)`

Le code complet de la correction est au chapitre 18 du support.

---

<!-- _class: lead -->

# 19 - Les fonctions

## Le mot le plus courant en programmation

---

## Tout ce que couvre le chapitre

| Notion | Ce qu'elle apporte |
|---|---|
| Définir et appeler | `def`, une fonction = une abstraction |
| `return` | retourner une valeur et **sortir** |
| Valeur de retour | toujours quelque chose, même `None` |
| Paramètres | obligatoires, par défaut, nommés |
| Hiérarchie du code | définir avant d'appeler |
| Fonctions `lambda` | une fonction anonyme en une expression |
| Passage par référence | un objet muable modifié ailleurs |
| Récursivité | une fonction qui s'appelle elle-même |
| `*args` / `**kwargs` | le chapitre suivant |

---

## Le mot clé `return`

```python
def increment(x: int) -> int:
    x += 1
    return x
    print("Je ne serai jamais éxécuté :(")

print(increment(2))
```

`-> int` annonce ce que la fonction rend. C'est une annotation, pas une contrainte.

Une fonction retourne **toujours** quelque chose : sans `return`, elle retourne `None` — la valeur du rien en Python.

---

## Les paramètres d'une fonction

- **Obligatoires** : `def increment(x)`.
- **Par défaut** : la valeur manque, elle est prévue.
- **Nommés** : on appelle la fonction en nommant chaque paramètre, dans n'importe quel ordre.

Tous obligatoires, tous par défaut, ou un mélange des deux : trois formes, à choisir pour la lisibilité.

---

## `lambda`, référence et récursivité

```python
(lambda x, y: x + y)(2, 4)
```

- Une fonction **sans nom**, écrite en une expression — le `filter()` du chapitre 14 en exigeait une.
- Un objet **muable** passé à une fonction peut être modifié à l'intérieur : le changement se voit dehors.
- Une fonction **récursive** s'appelle elle-même : prévoir un cas d'arrêt, sinon Python s'arrête lui-même.
- Réflexe : si une fonction modifie son argument, on l'écrit — dans son nom ou dans sa documentation.

---
<!-- _class: exercise -->

## Les quatre exercices du chapitre

- **43.** Une fonction qui ne retourne rien : `extendator()` étend `liste_depart = [1, 2, 3]` de `[4, 5, 6]`.
- **44.** Composer deux fonctions : `add(a, b)` et `carre(x)`, puis la somme des carrés de 2 et de 3.
- **45.** Le labyrinthe (facultatif) : une fonction récursive de `maze[0][0]` au 9, 0 pour un mur, 1 pour un chemin.
- **46.** Une fonction racine carrée : `square_root(nombre)` retourne la racine carrée du nombre, avec le module `math`.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **43.** `liste_depart.extend([4, 5, 6])` dans la fonction, sans `return` : la liste globale est modifiée par référence
- **44.** `print(add(carre(2), carre(3)))` : les deux fonctions se composent dans l'appel
- **45.** `m[y][x] = -1` sur chaque case visitée, avant les quatre appels récursifs bornés par `len()`
- **46.** `return math.sqrt(number)` : la fonction retourne la valeur, elle ne l'imprime pas

Le code complet de chaque correction est au chapitre 19 du support.

---

<!-- _class: lead -->

# 20 - Les arguments flexibles

## `*args` et `**kwargs`

*Facultatif : peut être sauté sans casser la suite.*

---

## Les trois formes du chapitre

| Forme | Ce que ça reçoit | Et ça arrive en |
|---|---|---|
| `*args` | un nombre variable d'arguments **positionnels** | tuple |
| `**kwargs` | un nombre variable d'arguments **par mot-clé** | dictionnaire |
| `arg1, *args, **kwargs` | les deux à la fois, plus un argument obligatoire | dans cet ordre |

---

## `*args` : arguments positionnels

```python
def ma_fonction(*args):
    for argument in args:
        print(argument)

ma_fonction(1, 2, 3, 4, 5)
```

La fonction reçoit un nombre arbitraire d'arguments, rassemblés dans un **tuple**.

---

## `**kwargs` : arguments par mot-clé

```python
def ma_fonction(**kwargs):
    for cle, valeur in kwargs.items():
        print(f"{cle}: {valeur}")

ma_fonction(nom="Alice", age=30, ville="Paris")
```

Ici les arguments arrivent sous forme de **dictionnaire**.

---

## La combinaison, et à quoi ça sert

```python
def ma_fonction(arg1, *args, **kwargs):
    print(f"arg1: {arg1}")
    for argument in args:
        print(argument)
    for cle, valeur in kwargs.items():
        print(f"{cle}: {valeur}")

ma_fonction("Premier", 2, 3, nom="Alice", age=30, ville="Paris")
```

Usages courants : des **wrappers**, des fonctions de **log**, des fonctions **utilitaires** ouvertes.

---
<!-- _class: exercise -->

## Les trois exercices du chapitre

- **47.** `**kwargs` : `infos_personnelles` affiche les paires, `multiplication_kwargs(a=2, b="toto", c=4)` rend 8.
- **48.** Tout combiner : `affiche_details("Principal", 1, 2, 3, nom="Alice", age=30)`.
- **49.** Somme et affichage : `addition(1, 2, 3)` rend 6, `liste_arguments("a", "b", "c")` affiche un par un.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **47.** `for cle, valeur in kwargs.items():` et `isinstance(valeur, (int, float))`, qui écarte `"toto"`
- **48.** `def affiche_details(arg1, *args, **kwargs):`, un `print` par famille d'arguments
- **49.** `def addition(*args): return sum(args)`, et `for arg in args: print(arg)` pour l'affichage

Le code complet de chaque correction est au chapitre 20 du support.

---

<!-- _class: lead -->

# 21 - Les annotations de type

## Du typage statique facultatif

---

## Une annotation, et rien ne change à l'exécution

```python
# On précise ici qu'on attend deux integers, et que la fonction retourne un integer
def add(a: int, b: int) -> int:
    return a + b

x: int = 4
y: int = 8
z: str = "coucou"

print(add(x, y))
print(add(x, z)) # soulèvera une erreur explicite
```

L'annotation est lue par les outils et les IDE : détection d'erreurs, auto-complétion, documentation.

---

## Les nouveautés de la 3.10

```python
# Synthaxe avant 3.10
from typing import Union
ma_liste: list[Union[int, str]] = [2, "coucou", 1, 76, "test"]

# 3.10: choisir plusieurs types possibles avec l'opérateur | (pipe)
ma_liste: list[int | str] = [2, "coucou", 1, 76, "test"]

# Aliasing de type
Nombre = int | float 

def addition(a: Nombre, b: Nombre) -> Nombre: 
    return a + b
```

---

## Les annotations usuelles, toutes listées

|   | Type                       |   | Type                              |
|---|----------------------------|---|-----------------------------------|
| A | Entiers `int`              | F | Tuples                            |
| B | Flottants `float`          | G | Dictionnaires                     |
| C | Chaînes `str`              | H | Paramètres et retours de fonctions |
| D | Booléens `bool`            | I | Paramètres optionnels             |
| E | Listes                     | J | Objets personnalisés              |

Un exemple par famille dans le chapitre — les annotations se lisent au-dessus du code qu'elles décrivent.

---

<!-- _class: synthese -->

<div class="synthese-label">SYNTHÈSE</div>

## Ce que vous savez de la logique

- **Décider** : `if`, `elif`, `else`, `match case`, et les opérateurs `and`, `or`, `not`.
- **Répéter** : `for`, `while`, les compréhensions, `break` et `continue`.
- **Découper** : des fonctions avec paramètres, valeurs par défaut, `*args`, `**kwargs`.
- **Annoncer** : les annotations disent ce qu'une fonction attend et ce qu'elle rend.

---

<!-- _class: lead -->

# 22 - Les différentes documentations

## Un langage lisible ne veut pas dire un langage compris

---

## Les niveaux de documentation du chapitre

| Niveau | Ce que c'est |
|---|---|
| Les commentaires | une ligne, ou un bloc, pour l'ici et maintenant |
| La docstring de fonction | ce que fait la fonction, ses paramètres, son retour |
| La docstring de classe | la responsabilité de la classe, ses attributs |
| Documenter une variable | nommer, annoter, commenter ce qui reste |
| Les annotations de type | une documentation que les outils lisent |
| La structure de documentation de fichier | le cadre, en tête de fichier |

---

## La docstring d'une fonction

```python
def aire(longueur: float, largeur: float) -> float:
    """
    Calcule et retourne l'aire d'un rectangle.

    Args:
        longueur (float): La longueur du rectangle.
        largeur (float): La largeur du rectangle.

    Returns:
        float: L'aire du rectangle.
    """
    return longueur * largeur
```

Une **string documentation**, placée dans le bloc d'instructions — accessible par `help()`.

---

## Documenter ce qui peut échouer

```python
def diviser(a: int, b: int) -> float:
    """
    Retourne le quotient de a par b.
    """
    return a / b
```

La signature dit **qui** on appelle, elle ne dit pas **quand ça casse**. Une section `Raises:` dans la docstring le dit — et se lit par `help()`.

Les quatre rubriques d'un fichier : **en-tête du module**, **docstring de chaque fonction publique**, **commentaires aux endroits non évidents** (le pourquoi), **annotations de type**. Et la règle qui les précède : on documente **après** que ça marche.

---

<!-- _class: lead -->

# 23 - Les modules

## Réutiliser le code des autres, et le vôtre

---

## Le tour complet du chapitre

| Ce qu'on veut faire | Comment |
|---|---|
| Tout le module | `import module` |
| Le module sous un autre nom | `import module as nom` |
| Un seul élément | `from module import element` |
| Savoir ce qu'il y a dedans | `dir(module)` |
| Installer un package | `pip install nom` |
| S'informer sur un package | `pip show nom` |
| Lister ce qui est installé | `pip list`, `pip freeze` |
| Désinstaller | `pip uninstall nom` |
| Connaître des modules courants | le tour d'horizon du chapitre |

---

## Trois façons d'importer

```python
import os

from os import getcwd

import os as o
```

La forme `from os import *` est **formellement déconseillée**.

---

## Installer, lister, désinstaller avec `pip`

```shell
pip install requests
```

```shell
pip show requests
```

```shell
pip list
pip freeze > requirements.txt
```

```shell
pip uninstall nom_du_module
```


Sous Linux, c'est parfois `pip3` : certaines distributions réservent encore `pip` à Python 2.

---
<!-- _class: exercise -->

## L'exercice du chapitre

- **50.** Module de calcul : `calcul.py` avec quatre opérations annotées et documentées, puis `main.py` qui l'importe.
- Clé : `def addition(a: int, b: int) -> int:` avec sa docstring, puis `from calcul import addition` dans `main.py`

Le code complet de la correction est au chapitre 23 du support.

---

<!-- _class: lead -->

# 24 - Les environnements virtuels

## Un interpréteur propre par projet

---

## Pourquoi un environnement virtuel

![Deux sorties de `pip list` côte à côte w:760](assets/venv-pip-list.png)

À gauche, un interpréteur déjà chargé de bibliothèques de données ; à droite, un environnement neuf où ne figurent que `pip`, `setuptools` et `wheel`.

---

## Créer et activer

```shell
python -m venv .\myenv
```

```shell
# Windows
.\myenv\Scripts\activate

# Linux et macOS
source myenv/bin/activate
```

- Par convention, on nomme cet environnement **`myenv`**.
- Une fois activé, le terminal affiche son nom entre parenthèses.
- Il se crée **dans le dossier du projet**.

---

## Vérifier, travailler, désactiver

```shell
pip list
pip install pandas
pip freeze > requirements.txt
deactivate
```

- `pip install` vise désormais **le dossier du projet**, plus l'interpréteur global.
- `pip list` doit être **vide de toute bibliothèque de données** avant d'installer quoi que ce soit.

---
<!-- _class: exercise -->

## Les trois exercices du chapitre

- **51.** Installer dans `myenv` : `pip install requests flask`, puis `pip list` pour vérifier.
- **52.** Désactiver : `deactivate`, puis `pip list` de nouveau, les deux packages ont disparu.
- **53.** Créer et activer : `py -3.11 -m venv myenv`, l'activer, puis afficher le chemin de l'interpréteur.

---

<!-- _class: correction -->

## Les corrections, la clé de chacune

- **51.** `pip install requests flask`, puis `pip list` : les deux packages y figurent
- **52.** `deactivate`, puis `pip list` : `requests` et `flask` ne sont plus là
- **53.** `py -3.11 -m venv myenv`, puis `myenv\Scripts\activate` ou `source myenv/bin/activate`

Le code complet de chaque correction est au chapitre 24 du support.

---

## Le travail de fin de cours

**TP-01 — Analyser deux jeux de données**

- Un premier exercice sur trente citations d'un auteur, un second sur le Titanic avec le seul module `csv`.
- **En dehors des séances**, plus un approfondissement.
- Il mobilise l'ensemble des briques du cours, sur des données réelles.
- Deux choses que le cours n'a pas faites y sont écrites noir sur blanc.

---

<!-- _class: lead -->

# Python impératif — les fondamentaux

## De la variable à l'environnement virtuel

Ce que vous emportez : nommer, décider, répéter, ranger, découper en fonctions.

- Le TP de clôture vous attend : trente citations, puis le Titanic.
- La suite du parcours : la programmation orientée objet.
