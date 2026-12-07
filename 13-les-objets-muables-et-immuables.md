[← Chapitre précédent](12-les-modules-standards-de-python.md) · [Sommaire](Readme.md) · [Chapitre suivant →](14-les-listes.md)

# 13 - Les objets muables et immuables

## Objectifs

Deux lignes qui se ressemblent, deux résultats différents : `ma_string.upper()`
ne change rien à `ma_string`, alors que `ma_liste.sort()` la change pour
toujours. Ce n'est pas un caprice de Python, c'est une propriété des objets :
certains se laissent modifier sur place, d'autres non.

À l'issue de ce chapitre, vous serez capable de :

- **Classer** les types que vous connaissez en objets muables et immuables.
- **Prévoir** si une méthode modifie l'objet ou en retourne un nouveau.
- **Écrire** la ligne d'affectation qu'exige une méthode appliquée à un objet immuable.
- **Expliquer** une valeur « inchangée » qui surprend dans un débogage.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## I. Les objets muables

> ⚠️ *Python fait une distinction entre les objets muables et immuables.*

Les objets **muables** sont **modifiés en mémoire** à chaque fonction qu'on leur applique. On dit qu'ils sont passés par **référence**.

Exemples d'objets muables :

- listes
- dictionnaires
- sets

Concrètement : l'objet est modifié **là où il est**. Partout où il est déjà référencé, on voit le changement — inutile de réaffecter la variable.

---

## II. Les objets immuables

Les objets immuables ne sont pas modifiés, et **les fonctions qu'on leur applique retournent une copie modifiée de l'objet tandis que l'objet de base reste inchangé**. On dit qu'ils sont passés par **valeur**. Le résultat de l'opération va devoir être affecté à une variable pour être utilisé.

Exemples d'objets immuables :

- chaîne de caractères
- nombres
- tuples

> 📌 **Formulation à connaître, nuance à garder.** Dire qu'un objet immuable est
> « passé par valeur » est une simplification commode, et c'est le vocabulaire de
> ce cours. Python, lui, passe toujours l'objet ; simplement, un objet immuable ne
> peut pas être modifié sur place, donc on repart toujours d'un nouvel objet. Ce
> qui compte opérationnellement : **le résultat se récupère**, il ne se devine pas.

---

## III. Ce que ça change dans votre code

```python
string_immuable = "coucou ca va ?"
string_immuable.upper()

print(string_immuable) # La string demeure inchangée car elle est immuable

liste_muable = [1, 4, 3, 2]
liste_muable.sort()

print(liste_muable) # La liste sera triée en mémoire et changée pour toujours car elle est muable
```

La première ligne qui « n'a rien fait » est en réalité une ligne qui a **produit une nouvelle chaîne, puis l'a jetée** : personne n'a rangeé le résultat. Le `print()` affiche donc l'originale.

Pour corriger notre `.upper()`, il va nous falloir stocker le résultat dans une variable — qui peut être la même.

```python
string_immuable = "coucou ca va ?"
nouvelle_string = string_immuable.upper()
string_immuable = string_immuable.upper()

print(nouvelle_string, string_immuable) # La string a enfin changé
```

Les deux écritures sont valides : l'une garde l'originale intacte à côté du résultat, l'autre remplace la valeur dans la même variable. C'est le même choix qu'entre `sorted()` (retourne une nouvelle liste triée) et `liste.sort()` (trie sur place), que vous verrez au chapitre suivant.

Le réflexe à prendre, pour chaque méthode d'un objet que vous manipulez : **modifie-t-elle sur place, ou retourne-t-elle un nouvel objet ?** La documentation officielle le dit toujours, mais tant que vous ne l'avez pas lu, le test est simple : appelez la méthode, puis affichez l'objet. S'il a changé, il est muable.

---

## Points clés

- Muables : listes, dictionnaires, sets — modifiés **en mémoire**, visibles partout où l'objet circule.
- Immuables : chaînes, nombres, tuples — l'original reste intact, le résultat **se récupère** dans une variable.
- Une méthode appelée sans affectation sur un objet immuable n'est pas perdue : elle est exécutée, puis son résultat est jeté.
- Réaffecter la même variable (`x = x.upper()`) est équivalent à créer `nouvelle_x` : c'est une question de lisibilité, pas de fonctionnement.
- En cas de doute sur une méthode, on affiche l'objet après l'appel : la muabilité se vérifie en deux lignes.

---

[← Chapitre précédent](12-les-modules-standards-de-python.md) · [Sommaire](Readme.md) · [Chapitre suivant →](14-les-listes.md)
