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

<!-- _class: exercise -->

## EXERCICE 53 — Repérer les noms invalides

Le script ci-dessous ne s'exécute pas. Supprimez les variables dont le nom est
invalide, jusqu'à ce qu'il s'exécute sans erreur.

```python
break    = 3
_var     = "coucou"
123var_  = 123
%coucou% = 'ça marche là'
var_2    = 'toujours pas, non...'

print("Plus d'erreurs à signaler (ง ͠° ͟ل͜ ͡°)ง")
```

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

## EXERCICE 1 — Créer ses premières variables (≈ 5 min)

```python
# Créer une variable prenom contenant votre prénom

# Créer une variable age contenant votre âge

# Créer une variable majeur contenant un booléen pour déterminer si oui ou non, vous êtes majeur(e)

# Créer une variable voie contenant le nombre à virgule (float) 9.75

# Afficher les variables

# Optionnel : annoter chaque variable avec son type (str, int, bool, float)
```

---

<!-- _class: correction -->

## Correction — Créer ses premières variables

```python
prenom: str = "Victor"
age: int = 30
majeur: bool = True
voie: float = 9.75

print(prenom, age, majeur, voie)
```

Deux pièges : le booléen s'écrit `True` avec une majuscule, et le nombre à virgule avec un **point** — `9,75` serait deux valeurs séparées par une virgule.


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

<!-- _class: exercise -->

## EXERCICE 52 — Affectations multiple et parallèle

- Initialisez trois variables à la même valeur, en une seule ligne.
- Initialisez deux variables `message1` et `message2` avec des chaînes de caractères différentes en même temps.
- Utilisez l'affectation parallèle pour échanger les valeurs de `message1` et `message2`.
- Affichez les valeurs de `message1` et `message2` pour vérifier l'échange.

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

## EXERCICE 2 — Échanger deux variables (≈ 3 min)

- Posez `message1 = "Hello"` et `message2 = "World"` sur une seule ligne.
- Échangez leurs valeurs sans variable temporaire.
- Affichez-les pour vérifier.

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

<!-- _class: exercise -->

## EXERCICE 3 — Types et conversions (≈ 7 min)

```python
boolean = True
nombre_entier = 12

# Vérifier si le type bool est bien une sous-classe du type int, et afficher le résultat
print()

# Converter nombre_entier en string sans le stocker, et afficher le résultat
print()

# Afficher le type de nombre_entier dans la console
print()
```

---

<!-- _class: correction -->

## Correction — Types et conversions

```python
print(issubclass(bool, int))    # True
print(issubclass(int, bool))    # False : l'hérédité ne se lit pas en sens inverse

print(str(nombre_entier))

print(type(nombre_entier))
```

---

<!-- _class: synthese -->

<div class="synthese-label">SYNTHÈSE</div>

## Ce que vous savez des types

- Quatre types de base : `int`, `float`, `str`, `bool`, et leurs conversions.
- Le type se déduit de la valeur, et peut s'annoncer : `nombre: int = 42`.
- `True` vaut `1`, `False` vaut `0` : le booléen est un entier qui s'ignore.
- Nommer une variable, la lire, la réaffecter, et poser plusieurs valeurs d'un coup.

---

<!-- _class: lead -->

# 07 - Intéragir avec l'utilisateur

## `input()`, et son piège

---

<!-- _class: exercise -->

## EXERCICE 50 — Recueillir une fiche

Complétez le script : demandez le nom, le prénom et l'âge de l'utilisateur, puis
affichez toutes les informations à la fin du script.

```python
# Utiliser la fonction input pour recueillir le nom, le prénom et l'âge

# Afficher toutes les informations à la fin du script
```

---

<!-- _class: exercise -->

## EXERCICE 51 — Calculer à partir d'une saisie

Complétez le script : demandez à l'utilisateur un nombre entier, puis affichez ce
nombre auquel vous aurez préalablement ajouté `3.14`.

```python
# Utiliser la fonction input pour demander à l'utilisateur de donner un nombre entier

# Afficher le nombre donné auquel on a préalablement ajouté 3.14
```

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

<!-- _class: lead -->

# 08 - Les méthodes de chaînes de caractères

## Votre premier contact avec les méthodes d'un objet

---

<!-- _class: exercise -->

## EXERCICE 47 — Compter une lettre

Comptez le nombre de `e` dans la phrase suivante, puis affichez le résultat.

```python
phrase = "J'aime bien le python même si le snake case, ça fait bizarre au début"
```

---

<!-- _class: exercise -->

## EXERCICE 48 — Nettoyer une chaîne

Transformez la phrase suivante pour qu'elle devienne exactement `Python c'est trop
cool`. **Une seule ligne de code** est autorisée pour la transformation, puis affichez
le résultat.

```python
phrase = " python\tc'est\ntrop cool   xx"
```

---

<!-- _class: exercise -->

## EXERCICE 49 — Compter des phrases

Comptez le nombre de phrases dans ce texte, puis affichez le résultat.

```python
texte_super_interessant = """L'ornithorynque ne peut être confondu avec aucun autre animal. C'est un petit mammifère – il dépasse rarement 2 kg – vraiment original, à la fourrure courte et dense et au large bec de canard.

Son pelage est typique d'une espèce aquatique. La peau est protégée par une dense couche de poils de bourre, qui maintiennent une pellicule d'air tempéré entre elle et l'eau. Les poils de jarre, plus longs, protègent l'ensemble. La fourrure est presque aussi dense sur le ventre que sur le dos. Seule la couleur change.
"""
```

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

## EXERCICE 4 — Chaîner les remplacements (≈ 4 min)

En chaînant la méthode `replace()`, transformez la phrase suivante en `Au clair du soleil`, puis affichez le résultat.

```python
base = "Au clair de la lune"
```

---

<!-- _class: correction -->

## Correction — Chaîner les remplacements

```python
base = "Au clair de la lune"
repl = base.replace("lune", "soleil").replace("de", "du").replace(" la", "")

print(repl)
```

---

<!-- _class: lead -->

# 09 - Les opérateurs mathématiques

## Sept opérateurs couvrent l'essentiel

---

<!-- _class: exercise -->

## EXERCICE 43 — Fonctions de la bibliothèque `math`

```python
import math

# 1. Calculez la racine carrée de 81

# 2. Arrondissez 7.8 à l'entier inférieur

# 3. Arrondissez 7.2 à l'entier supérieur
```

---

<!-- _class: exercise -->

## EXERCICE 44 — Assignations composées

```python
# 1. Initialisez la variable a avec la valeur 10, puis ajoutez 5 à a

# 2. Initialisez la variable b avec la valeur 20, puis soustrayez 7 de b

# 3. Initialisez la variable c avec la valeur 3, puis multipliez c par 4

# 4. Initialisez la variable d avec la valeur 50, puis divisez d par 2

# 5. Initialisez la variable e avec la valeur 9, puis calculez le reste de la division de e par 4
```

---

<!-- _class: exercise -->

## EXERCICE 45 — Opérateurs de comparaison

```python
# 1. Vérifiez si 15 est supérieur à 10

# 2. Vérifiez si 8 est inférieur ou égal à 8

# 3. Vérifiez si 20 est égal à 25

# 4. Vérifiez si 30 est différent de 30

# 5. Vérifiez si "Bonjour" est identique à "bonjour"
```

---

<!-- _class: exercise -->

## EXERCICE 46 — Opérateur d'appartenance

```python
# 1. Vérifiez si le caractère 'a' est présent dans la chaîne "programmation"

# 2. Vérifiez si le mot "Python" est présent dans la phrase "Le Python est un langage génial"

# 3. Vérifiez si le nombre 5 est présent dans la liste [1, 2, 3, 4, 6]

# 4. Vérifiez si la lettre 'z' est absente de la chaîne "éducation"

# 5. Vérifiez si le nombre 10 n'est pas dans la liste [2, 4, 6, 8]
```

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

## EXERCICE 5 — Calculs de base (≈ 4 min)

```python
# 1. Calculez la somme de 15 et 23

# 2. Soustrayez 42 de 57

# 3. Multipliez 6 par 9

# 4. Divisez 100 par 25

# 5. Trouvez le reste de la division de 29 par 5

# 6. Effectuez une division entière de 29 par 5

# 7. Calculez 2 à la puissance de 10
```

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

## EXERCICE 6 — Le bulletin de naissance (≈ 10 min)

```python
# À partir des variables suivantes, et sans les modifier, formater la chaîne suivante pour obtenir le résultat suivant :
# "Bonjour, je m'appelle Bobby, j'ai 0030 ans, je suis né le May 26 1992."

# Printer la phrase

from datetime import date 

prenom         = "bobby"
age            = 30
date_naissance = date(1992, 5, 26)
```

---

<!-- _class: correction -->

## Correction — Le bulletin de naissance

```python
from datetime import date

prenom = "bobby"
age = 30
date_naissance = date(1992, 5, 26)

print(f"Bonjour, je m'appelle {prenom.capitalize()}, "
      f"j'ai {age:04d} ans, "
      f"je suis né le {date_naissance:%B %d %Y}.")
```

- `{prenom.capitalize()}` : une méthode de chaîne, pas une réécriture à la main.
- `{age:04d}` : une option de formatage, pas des zéros collés à la main.
- `{date_naissance:%B %d %Y}` : les codes de date produisent « May 26 1992 ».

---

<!-- _class: lead -->

# 11 - Les structures conditionnelles

## Un pilier de la programmation

---

<!-- _class: exercise -->

## EXERCICE 41 — Le OU exclusif

```python
# Demander à un utilisateur de taper un mot
# Si celui-ci possède la lettre e OU la lettre a printer "Beep"
# Si celui-ci possède la lettre e OU la lettre a, mais sans que les deux conditions soient vraies en même temps, printer "Boop"
```

---

<!-- _class: exercise -->

## EXERCICE 42 — Couleurs en match case (facultatif)

```python
# A l'aide d'un match case et d'une boucle, printer "RGB" lorsque la couleur présente dans la liste suivante est une couleur au format RGB (Red Green Blue), et printer "RGBA" lorsque la couleur est au format RGBA (Red Green Blue Alpha).

# Si r, g, et b sont égaux à 0 (quel que soit le format de la couleur), alors il faudra printer "Couleur noire" en priorité seulement si la valeur d'alpha (si elle existe) est supérieure à 0

# Si r, g, et b sont égaux à 255 (quel que soit le format de la couleur), alors il faudra printer "Couleur blanche" en priorité seulement si la valeur d'alpha (si elle existe) est supérieure à 0

# Résultat attendu: RGB RGBA RGB de couleur noire RGBA RGBA RGBA de couleur blanche RGBA

colors = [(12, 72, 89), (23, 77, 200, 1), (0, 0, 0), (123, 123, 67, 1), (255, 255, 255, 0), (255, 255, 255, 1), (0, 0, 0, 0)]

# … la suite est dans le support
```

> ⚠️ Le gabarit ci-dessus est indenté avec des **tabulations**, comme dans le
> fichier d'origine. Reprenez-le avec 4 espaces : Python 3 refuse de mélanger
> tabulations et espaces dans un même bloc.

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

## EXERCICE 7 — Pair, impair, ou n'importe quoi (≈ 8 min)

```python
# Demander à l'utilisateur de taper un nombre
# Si celui-ci est pair, printer "Vous avez entré un nombre pair."
# Si celui-ci est impair, printer "Vous avez entré un nombre impair."
# Si l'information entrée n'est pas un nombre printer "Vous devez entrer un nombre!"
```

---

<!-- _class: correction -->

## Correction — Pair, impair, ou n'importe quoi

```python
nombre = input("Taper un nombre")

if not nombre.isdigit():
    print("Vous devez entrer un nombre!")
elif int(nombre) % 2 == 0:
    print("Vous avez entré un nombre pair.")
elif int(nombre) % 2 != 0:
    print("Vous avez entré un nombre impair.")
```

La dernière branche pourrait s'écrire `else:`. Et `isdigit()` répond `False` pour `"−3"` ou `"2,5"`.

---

<!-- _class: lead -->

# 12 - Les modules standards de Python

## Ce qui est déjà là quand Python s'installe

---

<!-- _class: exercise -->

## EXERCICE 39 — Un âge avec `datetime`

```python
# Avec l'aide du module datetime, afficher l'âge de la personne possédant la date de naissance suivante

date_naissance = "1998-04-23"
```

📌 [Documentation datetime](https://docs.python.org/fr/3/library/datetime.html)

---

<!-- _class: exercise -->

## EXERCICE 40 — Un trieur de fichiers (facultatif)

```python
# A l'aide du module zipfile, extraire l'archive sources.zip
# A l'aide du module pathlib, ou os, et d'une boucle, créer un trieur de fichier qui va répartir les fichiers extraits en 5 dossiers (Musique, Videos, Images, Documents, Divers) selon les règles suivantes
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

# … la suite est dans le support
```

📌 [Documentation ZipFile](https://docs.python.org/fr/3/library/zipfile.html)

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

## EXERCICE 8 — Cinq nombres dans un fichier (extrait)

Objectif du chapitre : écrire un script qui produit des valeurs, les met en forme, et s'appuie sur un module de la bibliothèque standard.

Trois exercices au chapitre : **Cinq nombres dans un fichier**, **Un âge avec `datetime`**, **Un trieur de fichiers**.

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

<!-- _class: exercise -->

## EXERCICE 37 — Plonger dans une liste

```python
# Printer le nombre 5 à partir de la liste suivante
liste = [1, 2, [3, 4, [5, 6, 7]]]

# A l'aide d'une slice, extrayez une liste contenant 3 et 4
```

---

<!-- _class: exercise -->

## EXERCICE 38 — Un texte, des phrases, un ordre inverse

```python
# A partir du texte suivant, créer une liste contenant chacune des phrases
# Créer une slice regroupant les phrases du texte en inversant leur ordre d'apparition
# Joindre la slice avec un antislash pour séparateur et printer le résultat

texte = "Les Cucurbitaceae (Cucurbitacées) sont une famille de plantes dicotylédones de l'ordre des Cucurbitales, originaires pour la plupart des régions tropicales et subtropicales, qui comprend environ 800 espèces réparties en 180 genres. Ce sont généralement des plantes herbacées, annuelles ou vivaces, à port rampant ou grimpant, aux tiges munies de vrilles, et plus rarement des arbustes. Ces plantes sont sensibles au gel. Les fleurs sont unisexuées, portées parfois par les mêmes plantes (monoïques), parfois par des plantes différentes (dioïques). Les fruits sont le plus souvent des baies modifiées appelées péponides, plus rarement des fruits secs (capsules, samares). De nombreuses espèces sont cultivées pour leur fruits comestibles (courges, courgettes, concombres, cornichons, doubeurres, melons, pastèques, chayotes, etc.) et parfois pour leurs graines (courge à huile, pistache africaine). Leur domestication est très ancienne et remonte à plusieurs milliers d'années, tant dans le Nouveau Monde (Cucurbita, Sechium) que dans l'Ancien (Citrullus, Cucumis, Lagenaria, Luffa, Albanus Quénetus)."
```

*Pour aller plus loin (facultatif).* Comptez le nombre de phrases obtenues avec `len()`, puis vérifiez que le dernier élément de la liste inversée est bien la première phrase du texte.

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

## EXERCICE 9 — Insérer, trier… et filtrer (~10 min)

```python
# Ajouter/insérer 2 en dernier élément de la liste
# Ajouter/insérer 31 en premier élément de la liste
# Ajouter/insérer 100 au milieu de la liste (doit fonctionner quelle que soit la longueur de la liste)
# Printer la liste obtenue
# Créer un objet filter, qui ne retient de la liste que les éléments inférieurs ou égaux à 30
# Printer l'objet sous forme d'une liste

li = [23, 12, 7, 38, 90, 9, 1, 0]
```

---

<!-- _class: correction -->

## Correction — Insérer, trier… et filtrer

```python
li = [23, 12, 7, 38, 90, 9, 1, 0]
li.append(2)
li.insert(0, 31)
li.insert(len(li) // 2, 100)
print(li)
filtre = filter(lambda x: x <= 30, li)
print(list(filtre))
```

Le milieu passe par `len(li) // 2` — **division entière** : `len(li) / 2` donnerait un flottant que `insert()` refuse. Et on nomme la variable `filtre`, jamais `filter`.

---

<!-- _class: lead -->

# 15 - Les boucles

## Répéter sans se répéter dans le code

---

<!-- _class: exercise -->

## EXERCICE 31 — La somme, sans `sum()`

```python
# Sans utiliser la fonction sum(), retourner la somme de la liste suivante à l'aide d'une boucle

liste_somme = [12.3, 34, 1, 0.4, 23, -17, 76, -300.2]
```

---

<!-- _class: exercise -->

## EXERCICE 32 — Le factoriel de 10

```python
# A l'aide d'une boucle et d'une range, calculer le factoriel de 10 (Résultat: 3 628 800) (1*2*3*4*5*6*7*8*9*10)
# Le factoriel d'un entier n est le produit des nombres entiers strictement positifs inférieurs ou égaux à n
# Printer le résultat
```

---

<!-- _class: exercise -->

## EXERCICE 33 — Oui, ou non

```python
# A l'aide d'une boucle while, demander à l'utilisateur de "Taper oui, ou non.", et tant que ce dernier n'a pas tapé "non", continuer de lui demander "Taper oui, ou non."
# Si l'utilisateur ne tape ni "oui", ni "non", continuer la boucle en lui mettant un message d'erreur car l'input est invalide
```

---

<!-- _class: exercise -->

## EXERCICE 34 — Index et valeurs

```python
# A partir de la liste suivante printer le résultat suivant à l'aide d'une boucle :
# "L'élément à l'index 0 est a"
# "L'élément à l'index 1 est 3"
# "L'élément à l'index 2 est True"
# ...

ma_liste = ['a', 3, True, "coucou", 'r', 3.14, [1, 2, 3]]
```

---

<!-- _class: exercise -->

## EXERCICE 35 — Compréhension avec `else`

```python
# A l'aide d'une compréhension de liste générer une nouvelle liste suivant les règles suivante :
# Si le chiffre est un multiple de 5, le multiplier par 2
# Sinon, retourner sa division entière par 3
# Printer la nouvelle liste obtenue

liste_de_base = [23, 1, 27, 28, 3, 4, 763, 12, 90]
```

---

<!-- _class: exercise -->

## EXERCICE 36 — Aplatir et trier (facultatif)

```python
# A l'aide de boucles imbriquées, créer une nouvelle liste "flat", qui sera une liste aplatie de "liste", ayant les éléments classés dans l'ordre décroissant : [7, 6, 5, 4, 3, 2, 1]

liste = [1, 3, 7, [4, 6, [5, 2]]]
```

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

## EXERCICE 10 — L'intrus (~3 min)

```python
# A l'aide d'une boucle, parcourir la liste suivante à la recherche de l'intrus
# Une fois l'intrus trouvé, printer "intrus trouvé!" et sortir de la boucle

liste = ["bernard", "gérard", "gontran", "jacqueline", "intrus", "nadia", "jack"]
```

---

<!-- _class: correction -->

## Correction — L'intrus

```python
for name in liste:
    if name == "intrus":
        print("intrus trouvé!")
        break
```

`nadia` et `jack` ne sont jamais regardés : le `break` quitte la boucle. On pourrait ajouter un `else` aligné sur le `for` pour signaler qu'aucun intrus n'a été trouvé.

---

<!-- _class: exercise -->

## EXERCICE 11 — Tous les palindromes sont-ils là ? (~5 min)

```python
# A l'aide d'une boucle, printer une seule fois True si toutes les chaînes de la liste sont des palindromes, False sinon.

palindromes = ["kayak", "coloc", "malayalam", "pop", "erre"]
```

Un palindrome se lit de la même manière de gauche à droite que de droite à gauche. Huit exercices à ce chapitre : la somme sans `sum()`, le factoriel de 10, oui ou non, index et valeurs, compréhension avec `else`, aplatir et trier (facultatif).

---

<!-- _class: lead -->

# 16 - Les dictionnaires

## L'association clé - valeur

---

<!-- _class: exercise -->

## EXERCICE 28 — Ajouter un utilisateur

```python
# Ajouter un nouvel utilisateur à "Mon super site" avec le nom, prénom, date de naissance et nombre d'abonnés de votre choix et printer le dictionnaire obtenu avec pprint pour obtenir un résultat plus lisible
```

---

<!-- _class: exercise -->

## EXERCICE 29 — Supprimer une abonnée

```python
# Supprimer l'abonnée Patricia Kaas et printer le dictionnaire obtenu avec pprint
```

---

<!-- _class: exercise -->

## EXERCICE 30 — Moyenne d'âge des utilisateurs

```python
# Retourner la moyenne des âges en années des utilisateurs
# Printer le résultat (~32.5 sans votre utilisateur créé)
```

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

## EXERCICE 12 — Somme des abonnés de tous les sites (~6 min)

```python
# Retourner la somme du nombre d'abonnés de tous les utilisateurs de tous les sites à l'aide d'une boucle
# Printer le résultat (16583728 sans votre utilisateur créé)
```

---

<!-- _class: correction -->

## Correction — Somme des abonnés de tous les sites

```python
total = 0
for site in mes_sites.values():
    for utilisateur in site["utilisateurs"]:
        total += utilisateur["nombre_abonnes"]

print("nombre total d'abonné de tous les utilisateurs:", total)
```

Boucle externe sur les **sites**, boucle interne sur les **utilisateurs**, accumulateur initialisé **avant** les boucles.

---

<!-- _class: lead -->

# 17 - Les tuples

## Des collections ordonnées, mais immuables

*Facultatif : peut être sauté sans casser la suite.*

---

<!-- _class: exercise -->

## EXERCICE 25 — Créer, convertir, reconvertir

```python
# 1. Créez un tuple avec les éléments suivants : 10, 20, 30, 40. Affichez ce tuple.

# 2. Convertissez ce tuple en une liste, puis affichez cette liste.

# 3. Modifiez le premier élément de la liste pour qu'il soit égal à 15, puis affichez la liste.

# 4. Convertissez la liste modifiée en un nouveau tuple, puis affichez ce nouveau tuple.
```

---

<!-- _class: exercise -->

## EXERCICE 26 — Modifier sans modifier

```python
# 1. Créez un tuple contenant une chaîne de caractères, un nombre, et une liste. Affichez ce tuple.

# 2. Accédez au troisième élément du tuple (la liste) et modifiez son premier élément pour qu'il soit égal à 10. Affichez le tuple.

# 3. Essayez de modifier le deuxième élément du tuple directement pour qu'il soit égal à 200. Que se passe-t-il ?
```

---

<!-- _class: exercise -->

## EXERCICE 27 — Tuple ou liste, la course (facultatif)

```python
# 1. Créez un tuple contenant les nombres de 1 à 1000. Utilisez la fonction range() pour vous aider.

# 2. DEFI : Comparez le temps de création d'un tuple et d'une liste contenant les mêmes éléments en utilisant la fonction time de la bibliothèque time.
# Note: Les résultats de temps peuvent varier en fonction de l'environnement d'exécution
import time
```

> 📌 La consigne d'origine portait sur un million d'éléments ; le corrigé travaille
> sur 1000 pour rester rapide à exécuter en salle. Gardez la même écriture avec
> `range(1, 1_000_001)` si vous voulez une mesure plus nette.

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

Le tuple garantit ses **références**, pas le contenu des objets muables qu'il héberge. Aller-retour en liste, modifier, reconvertir : c'est l'exercice 1 du chapitre.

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

<!-- _class: exercise -->

## EXERCICE 13 — Union, éléments communs, éléments distincts (~7 min)

```python
# A l'aide d'une méthode de set
# Extraire une union des 2 sets
# Extraire les éléments communs aux 2 sets
# Extraire les éléments qui ne sont pas en commun entre les 2 sets
# Printer les résultats au fur et à mesure

set_1 = {"coucou", True, 2, 't', 76, False, "test"}
set_2 = {"python", 2.2, 'x', False, "test", 76, "la réponse D"}
```

Une **méthode de set** par question, pas une boucle — et les trois résultats imprimés dans l'ordre des questions.

---

<!-- _class: synthese -->

<div class="synthese-label">SYNTHÈSE</div>

## Ce que vous savez des collections

- Quatre conteneurs : liste, tuple, dictionnaire, set, chacun avec son usage.
- La liste se modifie en place, le tuple non : le muable et l'immuable en pratique.
- Parcourir, filtrer, trier, et choisir la structure qui raccourcit le code.

---

<!-- _class: lead -->

# 19 - Les fonctions

## Le mot le plus courant en programmation

---

<!-- _class: exercise -->

## EXERCICE 22 — Une fonction qui ne retourne rien

```python
# Créer une fonction extendator ne prenant aucun paramètre, et qui ne retourne rien.
# Faire en sorte qu'elle modifie la liste suivante définie dans l'espace global en l'étendant de la liste suivante [4, 5, 6]

liste_depart = [1, 2, 3]
```

---

<!-- _class: exercise -->

## EXERCICE 23 — Composer deux fonctions

```python
# Créer une fonction add prenant en paramètres deux nombres et qui retourne l'addition de ses deux nombres
# Créer une fonction carre qui prend un nombre en paramètre et retourne ce dernier élevé au carré
# A l'aide de ses deux fonction, retourner la somme des carrés de 2 et 3 (2² + 3²)
# Printer le résultat
```

---

<!-- _class: exercise -->

## EXERCICE 24 — Le labyrinthe (facultatif)

```python
# Le labyrinthe
# Partant de maze[0][0] (8) dans le labyrinthe, créer une fonction récursive capable de trouver la sortie (9)
# Les 0 présents dans le labyrinthe sont les murs infranchissables
# Les 1 sont des chemins possibles
# Parcours en diagonale interdit
# L'entrée du labyrinthe sera toujours à [0][0]
# La fonction fonctionne quelque soit la longueur et la largeur du labyrinthe
# La fonction ne prévoit pas le cas de figure suivant où quatre 1 sont côte à côte :
# [[8, 1, 1*, 1*]
#  [0, 0, 1*, 1*] -> *quatre 1 en carré interdit boucle infinie probable
# … la suite est dans le support
```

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

## EXERCICE 14 — Une fonction racine carrée (~5 min)

```python
# Créer une fonction square_root prenant un nombre en paramètre, et retournant la racine carrée de ce nombre (vous pouvez utiliser le module math)
# Printer l'appel de la fonction avec un nombre donné
```

---

<!-- _class: correction -->

## Correction — Une fonction racine carrée

```python
import math
def square_root(number):
    return math.sqrt(number)

print(square_root(4))
```

La fonction **retourne** une valeur, elle ne se contente pas de la printer ; le module est importé **avant** la définition.

---

<!-- _class: lead -->

# 20 - Les arguments flexibles

## `*args` et `**kwargs`

*Facultatif : peut être sauté sans casser la suite.*

---

<!-- _class: exercise -->

## EXERCICE 20 — Informations et produit avec `**kwargs`

```python
# 1. Créez une fonction `infos_personnelles` qui prend un nombre variable d'arguments par mot-clé et affiche ces informations. Testez la fonction.

# 2. Créez une fonction `multiplication_kwargs` qui multiplie les valeurs des arguments par mot-clé qui sont des nombres. Testez la fonction.

# Exemple :
print(multiplication_kwargs(a=2, b=3, c=4)) # 2 * 3 * 4 => 24
print(multiplication_kwargs(a=2, b="toto", c=4)) # 2 * 4 => 8
```

---

<!-- _class: exercise -->

## EXERCICE 21 — Tout combiner

```python
# 1. Créez une fonction `affiche_details` qui accepte un argument positionnel, un nombre variable d'arguments positionnels et un nombre variable d'arguments par mot-clé. Testez la fonction.
```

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

## EXERCICE 15 — Somme et affichage avec `*args` (~5 min)

```python
# 1. Créez une fonction `addition` qui prend un nombre variable d'arguments et retourne leur somme. Testez la fonction.
```

Trois exercices à ce chapitre : somme et affichage avec `*args`, informations et produit avec `**kwargs`, puis tout combiner.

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

## EXERCICE 16 — Créer un module de calcul (~20 min)

1. Créez un module `calcul.py` contenant des fonctions de base pour les opérations mathématiques : addition, soustraction, multiplication, et division. Utilisez des annotations de type et des docstrings pour chaque fonction.
2. Créez un fichier `main.py` qui importe le module `calcul` et utilise ses fonctions. Assurez-vous d'utiliser des annotations de type pour les variables et les fonctions.

Le chapitre 21 et le chapitre 22 se retrouvent ici : **annotations** et **docstrings** sont exigées. Et `main.py` doit être dans le **même répertoire**, sinon l'import ne trouve rien.

---

<!-- _class: lead -->

# 24 - Les environnements virtuels

## Un interpréteur propre par projet

---

<!-- _class: exercise -->

## EXERCICE 18 — Installation de packages dans l'environnement virtuel

1. Assurez-vous que l'environnement virtuel `myenv` est activé.
2. Installez les packages `requests` et `flask`.
3. Vérifiez que les packages sont installés en listant les packages de l'environnement.

---

<!-- _class: exercise -->

## EXERCICE 19 — Désactivation de l'environnement virtuel

1. Avec l'environnement virtuel `myenv` activé, désactivez l'environnement.
2. Vérifiez que l'environnement virtuel est désactivé et afficher de nouveau la liste des packages qui sont installés.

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

## EXERCICE 17 — Création et activation d'un environnement virtuel (~7 min)

1. Ouvrez un terminal.
2. Créez un environnement virtuel nommé `myenv` en utilisant Python 3.11.
3. Activez cet environnement virtuel.
4. Vérifiez que l'environnement virtuel est activé en affichant le chemin de l'interpréteur Python.

Trois exercices à ce chapitre, tous dans un terminal.

---

<!-- _class: correction -->

## Correction — Création et activation d'un environnement virtuel

```shell
py -3.11 -m venv myenv

# Windows
.\myenv\Scripts\activate
```

Le chemin affiché par la vérification doit se trouver **dans le dossier de l'environnement** ; précisez bien la **version** de Python à la création.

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
