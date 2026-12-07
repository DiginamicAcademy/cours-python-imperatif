[← Chapitre précédent](00-01-deux-paradigmes-programmation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](00-03-installation-du-poste-de-travail.md)

# 00.2 - Introduction à Python

## Objectifs

Avant d'écrire la première ligne, savoir ce qu'on manipule : un langage
interprété, lu par un humain avant de l'être par la machine. Ce chapitre ne
contient aucun exercice : lisez-le, et installez votre poste de travail dans le
chapitre suivant.

À l'issue de ce chapitre, vous serez capable de :

- **Expliquer** ce que signifie « langage interprété » et ce qui le distingue d'un langage compilé.
- **Citer** les atouts de Python qui en font un langage adapté aux débutants.
- **Situer** les domaines d'utilisation de Python et les bibliothèques associées.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## I. Un langage interprété

Python a été créé par **Guido van Rossum**, et une version 1.0 est publiée en
**1991**. C'est un langage **interprété** : le code source est exécuté ligne par
ligne par un **interpréteur**. À la différence des langages compilés, il n'y a pas
de phase préalable de traduction du code source en code machine.

Concrètement, cela change deux choses dans votre quotidien de débutant :

- vous écrivez un fichier `.py` et vous le lancez directement, sans étape de
  compilation ;
- l'interpréteur s'arrête au moment où il rencontre le problème et affiche un
  message d'erreur — souvent bavard, toujours lisible — qui dit où chercher.

Le prix de ce confort : un programme interprété s'exécute généralement moins vite
qu'un programme compilé. Pour l'immense majorité des scripts d'entreprise, la
différence est imperceptible — et le temps gagné à écrire le code est bien
supérieur au temps perdu à l'exécuter.

---

## II. Ce qui fait la force de Python

- **Syntaxe lisible.** Python se caractérise par une syntaxe claire, proche de
  l'anglais, ce qui le rend idéal pour débuter en programmation.
- **Polyvalence.** On l'utilise dans une grande variété de domaines : développement
  web, analyse de données, automatisation de tâches, tests, administration système.
- **Grande communauté.** Python s'appuie sur une communauté de développeurs active
  et engagée, qui facilite l'apprentissage et l'entraide.
- **Bibliothèques puissantes.** L'écosystème est riche : **NumPy** pour le calcul
  scientifique, **Django** pour le développement web, **TensorFlow** pour l'apprentissage
  automatique. Vous n'aurez presque jamais à réécrire ce qui a déjà été écrit.
- **Multiplateforme.** Le même code fonctionne sur Windows, macOS et Linux, ce qui
  permet de travailler sur n'importe quel système d'exploitation.

Python est un langage populaire qui a su gagner en polyvalence. Il continue de
gagner en popularité au fil des années, notamment dans la **science des données**
(*data science*), les mathématiques et l'**intelligence artificielle** (**IA**).
Son essor récent vient surtout de ces trois domaines.

---

## III. Ce que vous allez faire de ces deux jours

Ce cours ne cherche pas à couvrir tout Python : il couvre la **programmation
impérative**, c'est-à-dire les briques que vous retrouverez dans tous les langages
et dans tous les projets.

- La première partie du parcours pose les fondations : variables, types, chaînes de
  caractères, interaction avec l'utilisateur, opérateurs, conditions, modules.
- Les conteneurs (listes, tuples, dictionnaires, ensembles), les boucles et les
  fonctions viennent dans un second temps.
- La fin du parcours vous donne les réflexes professionnels : documenter son code,
  découper un projet en modules, isoler un projet dans un **environnement virtuel**.

Un travail pratique clos le cours : il mobilise l'ensemble de ces briques sur un
jeu de données réel. Il est noté, son corrigé n'est donc pas publié avec le support.

---

## Points clés

- Python est **interprété** : le code est exécuté ligne par ligne, sans compilation préalable.
- Sa **syntaxe lisible** et sa communauté en font un langage adapté aux débutants.
- Il est **polyvalent** et **multiplateforme**, avec un écosystème de bibliothèques très riche.
- Son essai récent vient surtout de la donnée et de l'IA, mais son usage courant reste le script et l'automatisation.
- Le programme de ces deux jours : les briques impératives universelles, puis les réflexes de professionnalisation.

---

[← Chapitre précédent](00-01-deux-paradigmes-programmation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](00-03-installation-du-poste-de-travail.md)
