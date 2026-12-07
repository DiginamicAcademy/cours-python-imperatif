# Objectifs et points clés

Ce fichier rassemble, chapitre par chapitre, les objectifs et les points clés
du cours. Il n'entre pas dans le support PDF : il reste à consulter en ligne.

Chaque chapitre du support n'en porte plus que le renvoi.

## 00.1 - Deux paradigmes : impératif et objet

À l'issue de ce chapitre, vous serez capable de :

- **Définir** la programmation impérative et ce qu'on entend par « état d'un programme ».
- **Opposer** programmation impérative et programmation déclarative.
- **Expliquer** ce qu'est un objet et ce qu'il apporte par rapport à une simple suite d'instructions.
- **Justifier** pourquoi un cours de Python « impératif » parle quand même d'objets.

### Points clés

- **Impératif = les étapes.** On décrit une séquence d'instructions qui modifie
  l'état du programme, dans l'ordre.
- **Déclaratif = le résultat.** On dit ce qu'on veut obtenir, la machine choisit
  comment.
- Un **objet** rassemble des variables (caractéristiques) et des fonctions
  (actions) dans un même bloc cohérent.
- En Python, **tout est objet** : on manipule des objets dès la première variable.
- Il existe une manière attendue d'écrire du Python : la **PEP 8**.

## 00.2 - Introduction à Python

À l'issue de ce chapitre, vous serez capable de :

- **Expliquer** ce que signifie « langage interprété » et ce qui le distingue d'un langage compilé.
- **Citer** les atouts de Python qui en font un langage adapté aux débutants.
- **Situer** les domaines d'utilisation de Python et les bibliothèques associées.

### Points clés

- Python est **interprété** : le code est exécuté ligne par ligne, sans compilation préalable.
- Sa **syntaxe lisible** et sa communauté en font un langage adapté aux débutants.
- Il est **polyvalent** et **multiplateforme**, avec un écosystème de bibliothèques très riche.
- Son essai récent vient surtout de la donnée et de l'IA, mais son usage courant reste le script et l'automatisation.
- Le programme de ces deux jours : les briques impératives universelles, puis les réflexes de professionnalisation.

## 00.3 - Installation du poste de travail

À l'issue de ce chapitre, vous serez capable de :

- **Installer** Python en l'inscrivant dans les variables d'environnement.
- **Vérifier** depuis un terminal que l'interpréteur est accessible et qu'il répond.
- **Configurer** VS Code avec l'extension Python et un formateur automatique.
- **Exécuter** un premier script, puis le lancer en mode débogage avec un point d'arrêt.
- **Préparer** un espace de notes exécutables et un dossier de travail versionné.

### Points clés

- **Cochez « Add Python to PATH »** : c'est la case qui rend la commande `python` disponible partout.
- On vérifie une installation avec `python --version` (Windows) ou `python3 --version` (macOS, Linux).
- VS Code + extension Python + Black Formatter = écrire, exécuter et formater sans y penser.
- Un **point d'arrêt** et le mode debug remplacent des heures de `print()` pour comprendre un programme.
- Un environnement virtuel par projet isolera plus tard vos dépendances ; l'installation globale suffit pour ce cours.
- Notes exécutables et dépôt cloné : votre travail doit survivre à la séance et se retrouver.

## 01 - Les variables

À l'issue de ce chapitre, vous serez capable de :

- **Créer** une variable et **réutiliser** sa valeur dans une expression.
- **Décrire** les quatre étapes du cycle de vie d'une variable en Python.
- **Appliquer** les règles de nommage imposées par le langage et la convention `snake_case`.
- **Vérifier** qu'un nom n'est pas réservé par le langage avec le module `keyword`.
- **Reconnaître** qu'une variable Python est un objet, et le voir dans le code.

### Points clés

- Une variable **stocke une valeur pour la réutiliser** ; son nom est une
  étiquette, pas une boîte.
- Cycle de vie : **déclaration, affectation, lecture, suppression automatique**
  par le ramasse-miettes.
- Python pratique le **typage dynamique** : le type est déduit de la valeur, jamais
  écrit.
- Un nom de variable : pas de chiffre au départ, pas d'espace, que des caractères
  alphanumériques et `_`, et jamais un mot réservé (`keyword.kwlist` pour vérifier).
- Convention Python : **`snake_case`**.
- **Toute variable est un objet** : on peut lui appliquer des méthodes.

## 02 - Les chaînes de caractères

À l'issue de ce chapitre, vous serez capable de :

- **Écrire** une chaîne de caractères en simple ou en double quote, et **justifier** ce choix.
- **Échapper** un caractère qui autrement aurait une signification pour le langage.
- **Écrire** une chaîne s'étendant sur plusieurs lignes.
- **Utiliser** les caractères spéciaux `\n`, `\t` et `\b`.
- **Neutraliser** les anti-slashs d'un chemin Windows avec une chaîne brute (*raw string*).

### Points clés

- `''` et `""` décrivent la même chose : préférez les **doubles quotes**, qui
  évitent d'échapper les apostrophes.
- Les **triples quotes** `"""…"""` ou `'''…'''` écrivent une chaîne multilignes en
  conservant la mise en forme.
- `\n`, `\t`, `\b` sont des caractères spéciaux : le `\` **échappe** le caractère
  suivant.
- Un `r"…"` rend les anti-slashs **littéraux** : c'est la chaîne brute, précieuse
  pour les chemins Windows et les expressions régulières.
- Pour écrire un anti-slash dans une chaîne normale, on écrit `\\`.

## 03 - Les nombres

À l'issue de ce chapitre, vous serez capable de :

- **Écrire** un entier positif ou négatif, et **utiliser** les `_` comme séparateurs de lisibilité.
- **Écrire** un nombre décimal (*flottant*) avec un point.
- **Distinguer** `int` et `float`, et savoir laquelle des deux écritures votre programme a retenue.

### Points clés

- Deux types pour les nombres : **`int`** pour les entiers, **`float`** pour les
  décimaux.
- La taille d'un `int` en Python dépend de la **mémoire disponible**, pas d'une
  limite de 32 ou 64 bits.
- Les **underscores** `_` dans un nombre sont ignorés : ils servent uniquement à
  l'œil.
- Un flottant s'écrit avec un **point** ; `-23.0` est un `float`, `-23` est un `int`.
- Un `float` est une approximation binaire : on ne le compare pas à l'égalité stricte.

## 04 - Les booléens

À l'issue de ce chapitre, vous serez capable de :

- **Écrire** les deux seules valeurs booléennes de Python.
- **Expliquer** pourquoi `bool` est une sous-classe de `int` et ce que ça implique.
- **Utiliser** la fonction `bool()` pour déterminer la « véracité » d'une valeur.
- **Retenir** quelles valeurs sont considérées fausses dans chaque type.

### Points clés

- Un booléen vaut `True` ou `False`, **avec une majuscule** ; ce sont des mots réservés.
- `bool` est une **sous-classe de `int`** : `True` vaut `1`, `False` vaut `0`.
- Le transtypage implicite autorise `True + 3`, qui donne `4`.
- `bool(valeur)` répond vrai ou faux : **le vide et le zéro sont faux**, tout le
  reste est vrai.
- `bool([0])` est `True` : c'est le **contenant** qui est jugé, pas le contenu.

## 05 - Les variables, notions plus avancées

À l'issue de ce chapitre, vous serez capable de :

- **Lire** la valeur renvoyée par la fonction `id()` et dire ce qu'elle représente.
- **Prévoir** si deux variables partagent le même objet, avant et après réaffectation.
- **Écrire** une affectation multiple et une affectation parallèle.
- **Échanger** les valeurs de deux variables sans variable temporaire.
- **Repérer** les écritures compactes illisibles et les éviter.

### Points clés

- `id()` renvoie un **identifiant d'objet**, pas une adresse mémoire ; deux `id()`
  égaux signifient deux noms sur **un même objet**.
- `b = a` **ne copie pas** : il ajoute une étiquette. `a = ...` **réaffecte** : il
  déplace l'étiquette.
- Affectation **multiple** : `a = b = c = 0`. Affectation **parallèle** :
  `a, b = 2, 3`.
- L'échange `a, b = b, a` ne demande aucune variable temporaire.
- Une affectation parallèle à rallonge est une **dette de lisibilité** : on la
  découpe.

## 06 - Les constructeurs de types

À l'issue de ce chapitre, vous serez capable de :

- **Dire** ce que fait Python quand il rencontre une valeur littérale.
- **Écrire** une instanciation explicite avec le constructeur d'un type.
- **Converter** une valeur d'un type à un autre avec `str()`, `int()`, `float()`, `bool()`.
- **Prévoir** qu'une conversion peut échouer, et lire le message d'erreur.
- **Consulter** le type d'une valeur avec `type()`.

### Points clés

- Chaque type Python est une **classe** ; une valeur littérale instancie un objet.
- `12` et `int(12)` sont équivalents ; on écrit `12`, plus lisible.
- Les noms de types servent aussi de **fonctions de conversion** : `str()`, `int()`,
  `float()`, `bool()`.
- Une conversion impossible lève une **erreur explicite** — `int("Python")` — qu'il
  faut lire, pas redouter.
- `type(valeur)` est le réflexe de contrôle : dans le doute, affichez le type.

## 07 - Intéragir avec l'utilisateur

À l'issue de ce chapitre, vous serez capable de :

- **Récupérer** une saisie clavier dans une variable avec `input()`.
- **Afficher** une invite explicite avant la saisie.
- **Convertir** une saisie vers le type réellement nécessaire.
- **Expliquer** pourquoi une saisie numérique doit être convertie avant calcul.

### Points clés

- `input()` **lit une ligne du terminal** et rend son contenu ; le texte en argument
  sert d'invite.
- Le retour d'`input()` est **toujours une chaîne**, même pour `42`.
- Une conversion explicite — `int()`, `float()` — précède tout calcul sur une saisie.
- La forme courante est emboîtée : `int(input("... : "))`.
- Sans conversion, une saisie non numérique fait échouer le programme : c'est le
  comportement attendu à ce stade, et le chapitre 11 permettra de s'en prémunir.

## 08 - Les méthodes de chaînes de caractères

À l'issue de ce chapitre, vous serez capable de :

- **Transformer** la casse d'une chaîne avec `upper()`, `lower()`, `capitalize()`, `title()`.
- **Remplacer** et **nettoyer** une chaîne avec `replace()`, `strip()`, `rstrip()`, `lstrip()`.
- **Découper** une chaîne avec `split()` et **reconstruire** une chaîne avec `join()`.
- **Contrôler** le contenu d'une chaîne avec `islower()`, `isupper()`, `isdigit()`, `startswith()`, `endswith()`.
- **Chercher** et **compter** des occurrences avec `find()`, `rfind()`, `index()`, `count()`.
- **Consulter** l'aide en ligne d'une méthode avec `help()`.

### Points clés

- Les méthodes de chaîne s'écrivent `chaine.methode()` et **renvoient une nouvelle
  chaîne** : l'originale n'est jamais modifiée.
- Casse : `upper()`, `lower()`, `capitalize()`, `title()`.
- Nettoyage : `replace()`, `strip()`, `lstrip()`, `rstrip()`.
- Découpage : `split()` chaîne → liste ; `join()` liste de chaînes → chaîne.
- Contrôle : `islower()`, `isupper()`, `isdigit()`, `startswith()`, `endswith()`.
- Recherche et comptage : `count()`, `find()` / `rfind()` (renvoient `-1`), `index()`
  (lève une erreur).
- Presque toutes **respectent la casse** : c'est la source n° 1 des « ça marche pas ».
- `help('str.nom_de_methode')` répond plus vite et mieux qu'un moteur de recherche.

## 09 - Les opérateurs mathématiques

À l'issue de ce chapitre, vous serez capable de :

- **Calculer** avec les sept opérateurs arithmétiques, y compris modulo et division entière.
- **Appeler** une fonction d'une bibliothèque standard comme `math`.
- **Mettre à jour** une variable avec les assignations composées (`+=`, `*=`…).
- **Comparer** deux valeurs et **tester** l'appartenance d'un élément à une collection.

### Points clés

- Sept opérateurs arithmétiques : `+` `-` `/` `*` `%` `//` `**` — dont deux posent des questions différentes d'une simple division.
- Une bibliothèque standard comme `math` s'importe puis s'appelle avec un point : `math.sqrt()`.
- Les assignations composées (`+=`, `-=`, `*=`, `/=`, `%=`) mettent une variable à jour à partir d'elle-même ; `x++` n'existe pas en Python.
- Comparer s'écrit `==`, assigner s'écrit `=`, et `is` ne compare pas la valeur mais l'objet.
- `in` / `not in` testent l'appartenance d'un élément à une chaîne ou à une collection.

## 10 - Formatter les chaînes de caractères

À l'issue de ce chapitre, vous serez capable de :

- **Injecter** une variable, et même une expression, dans une chaîne avec une f-string.
- **Réutiliser** une chaîne préparée grâce à la méthode `format()`.
- **Formater** une valeur : combler avec des zéros, écrire une date, tronquer.
- **Reconnaître** les écritures plus anciennes (`%` et `+`) et dire quand elles restent utiles.
> 📌 Ce chapitre est présenté dans l'**ordre décroissant d'utilisation** : on
> commence par ce que vous écrirez tout le temps, et on finit par ce que vous
> croiserez dans du code ancien.

### Points clés

- La f-string (`f"...{variable}..."`) est la méthode à privilégier depuis Python 3.7 : elle accepte des expressions et n'exige aucune conversion manuelle.
- `format()` sert quand le **modèle existe avant les valeurs** : on prépare la chaîne, on la remplit plus tard.
- Un formatage s'écrit après un deux-points : `:04d` pour combler, `:%d/%m/%Y` pour une date, `:.35` pour tronquer.
- `%` et `+` restent à reconnaître : la première est héritée du C, la seconde oblige à convertir chaque valeur avec `str()`.
- Une chaîne est immuable : `capitalize()` et les options de formatage produisent une **nouvelle** chaîne.

## 11 - Les structures conditionnelles

À l'issue de ce chapitre, vous serez capable de :

- **Écrire** une branche `if`, `elif`, `else` et **prévoir** laquelle sera exécutée.
- **Respecter** le rôle de l'indentation, qui délimite les blocs en Python.
- **Composer** des tests complexes avec `and`, `or`, `^` et `not`.
- **Utiliser** le `match case`, y compris avec des motifs et des conditions gardes.

### Points clés

- Une condition ne peut exécuter qu'une seule branche, et les branches sont testées **dans l'ordre** : la plus restrictive passe en premier.
- L'indentation remplace les accolades : sans décalage, il n'y a pas de bloc (`IndentationError`).
- `and`, `or`, `^`, `not` composent les tests ; `or` reste vrai quand les deux le sont, `^` exige qu'un seul le soit.
- Le `match case` compare des **motifs** (une forme, une longueur), et ses gardes `if` doivent précéder le cas général.
- `break` n'est pas nécessaire entre deux `case` : on ne « tombe » jamais du cas précédent dans le suivant.

## 12 - Les modules standards de Python

À l'issue de ce chapitre, vous serez capable de :

- **Définir** ce qu'est un module et d'où viennent les fonctions déjà disponibles.
- **Importer** un module de plusieurs façons et **choisir** la bonne.
- **Manipuler** l'arborescence et les fichiers avec `os` puis `pathlib`.
- **Explorer** un module inconnu avec `dir()`, et **créer** son propre module.

### Points clés

- Un module est un fichier Python contenant des fonctions ; la bibliothèque standard est installée avec Python, rien à télécharger.
- `import random as rd` renomme, `from random import randint` isole une fonction — et expose à l'écraser par une variable du même nom. La forme explicite `random.randint()` reste la bonne pratique.
- `pathlib.Path` remplace avantageusement `os.path` : un chemin est un objet, pas une chaîne, et `/` construit les chemins sur tous les systèmes.
- `dir()` liste ce qu'un module contient, `help()` documente une fonction précise.
- Un simple `.py` devient un module importable — à condition de ne pas lui donner le nom d'un module standard.

## 13 - Les objets muables et immuables

À l'issue de ce chapitre, vous serez capable de :

- **Classer** les types que vous connaissez en objets muables et immuables.
- **Prévoir** si une méthode modifie l'objet ou en retourne un nouveau.
- **Écrire** la ligne d'affectation qu'exige une méthode appliquée à un objet immuable.
- **Expliquer** une valeur « inchangée » qui surprend dans un débogage.

### Points clés

- Muables : listes, dictionnaires, sets — modifiés **en mémoire**, visibles partout où l'objet circule.
- Immuables : chaînes, nombres, tuples — l'original reste intact, le résultat **se récupère** dans une variable.
- Une méthode appelée sans affectation sur un objet immuable n'est pas perdue : elle est exécutée, puis son résultat est jeté.
- Réaffecter la même variable (`x = x.upper()`) est équivalent à créer `nouvelle_x` : c'est une question de lisibilité, pas de fonctionnement.
- En cas de doute sur une méthode, on affiche l'objet après l'appel : la muabilité se vérifie en deux lignes.

## 14 - Les listes

À l'issue de ce chapitre, vous serez capable de :

- **Déclarer** une liste et **accéder** à un élément par son index, y compris négatif.
- **Ajouter** et **retirer** des éléments avec `append()`, `extend()`, `insert()`, `remove()`, `pop()`.
- **Découper** une liste avec une slice, bornes omises et pas compris.
- **Exploiter** une liste avec `len()`, `index()`, `count()`, `sort()`, `filter()` et une `range`.

### Points clés

- Une liste est **ordonnée** (index de `0` au dernier) et **muable** : les méthodes la modifient en place.
- Ajouter : `append()` en fin, `extend()` plusieurs d'un coup, `insert(index, valeur)` à une position précise.
- Retirer : `remove(valeur)` sur la première occurrence trouvée, `pop(index)` par position — et `pop()` retourne ce qu'il retire.
- Une slice est `début inclus, fin exclue` ; les bornes peuvent être omises, négatives, et un troisième index donne le pas (`[::-1]` retourne).
- `sort()` trie sur place et retourne `None` ; `sorted()` retourne une nouvelle liste.
- `range()` et les slices partagent la même convention de borne exclue, et `range()` s'affiche avec `list()`.

## 15 - Les tuples

À l'issue de ce chapitre, vous serez capable de :

- **Déclarer** un tuple et **dire** ce qui le distingue d'une liste.
- **Convertir** une liste en tuple et un tuple en liste.
- **Distinguer** le tuple, immuable, des objets muables qu'il contient.
- **Choisir** entre liste et tuple selon la taille de la collection et les opérations prévues.

### Points clés

- Un tuple est une collection ordonnée **immuable** : ni ajout, ni retrait, ni remplacement d'élément.
- `list()` et `tuple()` convertissent dans un sens comme dans l'autre ; c'est la façon propre de faire évoluer un tuple.
- L'immuabilité porte sur les **références** du tuple : une liste qu'il contient reste modifiable.
- Moins de méthodes, mais de meilleures performances : le tuple est le choix par défaut quand la taille est connue.
- `TypeError: 'tuple' object does not support item assignment` = on a essayé d'écrire dans un tuple.

## 16 - Les boucles

À l'issue de ce chapitre, vous serez capable de :

- **Parcourir** une collection, une chaîne ou un `range` avec `for`, et retrouver les index avec `enumerate()`.
- **Répéter** une action avec `while` et **garantir** la condition de sortie.
- **Interrompre** une itération avec `continue` ou une boucle avec `break`, et comprendre le `else` d'une boucle.
- **Reconnaître** une compréhension de liste et utiliser `any()` / `all()` dans une condition.

### Points clés

- `for` parcourt une collection (liste, chaîne, tuple, `range`) sans compteur ; `while` répète tant qu'une condition tient.
- `enumerate()` donne l'index et la valeur dans le même tour — c'est la bonne réponse à « j'ai besoin de la position ».
- Une boucle `while` doit **modifier** ce que teste sa condition, sinon elle ne s'arrête jamais.
- `continue` saute la fin du tour en cours, `break` quitte la boucle ; le `else` d'une boucle s'exécute si aucun `break` n'a eu lieu.
- Une compréhension de liste fabrique une **nouvelle** liste ; compacte n'est pas synonyme de lisible.
- `any()` = au moins un vrai, `all()` = tous vrais ; les deux se marient très bien aux compréhensions.

## 17 - Les dictionnaires

À l'issue de ce chapitre, vous serez capable de :

- **Décrire** ce qu'est un dictionnaire Python et ce que l'on y associe.
- **Consulter** une valeur avec `dict[clé]` ou avec `dict.get()`, et dire lequel employer quand la clé peut manquer.
- **Modifier**, **ajouter** et **supprimer** une clé.
- **Parcourir** un dictionnaire en clés, en valeurs ou en paires `(clé, valeur)`.
- **Trier** les éléments d'un dictionnaire d'après leurs valeurs.

### Points clés

- Un dictionnaire associe des **clés uniques** à des valeurs ; il est ordonné et muable.
- `dict[clé]` soulève une erreur si la clé manque, `dict.get(clé)` renvoie `None` (ou la valeur de secours passée en second paramètre) : `get()` protège les boucles sur des données irrégulières.
- Affecter `mon_dict[clé] = valeur` **modifie** une clé existante ou en **crée** une nouvelle ; `del mon_dict[clé]` la supprime.
- Une boucle `for` parcourt les **clés** par défaut ; `keys()`, `values()` et `items()` donnent les trois autres lectures, et `items()` permet de séparer clé et valeur en deux variables.
- On trie un dictionnaire en triant la liste de tuples rendue par `items()`, puis en reconvertissant le résultat avec `dict()`.

## 18 - Les sets

À l'issue de ce chapitre, vous serez capable de :

- **Décrire** un set et les deux propriétés qui le distinguent d'une liste.
- **Convertir** une collection en set pour éliminer ses doublons.
- **Comparer** deux sets avec `difference()`, `intersection()` et `union()`.

### Points clés

- Un set est **non ordonné** et **refuse les doublons** : c'est l'outil tout désigné pour purger une collection de ses répétitions.
- `set(ma_liste)` convertit une liste en set et élimine les doublons d'un coup.
- Les collections (listes, dictionnaires, autres sets) ne peuvent pas être membres d'un set : seules les données primitives y entrent.
- `difference()`, `intersection()` et `union()` comparent des sets entre eux et retournent un nouveau set.
- L'ordre d'affichage d'un set n'étant pas garanti, on ne s'appuie jamais dessus pour relire un résultat.

## 19 - Les fonctions

À l'issue de ce chapitre, vous serez capable de :

- **Distinguer** la définition d'une fonction et son appel.
- **Utiliser** `return` et dire ce que retourne une fonction qui n'en contient pas.
- **Déclarer** des paramètres obligatoires et des paramètres par défaut, dans le bon ordre.
- **Expliquer** ce que l'espace local d'une fonction voit de l'espace global, et l'inverse.
- **Écrire** une fonction récursive à partir d'un exemple.

### Points clés

- Une fonction se **définit** avant d'être **appelée** ; l'interpréteur lit le script de haut en bas.
- `return` renvoie une valeur **et sort** de la fonction : le code placé après n'est jamais exécuté.
- Sans `return`, une fonction retourne quand même quelque chose : `None`.
- Les paramètres par défaut se déclarent **après** les paramètres obligatoires.
- L'espace local voit l'espace global, l'inverse est faux — mais un objet muable de l'espace global reste modifiable depuis la fonction.
- Une fonction récursive s'appelle elle-même et a besoin d'un cas d'arrêt, sinon elle tourne jusqu'à l'épuisement.

## 20 - Les arguments flexibles

À l'issue de ce chapitre, vous serez capable de :

- **Collecter** un nombre variable d'arguments positionnels avec `*args`.
- **Collecter** un nombre variable d'arguments par mot-clé avec `**kwargs`.
- **Combiner** les deux dans une même signature, dans le bon ordre.
- **Reconnaître** les situations où cette souplesse est utile.

### Points clés

- `*args` rassemble les arguments positionnels supplémentaires dans un **tuple** ; `**kwargs` rassemble les arguments par mot-clé dans un **dictionnaire**.
- Dans une signature, l'ordre est figé : arguments normaux, puis `*args`, puis `**kwargs`.
- Les deux peuvent rester vides : rien n'oblige l'appelant à fournir quelque chose.
- `**kwargs` se parcourt avec `.items()`, comme n'importe quel dictionnaire.
- Cette souplesse sert aux wrappers, aux fonctions de log et aux fonctions utilitaires — pas à masquer une signature mal pensée.

## 21 - Les annotations de type

À l'issue de ce chapitre, vous serez capable de :

- **Expliquer** ce qu'une annotation de type change — et ce qu'elle ne change pas — à l'exécution d'un programme.
- **Annoter** une variable, un paramètre et une valeur de retour.
- **Annoncer** plusieurs types possibles pour une même valeur.
- **Annoter** des collections et des objets de classe.

### Points clés

- Une annotation de type est **facultative et sans effet à l'exécution** : elle documente et arme les outils, elle ne corrige rien par elle-même.
- Elle se place sur les variables (`x: int = 4`), les paramètres (`a: int`) et la valeur de retour (`-> int`).
- Depuis Python 3.10, `int | str` annonce « l'un ou l'autre », sans passer par `Union` ; on peut donner un nom à ce couple (`Nombre = int | float`).
- Une collection annotée indique aussi son contenu : `List[int]`, `Tuple[float, float]`, `Dict[str, str]` — ou leurs équivalents en minuscules `list[int]`, `tuple[...]`, `dict[...]`.
- `Optional[str]` annonce « une chaîne, ou `None` » ; `-> None` annonce une fonction qui ne retourne rien d'exploitable.

## 22 - Les différentes documentations

À l'issue de ce chapitre, vous serez capable de :

- **Distinguer** un commentaire d'une docstring, et dire qui lit chacun d'eux.
- **Écrire** une docstring de fonction exploitable par une génération automatique de documentation.
- **Placer** la documentation d'un module, d'une classe et d'une variable au bon endroit.
- **Reconnaître** une structure de fichier documentée dans un projet professionnel.

### Points clés

- Un commentaire s'adresse à qui **lit le code** ; il ne participe pas à la documentation générée automatiquement.
- Une docstring est une **chaîne placée dans le code source** — en tête de module, sous la signature d'une fonction, sous l'en-tête d'une classe — et elle sert à la documentation automatique.
- Une docstring de fonction complète annonce les `Args`, le `Returns` et les `Raises`.
- Une variable peu évidente se documente d'un commentaire en fin de ligne, à côté de son annotation de type.
- Les annotations de type documentent sans être de la documentation explicite : elles indiquent le type attendu, pas l'intention.
- Un gabarit de fichier (nom du projet, auteur, date, zones d'imports et de variables) se remplit à la création du fichier.

## 23 - Les modules

À l'issue de ce chapitre, vous serez capable de :

- **Décrire** ce qu'est un module et ce qu'il contient.
- **Distinguer** les modules intégrés des modules personnalisés.
- **Importer** un module entier, sous un alias, ou seulement l'élément dont on a besoin.
- **Installer**, **lister** et **désinstaller** un package avec `pip`.
- **Employer** trois modules intégrés : `math`, `random` et `re`.
- **Écrire** un module de calcul documenté et annoté, puis l'importer dans un autre fichier.

### Points clés

- Un module est un **fichier** de déclarations et de définitions (fonctions, classes, variables, instructions), réutilisables dans d'autres programmes Python.
- Deux origines : les modules **intégrés**, disponibles par défaut, et les modules **personnalisés**, que vous écrivez pour découper votre propre code.
- `import math` amène le module et impose le préfixe `math.` ; `import math as m` change ce préfixe en `m.` ; `from math import sqrt` amène la fonction seule, sans préfixe.
- `dir(math)` liste les éléments d'un module : c'est le réflexe à avoir quand on découvre un module inconnu.
- `pip install`, `pip list` et `pip uninstall` sont les trois commandes de gestion des packages, qui proviennent du PyPI (Python Package Index).
- `math`, `random` et `re` sont trois modules intégrés : calcul, aléatoire, expressions régulières.

## 24 - Les environnements virtuels

À l'issue de ce chapitre, vous serez capable de :

- **Décrire** ce qu'est un environnement virtuel et ce qu'il contient.
- **Créer** un environnement virtuel, avec ou sans version de Python précisée.
- **Activer** et **désactiver** un environnement selon le système d'exploitation.
- **Vérifier** que l'on travaille bien avec l'interpréteur de cet environnement.
- **Installer** des packages dans l'environnement, et constater qu'ils n'existent pas en dehors.

### Points clés

- Un environnement virtuel est un Python **indépendant** de celui du système, avec ses propres bibliothèques, choisies selon le projet.
- `py -3.11 -m venv env` crée l'environnement ; la version est optionnelle, le nom peut être un chemin complet.
- On l'active avec `env/Scripts/activate` sous Windows, `source env/bin/activate` sous Linux et macOS ; `deactivate` le quitte.
- `sys.executable`, ou `which python`, disent quel interpréteur répond — donc si vous êtes bien dans l'environnement.
- Sous Windows, un terminal qui refuse le script d'activation se débloque avec `Set-ExecutionPolicy Unrestricted -Scope CurrentUser -Force`.
