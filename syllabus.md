# Syllabus du module Python impératif : les fondamentaux

## 1. Fiche signalétique

| Rubrique | Valeur |
| --- | --- |
| Intitulé | Python impératif : les fondamentaux |
| Titre RNCP visé | TP - Concepteur développeur d'applications (RNCP37873), niveau 6 |
| Certificateur | Ministère du Travail et des Solidarités |
| Fiche France Compétences | [https://www.francecompetences.fr/recherche/rncp/37873/](https://www.francecompetences.fr/recherche/rncp/37873/) |
| Bloc travaillé | RNCP37873BC01, Développer une application sécurisée |
| Bloc optionnel déclaré | Aucun |
| Durée | 2 jours, soit 14 heures |
| Mode de déroulement | Présentiel, distanciel ou mixte |
| Encadrement | Formateur ou formatrice |
| Version du cours | v1.0.12 |
| Mise à jour | 16 décembre 2026 |

## 2. Public visé

Personnes en formation ou en apprentissage qui préparent le titre professionnel **TP - Concepteur développeur d'applications (RNCP37873)**, niveau 6, délivré par le ministère du Travail et des Solidarités.

Le module contribue au bloc **RNCP37873BC01, Développer une application sécurisée**. Il s'adresse à des débutants complets et ne suppose aucune expérience préalable du développement.

## 3. Prérequis

- **Aucun prérequis en programmation.** Ni algorithme, ni autre langage, ni mathématiques au-delà du collège.
- **Python 3.11 ou plus récent.** C'est le minimum que demande le TP de fin de cours (dictionnaires ordonnés, annotations `X | Y`) ; le chapitre 00.3, Installation du poste de travail, installe la bonne version.
- **VS Code recommandé**, parce que les captures d'écran du cours le montrent ; n'importe quel éditeur de texte convient.
- **Droits d'installation de logiciels** sur la machine, et un accès réseau pour le TP (`pip install quote certifi`). À défaut de réseau, un repli hors-ligne est fourni dans le cours.

## 4. Objectifs pédagogiques et contribution au titre RNCP

### Objectifs pédagogiques

À l'issue de ce module, la personne formée est capable de :

- **O1. Écrire** des scripts Python qui lisent des valeurs, les transforment et les affichent correctement.
- **O2. Choisir** le type qui convient à une donnée : chaîne, nombre, booléen, liste, tuple, dictionnaire, set.
- **O3. Expliquer** ce que devient une variable quand on la passe à une fonction, selon qu'elle est muable ou immuable.
- **O4. Formater** du texte avec les méthodes de chaînes et les littéraux de formatage (`f-strings`).
- **O5. Traduire** un énoncé en conditions et en boucles, en évitant les pièges classiques (`break`, `continue`, boucle qui ne s'arrête jamais).
- **O6. Découper** un programme en fonctions lisibles, avec arguments par défaut, `*args`, `**kwargs` et annotations de type.
- **O7. Mobiliser** les modules standards, lire une documentation et installer un paquet tiers dans un environnement virtuel.
- **O8. Mener** seul une analyse de données de l'ingestion au résultat affiché.

### Contribution au titre RNCP37873

Le module travaille les compétences suivantes du bloc **RNCP37873BC01, Développer une application sécurisée** :

- **Installer et configurer son environnement de travail en fonction du projet** : installation de Python et de VS Code, vérification de l'interpréteur, création et activation d'un environnement virtuel par projet, installation de paquets isolés.
- **Développer des composants métier** : écriture de fonctions paramétrées, documentées et annotées, regroupées en modules, puis mobilisées dans un traitement de données de bout en bout.

Ce sont les deux compétences de ce bloc que le module travaille ; les deux autres compétences du bloc ne sont pas abordées ici.

## 5. Programme

Le parcours est organisé sur deux journées de 7 heures, de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30. Les durées des chapitres reprennent le calibrage du cours ; les extensions facultatives retenues sont intégrées au minutage et peuvent être abandonnées si le temps manque. Les chapitres 17, 18 et 20 sont eux-mêmes signalés facultatifs dans le cours : le minutage les prévoit, ils peuvent être sautés sans casser la suite.

### Journée 1 : les briques du langage

| Horaire | Contenu | Durée |
| --- | --- | --- |
| 9h00 à 9h15 | Accueil et vérification des postes de travail | 15 min |
| 9h15 à 9h30 | 00.1, Deux paradigmes : impératif et objet | 15 min |
| 9h30 à 9h40 | 00.2, Introduction à Python | 10 min |
| 9h40 à 10h10 | 00.3, Installation du poste de travail | 30 min |
| 10h10 à 10h30 | 01, Les variables | 20 min |
| 10h30 à 10h45 | 02, Les chaînes de caractères | 15 min |
| 10h45 à 10h55 | 03, Les nombres | 10 min |
| 10h55 à 11h05 | 04, Les booléens | 10 min |
| 11h05 à 11h30 | 05, Les affectations multiples et parallèles | 25 min |
| 11h30 à 11h45 | 06, Les constructeurs de types | 15 min |
| 11h45 à 11h55 | 07, Interagir avec l'utilisateur | 10 min |
| 11h55 à 12h30 | 08, Les méthodes de chaînes de caractères | 35 min |
| 12h30 à 13h30 | Pause déjeuner | 1 h |
| 13h30 à 14h00 | 09, Les opérateurs mathématiques | 30 min |
| 14h00 à 14h30 | 10, Formatter les chaînes de caractères | 30 min |
| 14h30 à 15h10 | 11, Les structures conditionnelles | 40 min |
| 15h10 à 15h40 | 12, Les modules standards de Python | 30 min |
| 15h40 à 15h55 | 13, Les objets muables et immuables | 15 min |
| 15h55 à 16h15 | Extensions facultatives des chapitres 11 et 12 | 20 min |
| 16h15 à 16h45 | Pause et échanges | 30 min |
| 16h45 à 17h00 | Synthèse de la journée | 15 min |

### Journée 2 : collections, fonctions et environnement

| Horaire | Contenu | Durée |
| --- | --- | --- |
| 9h00 à 9h10 | Accueil | 10 min |
| 9h10 à 9h55 | 14, Les listes | 45 min |
| 9h55 à 10h50 | 15, Les boucles | 55 min |
| 10h50 à 10h58 | Extension facultative du chapitre 15 | 8 min |
| 10h58 à 11h33 | 16, Les dictionnaires | 35 min |
| 11h33 à 11h53 | 17, Les tuples (facultatif) | 20 min |
| 11h53 à 11h59 | Extension facultative du chapitre 17 | 6 min |
| 11h59 à 12h14 | 18, Les sets (facultatif) | 15 min |
| 12h14 à 12h30 | Présentation du TP et des modalités de rendu | 16 min |
| 12h30 à 13h30 | Pause déjeuner | 1 h |
| 13h30 à 14h15 | 19, Les fonctions | 45 min |
| 14h15 à 14h40 | 20, Les arguments flexibles (facultatif) | 25 min |
| 14h40 à 15h00 | 21, Les annotations de type | 20 min |
| 15h00 à 15h20 | 22, Les différentes documentations | 20 min |
| 15h20 à 16h05 | 23, Les modules | 45 min |
| 16h05 à 16h35 | 24, Les environnements virtuels | 30 min |
| 16h35 à 16h55 | QCM évaluatif | 20 min |
| 16h55 à 17h00 | Bilan du module | 5 min |

### Travaux pratiques de fin de cours

| Support | Durée | Modalité |
| --- | --- | --- |
| TP-01, Analyser deux jeux de données | environ 2 h, plus un approfondissement facultatif d'environ 45 min | Travail individuel, hors temps de présence, rendu noté |

Le TP mobilise l'ensemble du programme sur deux jeux de données réels : un corpus de citations littéraires récupéré avec un module tiers, puis les passagers du Titanic lus avec le seul module standard `csv`. Les livrables exigés sont `citations.py` et `titanic.py` ; l'approfondissement facultatif fournit `auteurs.py` et `classement_the.csv`.

## 6. Méthodes pédagogiques

- **Chapitres courts et progressifs.** Chaque chapitre ouvre sur une phrase d'accroche, puis déroule le cours et ses exercices ; les objectifs et les points clés sont regroupés dans le document "Objectifs et points clés", consultable en ligne.
- **Alternance de lecture et de pratique.** Les exercices sont placés dans le chapitre, à l'endroit du cours qui enseigne la notion qu'ils pratiquent ; leur correction se déplie sous l'énoncé, ce qui permet de contrôler immédiatement son travail.
- **Entraînement formatif.** Les exercices de chapitre ne sont pas notés : ils servent à pratiquer la notion avant d'avancer.
- **Progression linéaire.** Chaque chapitre s'appuie sur les acquis du précédent ; les deux journées proposées peuvent être suivies en présentiel, en distanciel ou en mode mixte.
- **Mise en pratique intégratrice.** Le TP final fait passer des exercices isolés à un traitement de données complet, de l'ingestion au résultat affiché.
- **Encadrement.** Un formateur ou une formatrice anime le parcours. Selon le mode retenu, il ou elle intervient sur place ou à distance.

## 7. Moyens

- **Support de cours en ligne**, rédigé en Markdown : chapitres, glossaire, Objectifs et points clés, énoncé du TP et corrigés d'exercices intégrés aux chapitres.
- **Version PDF** du support de cours.
- **Poste de travail** équipé de Python 3.11 ou plus récent, d'un terminal et de VS Code (ou de tout autre éditeur de texte).
- **Jeux de données du TP** : le fichier des passagers du Titanic et le corpus de citations hors-ligne, qui permet de travailler sans réseau.
- **Accès réseau** pour installer le module de citations et ses certificats (`pip install quote certifi`) ; le repli hors-ligne couvre les situations sans accès.
- **Outil d'évaluation en ligne / LMS** pour administrer le QCM.
- **Mode de déroulement** : la formation peut se dérouler en présentiel, en distanciel ou en mode mixte.
- **Formateur ou formatrice** pour animer la formation, sur place ou à distance selon le mode retenu.

## 8. Modalités d'évaluation

Deux instruments sont prévus :

- **QCM évaluatif** : 15 questions à choix unique, 20 minutes, seuil de réussite fixé à 0,7 (11 réponses justes sur 15). Il porte sur les chapitres 01 à 24.
- **TP intégrateur noté** : travail individuel d'environ 2 h, hors temps de présence, complété par un approfondissement facultatif d'environ 45 min. Les livrables exigés sont `citations.py` et `titanic.py` ; l'approfondissement fournit `auteurs.py` et `classement_the.csv`. Une note unique porte sur l'ensemble du TP.

Les exercices des chapitres sont formatifs et ne sont pas notés ; leur correction est fournie sous l'énoncé. Le TP comporte une auto-évaluation sous forme de liste de contrôle, à remplir avant le rendu.

## 9. Accessibilité

Le support repose sur des contenus textuels : chapitres, exercices et corrections se lisent dans le navigateur ou dans la version PDF. Aucun contenu audio ou vidéo n'est nécessaire pour suivre le parcours. Les captures d'écran illustrent des étapes qui sont également décrites dans le texte.

La formation peut se dérouler en présentiel, en distanciel ou en mode mixte. À distance, elle suppose un poste de travail équipé et une connexion réseau ; le repli hors-ligne du TP couvre les situations sans accès.

## 10. Ressources

Le cours public est accessible à l'adresse [https://github.com/DiginamicAcademy/cours-python-imperatif](https://github.com/DiginamicAcademy/cours-python-imperatif), version v1.0.12. Chaque chapitre est résumé ci-dessous avec les objectifs pédagogiques qu'il sert.

### Journée 1

- **00.1, Deux paradigmes : impératif et objet.** Compare la programmation impérative à la programmation déclarative puis à la programmation orientée objet, et explique pourquoi Python traite presque tout comme un objet ; le chapitre présente aussi les standards de code. Portée : O1 et O3, en situant l'approche impérative suivie par le cours et en posant la notion d'objet reprise au chapitre 13.
- **00.2, Introduction à Python.** Explique ce qu'est un langage interprété, cite les atouts de Python, situe ses domaines d'utilisation et annonce le programme des deux journées. Portée : O1, en donnant le cadre du langage et les repères nécessaires avant d'écrire un premier script.
- **00.3, Installation du poste de travail.** Installe Python, Git et VS Code, configure l'éditeur et un espace de notes, exécute un premier script puis le lance en mode débogage avec un point d'arrêt. Portée : O1 et O7, en préparant un environnement de travail capable d'exécuter et de versionner le code, et en posant les bases de l'isolation reprise au chapitre 24.
- **01, Les variables.** Montre comment créer une variable, la réutiliser, la nommer validement et vérifier les mots réservés ; il décrit son cycle de vie et sa nature d'objet. Portée : O1 et O3, en installant l'affectation et la référence d'objet.
- **02, Les chaînes de caractères.** Explique comment délimiter une chaîne, l'écrire sur plusieurs lignes, échapper les caractères spéciaux et neutraliser les anti-slashs avec une chaîne brute. Portée : O1 et O2, en fournissant le type de base du texte.
- **03, Les nombres.** Distingue les entiers des nombres à virgule et signale les limites du calcul flottant. Portée : O1 et O2, en précisant le choix et le comportement des types numériques.
- **04, Les booléens.** Présente les deux valeurs booléennes, leur lien avec les entiers et la conversion d'une valeur en vrai ou faux avec `bool()`. Portée : O2 et O5, en préparant les tests qui commandent les conditions.
- **05, Les affectations multiples et parallèles.** Montre comment affecter la même valeur à plusieurs variables en une ligne, puis comment apparier plusieurs valeurs à plusieurs noms, y compris pour échanger deux variables sans variable temporaire ; il signale les écritures compactes illisibles. Portée : O1 et O2, en outillant l'affectation et en montrant que les valeurs déballées d'un tuple ou d'un dictionnaire gardent leur type.
- **06, Les constructeurs de types.** Montre qu'un type est une classe, comment convertir une valeur d'un type à un autre et comment lire une erreur de conversion. Portée : O2, en donnant les conversions qui permettent de choisir le type adapté.
- **07, Interagir avec l'utilisateur.** Apprend à lire une saisie avec `input()`, dont la signature `input(prompt='') -> str` annonce une invite facultative et un résultat toujours de type chaîne, puis à convertir ce texte vers le type attendu. Portée : O1 et O2, en reliant lecture, conversion et affichage.
- **08, Les méthodes de chaînes de caractères.** Parcourt les méthodes de casse, de remplacement, de découpage, de contrôle, de comptage et de recherche, et montre `help()`. Portée : O4 et O1, en outillant la transformation et l'affichage du texte.
- **09, Les opérateurs mathématiques.** Présente les opérateurs arithmétiques, la bibliothèque `math`, les assignations composées, les comparaisons et l'opérateur `in`. Portée : O1 et O5, en fournissant les calculs et les tests dont les conditions ont besoin.
- **10, Formatter les chaînes de caractères.** Compare les f-strings, `format()`, les options de formatage, l'opérateur `%` et la concaténation avec `+`. Portée : O4, en montrant comment écrire un texte lisible à partir de valeurs.
- **11, Les structures conditionnelles.** Traite `if`, `elif`, `else`, l'indentation, l'opérateur ternaire, les opérateurs logiques et `match case`, motifs et conditions gardes compris. Portée : O5, en apprenant à traduire un énoncé en branches et à éviter les pièges d'ordre.
- **12, Les modules standards de Python.** Montre ce qu'est un module, comment utiliser la bibliothèque standard avec `random`, `os` puis `pathlib`, lister les éléments d'un module avec `dir()` et créer son propre module. Portée : O7, en ouvrant la bibliothèque livrée avec Python.
- **13, Les objets muables et immuables.** Distingue les objets modifiables sur place des objets immuables et tire les conséquences pour le code. Portée : O3, en expliquant ce que devient une valeur quand elle est partagée entre plusieurs noms ou passée à une fonction.

### Journée 2

- **14, Les listes.** Couvre la création d'une liste, l'ajout et le retrait avec `append()`, `extend()`, `insert()`, `remove()` et `pop()`, l'accès par index, les slices avec pas, les fonctions et méthodes `len()`, `index()`, `count()`, `sort()`, `sorted()`, `filter()`, `join()` et `split()`, ainsi que `range()`. Portée : O2, O5 et O8, en fournissant la collection ordonnée et les parcours qui servent aux traitements de données.
- **15, Les boucles.** Présente `for` et `enumerate()`, la clause `else` de `for`, `while`, `continue`, `break`, les compréhensions de listes, `any()` et `all()`. Portée : O5 et O8, en donnant les répétitions et les filtres d'un traitement de données.
- **16, Les dictionnaires.** Montre la création, l'accès avec `dict[clé]` ou `get()`, la modification, l'ajout, la suppression, le parcours par clés, valeurs ou paires, et le tri d'un dictionnaire. Portée : O2 et O8, en introduisant la structure qui range des valeurs derrière des noms.
- **17, Les tuples.** Chapitre facultatif. Définit les tuples, leur conversion avec les listes, leur immuabilité, y compris celle des références qu'ils contiennent, et leur intérêt. Portée : O2 et O3, en montrant une collection non modifiable et les effets de cette contrainte.
- **18, Les sets.** Chapitre facultatif. Définit les sets, l'unicité des valeurs et les opérations entre ensembles avec `difference()`, `intersection()` et `union()`, et utilise `symmetric_difference()` dans la correction de l'exercice. Portée : O2 et O8, en fournissant les comparaisons et les dédoublonnages.
- **19, Les fonctions.** Traite la définition et l'appel, `return`, les paramètres obligatoires et par défaut, les espaces global et local avec `globals()` et `locals()`, les fonctions `lambda`, le passage par référence et la récursivité, avec la recherche dichotomique et le parcours d'arborescence. Portée : O6 et O3, en apprenant à découper un programme et à suivre ce que deviennent les arguments.
- **20, Les arguments flexibles.** Chapitre facultatif. Explique `*args`, `**kwargs`, leur combinaison et leurs usages courants. Portée : O6, en rendant les fonctions adaptables au nombre et à la forme des arguments.
- **21, Les annotations de type.** Montre comment annoter variables, paramètres et retours, y compris l'union de types avec `|` depuis Python 3.10, les collections et les objets de classe. Portée : O6, en documentant la signature des fonctions.
- **22, Les différentes documentations.** Range les commentaires, les docstrings de fonction, de module et de classe, la documentation de variable et la structure de documentation d'un fichier. Portée : O6 et O7, en rendant le code lisible et en apprenant à lire la documentation.
- **23, Les modules.** Détaille l'import, l'alias, l'import ciblé, `dir()`, `pip` pour installer, lister et désinstaller, les modules courants `math`, `random` et `re`, puis la création d'un module de calcul documenté. Portée : O7 et O6, en montant un projet en fichiers réutilisables et en installant un paquet tiers.
- **24, Les environnements virtuels.** Explique `venv`, la création et l'activation d'un environnement, la vérification de l'interpréteur, la désactivation et l'isolation des paquets installés. Portée : O7, en terminant l'installation d'un poste de travail propre à chaque projet.

### Travaux pratiques et documents d'appui

- **TP-01, Analyser deux jeux de données.** Fait analyser deux jeux de données réels : des citations littéraires récupérées par un paquet tiers et les passagers du Titanic lus avec le module `csv` ; un approfondissement facultatif porte sur seize auteurs et l'écriture d'un classement CSV. Portée : O8, en mobilisant O6 pour les fonctions, O7 pour l'installation et les modules, O2 pour les collections, O4 pour l'affichage et O5 pour les conditions.
- **Objectifs et points clés.** Rassemble, chapitre par chapitre, les objectifs d'apprentissage et les points clés, avec un renvoi depuis chaque chapitre. Portée : O1 à O8, en rendant explicite ce que l'apprenant doit savoir faire et retenir à chaque étape.
- **Readme du cours.** Donne le sommaire des chapitres, les prérequis et les objectifs du cours. Portée : O1 à O8, en servant de point d'entrée et de vue d'ensemble.
- **Glossaire et ressources.** Rassemble les sigles, les termes techniques et la documentation officielle, avec un renvoi au chapitre où chaque terme est manipulé. Portée : O7, en fournissant les références pour lire la documentation.
- **Travaux pratiques : mode d'emploi.** Explique comment travailler depuis le dossier du TP, les livrables attendus et l'environnement virtuel conseillé. Portée : O8 et O7, en cadrant le rendu du TP.
- **Repli hors-ligne des citations.** Fournit un corpus de citations et un module de remplacement pour travailler sans réseau. Portée : O7 et O8, en permettant de poursuivre le TP quand l'accès réseau manque.
- **Diaporama du cours.** Réunit les diapositives des deux journées : une ouverture par chapitre, les énoncés et les clés de correction des exercices, une diapositive de clôture et une partie Annexes consacrée aux notions hors programme (interprété et compilé, pile et tas, retrait des accents d'une chaîne). Portée : appui d'animation pour O1 à O8, en projetant les notions et les exercices des deux journées.
- **QCM évaluatif Python impératif.** Propose 15 questions à choix unique sur les chapitres 01 à 24. Portée : évalue O1 à O7, en vérifiant les notions du programme.
- **Corrigé du TP impératif.** Document réservé au formateur ou à la formatrice, il accompagne la correction du TP. Portée : appuie O8, en guidant la correction du TP.

## 11. Mise à jour

Syllabus mis à jour le 16 décembre 2026. Il correspond à la version v1.0.12 du cours. Le référentiel RNCP a été consulté le 16 décembre 2026 : fiche RNCP37873, [https://www.francecompetences.fr/recherche/rncp/37873/](https://www.francecompetences.fr/recherche/rncp/37873/).
