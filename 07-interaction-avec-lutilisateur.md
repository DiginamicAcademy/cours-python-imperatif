[← Chapitre précédent](06-les-constructeurs-de-types.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-les-methodes-de-chaines-de-caracteres.md)

# 07 - Intéragir avec l'utilisateur

## Objectifs

Jusqu'ici vos programmes ne savaient que réciter. Avec `input()`, ils posent une
question. Et avec cette question arrive le premier piège du parcours : tout ce
que tape l'utilisateur est du texte.

À l'issue de ce chapitre, vous serez capable de :

- **Récupérer** une saisie clavier dans une variable avec `input()`.
- **Afficher** une invite explicite avant la saisie.
- **Convertir** une saisie vers le type réellement nécessaire.
- **Expliquer** pourquoi une saisie numérique doit être convertie avant calcul.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## I. La fonction `input()`

### A. Poser une question, stocker la réponse

La fonction `input()` permet de stocker dans une variable le contenu de la chaîne de
caractères **saisie par l'utilisateur dans le terminal**.

```python
nombre = input("Veuillez taper un nombre : ")
# une fois que l'utilisateur a appuyé sur Entrée, nombre contient ce qu'il a écrit
print(nombre)
```

Le texte passé en argument est l'**invite** : il s'affiche sur la même ligne, pendant
que l'utilisateur tape. Le programme **s'arrête** là : il attend qu'Entrée soit
appuyée pour reprendre.

Sans argument, `input()` attend silencieusement, sans rien afficher — ce qui
déroute souvent l'utilisateur, qui ne sait pas qu'on l'interroge. Écrivez toujours
une invite.

### B. Le piège : une saisie est toujours une chaîne

> ⚠️ **La fonction `input()` retourne toujours une chaîne de caractères.**

Même si l'utilisateur tape `42`, votre variable contient `"42"`, du texte. Vous
voulez un nombre ? Vous le convertissez **explicitement**, avec ce que le chapitre
précédent vous a donné :

```python
nombre = int(input("Veuillez taper un nombre entier : "))
```

L'écriture est emboîtée : `input()` lit le texte, `int()` le convertit, l'affectation
range le résultat. C'est la forme que vous écrirez couramment. Tant que vous ne
maîtrisez pas les conditions (chapitre 11), cette conversion peut échouer si
l'utilisateur tape autre chose qu'un nombre : le programme s'arrête sur une erreur,
et c'est acceptable à ce stade.

---

### Exercice 1 — Recueillir une fiche (≈ 4 min)

Complétez le script : demandez le nom, le prénom et l'âge de l'utilisateur, puis
affichez toutes les informations à la fin du script.

```python
# Utiliser la fonction input pour recueillir le nom, le prénom et l'âge

# Afficher toutes les informations à la fin du script
```

**Avant d'ouvrir la correction**, vérifiez que :

- [ ] Chaque saisie affiche une invite différente et explicite.
- [ ] Les trois variables sont nommées clairement.
- [ ] Les trois valeurs sont réaffichées à la fin, et pas seulement pendant la saisie.

<details>
<summary>Corrigé</summary>

```python
nom     = input("Insérez votre nom : ")
prenom  = input("Insérez votre prénom : ")
age     = input("Insérez votre âge : ")

print(nom)
print(prenom)
print(age)
```

On peut aussi tout afficher en une ligne : `print(nom, prenom, age)`. Remarquez
qu'`age` reste une **chaîne** : elle ne permet aucun calcul tant qu'elle n'est pas
convertis en `int`.

</details>

### Exercice 2 — Calculer à partir d'une saisie (≈ 5 min)

Complétez le script : demandez à l'utilisateur un nombre entier, puis affichez ce
nombre auquel vous aurez préalablement ajouté `3.14`.

```python
# Utiliser la fonction input pour demander à l'utilisateur de donner un nombre entier

# Afficher le nombre donné auquel on a préalablement ajouté 3.14
```

**Avant d'ouvrir la correction**, vérifiez que :

- [ ] Votre script additionne un **nombre**, pas deux textes collés bout à bout.
- [ ] Vous avez compris ce que donnerait `input(...) + 3.14` sans conversion.
- [ ] Le résultat affiché est bien un nombre à virgule.

<details>
<summary>Corrigé</summary>

```python
nombre = input("Donnez un nombre entier : ")
print(int(nombre) + 3.14)
```

Sans le `int(...)`, l'interpréteur tenterait `"25" + 3.14` et lèverait une erreur de
types : on ne additionne pas une chaîne et un flottant. Notez aussi le résultat : un
`int` additionné à un `float` donne un `float`.

Pour s'en convaincre, remplacez un instant `print(int(nombre) + 3.14)` par
`print(type(int(nombre) + 3.14))`.

</details>

---

## Points clés

- `input()` **lit une ligne du terminal** et rend son contenu ; le texte en argument
  sert d'invite.
- Le retour d'`input()` est **toujours une chaîne**, même pour `42`.
- Une conversion explicite — `int()`, `float()` — précède tout calcul sur une saisie.
- La forme courante est emboîtée : `int(input("... : "))`.
- Sans conversion, une saisie non numérique fait échouer le programme : c'est le
  comportement attendu à ce stade, et le chapitre 11 permettra de s'en prémunir.

---

[← Chapitre précédent](06-les-constructeurs-de-types.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-les-methodes-de-chaines-de-caracteres.md)
