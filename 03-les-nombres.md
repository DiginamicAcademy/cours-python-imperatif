[← Chapitre précédent](02-les-chaines-de-caracteres.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-les-booleens.md)

# 03 - Les nombres

## Objectifs

Deux types suffisent pour commencer à compter : les entiers et les nombres à
virgule. Les pièges ne sont pas dans l'écriture, mais dans ce que le second ne
sait pas faire.

À l'issue de ce chapitre, vous serez capable de :

- **Écrire** un entier positif ou négatif, et **utiliser** les `_` comme séparateurs de lisibilité.
- **Écrire** un nombre décimal (*flottant*) avec un point.
- **Distinguer** `int` et `float`, et savoir laquelle des deux écritures votre programme a retenue.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## I. Les nombres entiers — `int`

### A. Écrire un entier

Un **entier** — *integer*, type `int` — s'initialise simplement. Sa longueur ne se
limite pas à ce que peut contenir un registre du processeur : elle dépend de la
mémoire disponible sur votre machine. Vous pouvez écrire des entiers **positifs**
comme **négatifs**, aussi grands que nécessaire.

```python
nombre_entier_positif = 68373433
print(nombre_entier_positif)
```

### B. Les underscores, pour l'œil

Vous pouvez séparer par des underscores `_` les chiffres qui constituent un nombre,
pour le rendre plus lisible :

```python
nombre_entier_positif = 68_373_433 # population de la France au 1er janvier 2024 (INSEE)
print(nombre_entier_positif)
```

Il s'agit bien de la **même valeur** : les underscores sont ignorés par
l'interpréteur, ils n'apparaissent pas à l'affichage. C'est un commentaire écrit
dans le nombre.

Les négatifs se comportent identiquement — y compris avec des séparateurs absurdes,
que l'on évite en pratique :

```python
nombre_entier_negatif = -1_000_000
nombre_entier_negatif_simplifie = -1_0_0_0_0_0_0 # à éviter, mais possible
print(nombre_entier_negatif, nombre_entier_negatif_simplifie)
```

---

## II. Les nombres décimaux — `float`

### A. Écrire un flottant

Les nombres **décimaux**, dits « flottants » (type `float`), s'écrivent avec un
**point** et non une virgule : la virgule, en Python, sert à autre chose (elle
sépare des valeurs, comme vous le verrez au chapitre 05 avec les affectations
parallèles).

```python
pi = 3.141592653
print(pi)
```

### B. Lisibilité et négatifs

Les underscores fonctionnent aussi pour les flottants, des deux côtés du point :

```python
pi_simplifie = 3.141_592_653

flottant_negatif = -23.0
flottant_negatif_simplifie = -1_000.000_1

print(pi_simplifie)
print(flottant_negatif, flottant_negatif_simplifie)
```

Notez l'écriture `-23.0` : un `.` suivi d'un `0` suffit à faire de `-23` un
flottant et non un entier. C'est le type, pas la valeur, qui change — et le type
déterminera ce que vous pourrez faire du nombre.

> ⚠️ **Un flottant n'est pas une décimale exacte**
>
> Un `float` est stocké en binaire, avec un nombre fini de chiffres. Certaines
> opérations décimales simples donnent donc des résultats inattendus en fin de
> nombre. Ce n'est pas un bug de Python : c'est la représentation elle-même. On ne
> compare donc pas deux flottants avec un `==` sans précaution.

---

## Points clés

- Deux types pour les nombres : **`int`** pour les entiers, **`float`** pour les
  décimaux.
- La taille d'un `int` en Python dépend de la **mémoire disponible**, pas d'une
  limite de 32 ou 64 bits.
- Les **underscores** `_` dans un nombre sont ignorés : ils servent uniquement à
  l'œil.
- Un flottant s'écrit avec un **point** ; `-23.0` est un `float`, `-23` est un `int`.
- Un `float` est une approximation binaire : on ne le compare pas à l'égalité stricte.

---

[← Chapitre précédent](02-les-chaines-de-caracteres.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-les-booleens.md)
