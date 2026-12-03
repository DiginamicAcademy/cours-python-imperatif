# Syllabus — Python impératif — les fondamentaux

## 1. Fiche signalétique

| Rubrique | Valeur |
| --- | --- |
| Intitulé | Python impératif — les fondamentaux |
| Titre RNCP visé | RNCP37873 — Concepteur développeur d'applications |
| Fiche France Compétences | [https://www.francecompetences.fr/recherche/rncp/37873/](https://www.francecompetences.fr/recherche/rncp/37873/) |
| Bloc visé | Aucun bloc optionnel déclaré ; le module contribue au bloc BC01 — Développer une application sécurisée |
| Durée | 2 jours (14 heures) |
| Version du cours | v0.2 |
| Mise à jour | 3 décembre 2026 |

## 2. Public visé

Personnes en formation ou en apprentissage préparant le titre professionnel **Concepteur développeur d'applications (RNCP37873)**.

Le module est le cours de programmation fondateur du parcours : il s'adresse à des débutants complets et ne suppose aucune expérience préalable du développement.

## 3. Prérequis

- **Aucun prérequis en programmation.** Ni algorithme, ni autre langage, ni mathématiques au-delà du collège.
- **Python 3.11 ou plus récent.** C'est le minimum que demande le TP de fin de cours (dictionnaires ordonnés, annotations `X | Y`) ; le chapitre d'installation du poste de travail installe la bonne version.
- **VS Code recommandé**, parce que les captures d'écran du cours le montrent ; n'importe quel éditeur de texte convient.
- **Droits d'installation de logiciels** sur la machine, et un accès réseau pour le TP (`pip install quote certifi`). À défaut de réseau, un repli hors-ligne est fourni dans le dossier `tp/`.

## 4. Objectifs pédagogiques et contribution au titre RNCP

### Objectifs pédagogiques

À l'issue de ce module, la personne formée est capable de :

- **Écrire** des scripts Python qui lisent des valeurs, les transforment et les affichent correctement.
- **Choisir** le type qui convient à une donnée : chaîne, nombre, booléen, liste, tuple, dictionnaire, set.
- **Expliquer** ce que devient une variable quand on la passe à une fonction, selon qu'elle est muable ou immuable.
- **Formater** du texte avec les méthodes de chaînes et les littéraux de formatage (`f-strings`).
- **Traduire** un énoncé en conditions et en boucles, en évitant les pièges classiques (`break`, `continue`, boucle qui ne s'arrête jamais).
- **Découper** un programme en fonctions lisibles, avec arguments par défaut, `*args`, `**kwargs` et annotations de type.
- **Mobiliser** les modules standards, lire une documentation et installer un paquet tiers dans un environnement virtuel.
- **Mener** seul une analyse de données de l'ingestion au résultat affiché.

### Contribution au titre RNCP37873

Le module travaille les compétences suivantes du bloc **BC01 — Développer une application sécurisée** :

- **Installer et configurer l'environnement de travail en fonction du projet** : installation de Python et de VS Code, vérification de l'interpréteur, création et activation d'un environnement virtuel par projet, installation de paquets isolés.
- **Développer des composants métier** : écriture de fonctions paramétrées, documentées et annotées, regroupées en modules, puis mobilisées dans un traitement de données de bout en bout.

Ces compétences sont celles que porte `RNCP.yaml` pour ce cours. Les autres compétences du titre ne sont pas travaillées par ce module.

## 5. Programme

Le parcours proposé répartit le contenu sur deux journées. Les durées sont celles annoncées en tête de chaque chapitre (lecture, atelier et réflexion compris) ; elles n'incluent ni les pauses ni le TP final. Le découpage en deux journées est une proposition de parcours, pas un horaire imposé : le support peut se parcourir à son rythme.

### Journée 1 — des données aux conditions

| # | Chapitre | Durée |
| --- | --- | --- |
| 00.1 | Deux paradigmes : impératif et objet | 15 min |
| 00.2 | Introduction à Python | 10 min |
| 00.3 | Installation du poste de travail | 30 min |
| 01 | Les variables | 20 min |
| 02 | Les chaînes de caractères | 15 min |
| 03 | Les nombres | 10 min |
| 04 | Les booléens | 10 min |
| 05 | Les variables, notions plus avancées | 25 min |
| 06 | Les constructeurs de types | 15 min |
| 07 | Interagir avec l'utilisateur | 10 min |
| 08 | Les méthodes de chaînes de caractères | 35 min |
| 09 | Les opérateurs mathématiques | 30 min |
| 10 | Formatter les chaînes de caractères | 30 min |
| 11 | Les structures conditionnelles | 40 min (+ 12 min facultatifs) |
| 12 | Les modules standards de Python | 30 min (+ 8 min facultatifs) |
| 13 | Les objets muables et immuables | 15 min |

**Total : ≈ 340 min**, extensions facultatives non comptées.

### Journée 2 — collections, fonctions, projets

| # | Chapitre | Durée |
| --- | --- | --- |
| 14 | Les listes | 45 min |
| 15 | Les tuples | 20 min (+ 6 min facultatifs) |
| 16 | Les boucles | 55 min (+ 8 min facultatifs) |
| 17 | Les dictionnaires | 35 min |
| 18 | Les sets | 15 min |
| 19 | Les fonctions | 45 min |
| 20 | Les arguments flexibles | 25 min |
| 21 | Les annotations de type | 20 min |
| 22 | Les différentes documentations | 20 min |
| 23 | Les modules | 45 min |
| 24 | Les environnements virtuels | 30 min |

**Total : ≈ 355 min**, extensions facultatives non comptées.

### Travaux pratiques de fin de cours

| Support | Durée | Modalité |
| --- | --- | --- |
| TP-01 — Analyser deux jeux de données | ≈ 2 h, + ≈ 45 min d'approfondissement facultatif | Travail individuel, hors temps de présence, rendu noté |

Le TP mobilise l'ensemble du programme sur deux jeux de données réels : un corpus de citations littéraires récupéré avec un module tiers, puis les passagers du Titanic lus avec le seul module standard `csv`. Les livrables exigés sont `citations.py` et `titanic.py` ; l'approfondissement facultatif produit `auteurs.py` et `classement_the.csv`.

## 6. Méthodes pédagogiques

- **Chapitres courts et progressifs.** Chaque chapitre suit la même trame : objectifs, cours, ateliers, « Points clés », puis « Vérifiez vos acquis ».
- **Alternance de lecture et de pratique.** Les ateliers sont placés dans le chapitre qui enseigne la notion qu'ils pratiquent ; leur correction se déplie sous l'énoncé, ce qui permet de contrôler immédiatement son travail.
- **Auto-évaluation formative.** Les rubriques « Vérifiez vos acquis » et les exercices de chapitre ne sont pas notés : ils servent à repérer les notions fragiles avant d'avancer.
- **Progression linéaire.** Chaque chapitre s'appuie sur les acquis du précédent ; les deux journées proposées peuvent être suivies en présentiel ou à son rythme en autoformation.
- **Mise en pratique intégratrice.** Le TP final fait passer des exercices isolés à un traitement de données complet, de l'ingestion au résultat affiché.

## 7. Moyens

- **Support de cours en ligne**, rédigé en Markdown : chapitres, glossaire, énoncé du TP et corrigés d'exercices intégrés aux chapitres.
- **Version PDF** du support, reconstituée automatiquement à chaque version du cours.
- **Poste de travail** équipé de Python 3.11 ou plus récent, d'un terminal et de VS Code (ou de tout autre éditeur de texte).
- **Jeux de données du TP** : `tp/data/titanic_survival.csv` et le corpus de citations `tp/citations-hors-ligne/`, qui permet de travailler sans réseau.
- **Accès réseau** pour installer le module de citations et ses certificats (`pip install quote certifi`) ; le repli hors-ligne couvre les situations sans accès.

## 8. Modalités d'évaluation

Deux instruments sont prévus :

- **QCM évaluatif** — 15 questions à choix unique, 20 minutes, seuil de réussite fixé à 0,7 (11 réponses justes sur 15). Il porte sur les chapitres 01 à 24.
- **TP intégrateur noté** — travail individuel d'environ 2 h, hors temps de présence, complété par environ 45 min d'approfondissement facultatif. Les livrables exigés sont `citations.py` et `titanic.py` ; l'approfondissement produit `auteurs.py` et `classement_the.csv`. Une note unique porte sur l'ensemble du TP.

Les exercices de chapitre et les rubriques « Vérifiez vos acquis » sont formatifs et ne sont pas notés.

## 9. Accessibilité

Le support repose sur des contenus textuels : chapitres, exercices et corrections se lisent dans le navigateur ou dans la version PDF produite à chaque version. Aucun contenu audio ou vidéo n'est nécessaire pour suivre le parcours. Les captures d'écran illustrent des étapes qui sont également décrites dans le texte.

## 10. Ressources

- **Cours public** : [https://github.com/DiginamicAcademy/cours-python-imperatif](https://github.com/DiginamicAcademy/cours-python-imperatif), version v0.2.
- **`Readme.md`** : sommaire, parcours en deux journées et prérequis.
- **`A-Glossaire-et-ressources.md`** : sigles, termes techniques et documentation officielle.
- **`tp/TP-01-analyse-donnees.md`** : énoncé du TP et jeux de données associés.
- **`tp/README.md`** : mode d'emploi du TP et liste des livrables.
- **`tp/citations-hors-ligne/`** : corpus de citations et module de repli sans réseau.

## 11. Mise à jour

Documents générés à partir de la version **v0.2** du cours `DiginamicAcademy/cours-python-imperatif`, le **3 décembre 2026**. Le référentiel RNCP est celui de la fiche France Compétences [RNCP37873](https://www.francecompetences.fr/recherche/rncp/37873/).
