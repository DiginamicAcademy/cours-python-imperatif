[← Chapitre précédent](04-les-booleens.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-les-constructeurs-de-types.md)

# 05 - Les affectations multiples et parallèles

## 0. Introduction

Poser une valeur dans une variable tient sur une ligne. En poser dans plusieurs
tient aussi sur une ligne, à condition de choisir la bonne écriture. Ce chapitre
en voit deux : la même valeur pour tous les noms, ou une valeur différente pour
chacun, appariée dans l'ordre.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Au programme :

- [I. Les affectations multiples](#05-i-les-affectations-multiples)
- [II. Les affectations parallèles](#05-ii-les-affectations-paralleles)

<a id="05-i-les-affectations-multiples"></a>

## I. Les affectations multiples

Les **affectations multiples** déclarent et affectent plusieurs variables à la même
valeur en une seule ligne. Utile au début d'un programme pour poser des valeurs par
défaut :

```python
a = b = c = 0
# a = b = 0 = c   # syntaxe invalide
```

La seconde ligne, commentée ici, ne s'écrirait jamais : Python refuse d'affecter une
valeur à une valeur.

<a id="05-ii-les-affectations-paralleles"></a>

## II. Les affectations parallèles

Très pratique avec les tuples, les dictionnaires, les listes, tout ce qui contient
plusieurs informations, l'**affectation parallèle** affecte plusieurs variables en
même temps, en appliquant les valeurs de gauche à droite dans l'ordre.

### A. Avec des entiers, et l'échange classique

```python
a, b = 2, 3
a, b = b, a
```

La deuxième ligne échange les valeurs de `a` et `b` **sans variable temporaire** :
pas besoin d'un `c` pour stocker une valeur pendant l'échange.

### B. Avec un tuple

```python
mon_tuple = ("2", 3)

a, b = mon_tuple
print(a, type(a)) # 2 <class 'str'>
print(b, type(b)) # 3 <class 'int'>
```

Le tuple contenait une **chaîne** `"2"` et un **entier** `3` : les types suivent les
valeurs, pas l'ordre de lecture.

### C. Avec un dictionnaire

```python
mon_dict = {
    1: "toto",
    "element": 42,
    "valide": True
}

a, b, c = mon_dict["element"], mon_dict[1], mon_dict["valide"]
print(a, type(a)) # 42 <class 'int'>
print(b, type(b)) # toto <class 'str'>
print(c, type(c)) # True <class 'bool'>
```

Ici, le côté droit est une liste de trois valeurs cherchées dans le dictionnaire, le
côté gauche trois variables : l'appariement se fait position par position.

> ⚠️ **L'exemple à ne pas copier**
>
> À utiliser dans la limite du raisonnable, sous peine de vous faire maudire par
> vos collègues. Extrait réel d'un script de robot de messagerie (`message` n'est
> pas défini dans ce cours, il sert ici de témoin) :

```python
infos, name, address = message.content.split(':')[0], message.content.split('[')[0], message.content.split(';')[4]
```

Une seule ligne, trois découpes différentes, trois variables : personne ne pourra
la relire six mois plus tard. Quand l'affectation parallèle dépasse deux ou trois
termes évidents, reprenez-la en lignes séparées.

## Exercices

### Exercice — Affectations multiple et parallèle

- Déclarez trois variables et affectez-leur la même valeur, en une seule ligne.
- Déclarez deux variables `message1` et `message2` et affectez-leur deux chaînes de caractères différentes en même temps.
- Utilisez l'affectation parallèle pour échanger les valeurs de `message1` et `message2`.
- Affichez les valeurs de `message1` et `message2` pour vérifier l'échange.

<a id="corrections"></a>

<details>
<summary>Corrigé</summary>

```python
a = b = c = 0

message1, message2 = "Hello", "World"
message1, message2 = message2, message1
print(message1, message2)
```

La ligne d'échange construit d'abord le côté droit avec les **anciennes** valeurs,
puis affecte côté gauche. C'est ce qui rend l'écriture sûre là où, dans un autre
langage, il faudrait une troisième variable.

</details>

---

[← Chapitre précédent](04-les-booleens.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-les-constructeurs-de-types.md)
