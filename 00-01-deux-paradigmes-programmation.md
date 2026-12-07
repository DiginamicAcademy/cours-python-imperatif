[Sommaire](Readme.md) · [Chapitre suivant →](00-02-introduction-a-python.md)

# 00.1 - Deux paradigmes : impératif et objet

## Objectifs

Ce cours enseigne la programmation impérative en Python. Et pourtant, il est
question d'« objet » dès la première page. Pourquoi ? Parce qu'en Python, tout
— ou presque — est objet. Pas de panique : on pose ici seulement les mots,
les concepts reviendront pas à pas.

À l'issue de ce chapitre, vous serez capable de :

- **Définir** la programmation impérative et ce qu'on entend par « état d'un programme ».
- **Opposer** programmation impérative et programmation déclarative.
- **Expliquer** ce qu'est un objet et ce qu'il apporte par rapport à une simple suite d'instructions.
- **Justifier** pourquoi un cours de Python « impératif » parle quand même d'objets.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## I. La programmation impérative

### A. Décrire des étapes

La **programmation impérative** est un paradigme de programmation qui utilise des
instructions pour modifier l'**état** d'un programme. Le programmeur décrit
explicitement les étapes que l'ordinateur doit suivre pour obtenir le résultat
souhaité : il écrit une séquence de commandes que la machine exécute dans l'ordre.

On fait souvent la comparaison avec une **recette de cuisine** : pour fabriquer une
pizza, on écrit toutes les étapes, dans l'ordre, du préchauffage du four à la
sortie du four. L'ordinateur est un cuisinier très obéissant et très littéral :
il fait exactement ce qui est écrit, dans l'ordre où c'est écrit.

C'est le paradigme de ce cours. Vous allez écrire des instructions, les unes après
les autres, et observer l'état du programme changer à chaque ligne.

### B. Ce à quoi elle s'oppose

La programmation impérative s'oppose à la **programmation déclarative**, dans
laquelle le programmeur spécifie **quel** résultat il veut, et laisse la machine
déterminer **comment** y parvenir.

Toujours la métaphore de la pizza : en déclaratif, vous appelez une pizzeria et
vous déclarez que vous souhaitez une 4 fromages. Vous n'avez pas dit comment la
faire ; vous avez dit ce que vous vouliez obtenir.

Les deux approches coexistent et se complètent. En SQL (le langage des bases de
données), on déclare ce qu'on veut récupérer ; en Python, on écrit le comment.
Retenez simplement cette distinction : **impératif = les étapes, déclaratif = le
résultat attendu**.

---

## II. La programmation orientée objet

### A. Une autre manière d'organiser le code

La **programmation orientée objet** — **POO** — correspond à une autre manière
d'imaginer, de construire et d'organiser son code. Elle repose sur le concept
d'**objets** : des entités qui possèdent leurs propres variables et leurs propres
fonctions.

Ses objectifs principaux : rendre le code plus clair, mieux structuré, plus
modulable, plus facile à maintenir et à déboguer. Quand un programme grossit, une
simple suite d'instructions devient difficile à suivre ; l'objet est une manière de
ranger le code en boîtes cohérentes.

C'est un passage obligé dans de nombreux langages, et un sujet réputé ardu quand
on le rencontre pour la première fois. Il est normal de ne pas tout comprendre
d'un coup : suivez ce cours à votre rythme, une bonne partie de ce qui vous
échappe ici s'éclairera en écrivant du code. Les concepts objet sont repris en
détail dans le cours consacré à la programmation orientée objet.

### B. Un objet, dans la vie réelle puis en code

Dans la vie réelle, un objet possède des caractéristiques et permet de réaliser
des actions. Un crayon a une taille, une couleur, une forme ; il sert à écrire ou
à dessiner.

Le concept informatique s'inspire directement de cette définition :

- les **caractéristiques** deviennent des variables portées par l'objet (on les
  appelle des attributs) ;
- les **actions** deviennent des fonctions portées par l'objet (on les appelle des
  méthodes) ;
- l'ensemble forme un **bloc de code cohérent**.

Comme les objets de la vie courante, les objets informatiques peuvent être très
simples ou très complexes.

### C. Python, langage orienté objet

Python est un langage résolument orienté objet : le langage tout entier est
construit autour de la notion d'objet. En pratique, quasiment tout en Python est
un objet, et vous allez manipuler des objets dès le premier chapitre.

Une chaîne de caractères, un nombre, une liste sont des objets : ils possèdent
des caractéristiques et savent faire des choses. C'est exactement ce que vous
utiliserez en appelant des méthodes sur des chaînes de caractères plus loin dans
ce cours. Pas besoin de savoir *construire* un objet pour commencer : il faut
surtout accepter que **votre variable est un objet**.

---

## III. Les standards de code

Écrire du code qui fonctionne ne suffit pas : il faut écrire du code que quelqu'un
d'autre — ou vous dans six mois — peut lire.

La référence en la matière est la **PEP 8** (**Python Enhancement Proposal** n° 8,
le document qui fixe les conventions d'écriture du code Python) :
<https://peps.python.org/pep-0008/>. Vous n'avez pas à la mémoriser. Gardez
seulement l'idée qu'il existe une manière attendue d'écrire du Python, et que les
outils de l'écosystème la vérifient pour vous.

---

## Points clés

- **Impératif = les étapes.** On décrit une séquence d'instructions qui modifie
  l'état du programme, dans l'ordre.
- **Déclaratif = le résultat.** On dit ce qu'on veut obtenir, la machine choisit
  comment.
- Un **objet** rassemble des variables (caractéristiques) et des fonctions
  (actions) dans un même bloc cohérent.
- En Python, **tout est objet** : on manipule des objets dès la première variable.
- Il existe une manière attendue d'écrire du Python : la **PEP 8**.

---

[Sommaire](Readme.md) · [Chapitre suivant →](00-02-introduction-a-python.md)
