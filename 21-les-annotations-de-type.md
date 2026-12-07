[← Chapitre précédent](20-les-arguments-flexibles.md) · [Sommaire](Readme.md) · [Chapitre suivant →](22-les-differentes-documentations.md)

# 21 - Les annotations de type

## Objectifs

Python ne demande jamais « quel type est cette variable ? » avant de l'exécuter.
Les annotations de type consistent à le lui dire quand même, pour que l'éditeur
et vos collègues le sachent avant le premier appel. Ce chapitre n'ajoute aucune
notion nouvelle à manipuler : seulement une manière d'écrire ce que l'on sait
déjà.

À l'issue de ce chapitre, vous serez capable de :

- **Expliquer** ce qu'une annotation de type change — et ce qu'elle ne change pas — à l'exécution d'un programme.
- **Annoter** une variable, un paramètre et une valeur de retour.
- **Annoncer** plusieurs types possibles pour une même valeur.
- **Annoter** des collections et des objets de classe.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## I. Introduction

Python étant un langage **interprété**, il est typé dynamiquement. Ce qui signifie que les types sont associés aux valeurs au moment de l'exécution, mais l'annotation de type permet d'introduire une forme de typage statique facultatif pour améliorer la qualité et la lisibilité du code. Cette pratique augmente considérablement la qualité et la lisibilité de votre code, et est donc une pratique répandue en milieu professionnel.

Les types sont associés aux variables, aux paramètres de fonction et aux valeurs de retour.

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

L'annotation n'affecte pas l'exécution du code, mais elle peut être utilisée par des outils (comme le greffon SonarLint dans un éditeur de code) et des IDE (Integrated Development Environment, un environnement de développement) pour détecter des erreurs potentielles et améliorer la documentation du code. Elle permet aussi de profiter de l'auto-complétion dans la plupart des IDE modernes, facilitant grandement le développement et empêchant un bon nombre de bugs.

---

## II. Les nouveautés de la 3.10

Depuis la version 3.10, les annotations de types ont été améliorées.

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

## III. Les annotations usuelles

### A. Entiers (`int`)

```python
age: int = 25
```

### B. Flottants (`float`)

```python
prix: float = 10.99
```

### C. Chaînes de caractères (`str`)

```python
nom: str = "Alice"
```

### D. Booléens (`bool`)

```python
est_actif: bool = True
```

### E. Listes

```python
from typing import List

nombres: List[int] = [1, 2, 3]
```

### F. Tuples

```python
from typing import Tuple

coordonnees: Tuple[float, float] = (2.5, 3.0)
```

### G. Dictionnaires

```python
from typing import Dict

informations: Dict[str, str] = {"nom": "Bob", "ville": "Paris"}
```

### H. Paramètres et retours de fonctions

```python
def ajouter(a: int, b: int) -> int:
    return a + b
```

### I. Paramètres optionnels

```python
from typing import Optional

def afficher_message(age: int, nom: Optional[str] = None) -> None:
    if nom:
        print(f"{nom} a {age} ans.")
    else:
        print(f"Cet individu a {age} ans.")
```

### J. Objets personnalisés

Si vous avez défini une classe, vous pouvez indiquer le type de l'objet qui sera créé à partir de cette classe.

```python
class Personne:
    def __init__(self, nom: str, age: int):
        self.nom = nom
        self.age = age
```

Vous pouvez annoter le type de l'objet créé avec cette classe comme suit :

```python
def creer_personne(nom: str, age: int) -> Personne:
    return Personne(nom, age)
```

La classe n'est pas encore étudiée dans ce cours : l'exemple sert seulement à montrer qu'un nom de classe est une annotation comme une autre. Vous le retrouverez en détail dans le cours consacré à la programmation orientée objet.

---

## Points clés

- Une annotation de type est **facultative et sans effet à l'exécution** : elle documente et arme les outils, elle ne corrige rien par elle-même.
- Elle se place sur les variables (`x: int = 4`), les paramètres (`a: int`) et la valeur de retour (`-> int`).
- Depuis Python 3.10, `int | str` annonce « l'un ou l'autre », sans passer par `Union` ; on peut donner un nom à ce couple (`Nombre = int | float`).
- Une collection annotée indique aussi son contenu : `List[int]`, `Tuple[float, float]`, `Dict[str, str]` — ou leurs équivalents en minuscules `list[int]`, `tuple[...]`, `dict[...]`.
- `Optional[str]` annonce « une chaîne, ou `None` » ; `-> None` annonce une fonction qui ne retourne rien d'exploitable.

---

[← Chapitre précédent](20-les-arguments-flexibles.md) · [Sommaire](Readme.md) · [Chapitre suivant →](22-les-differentes-documentations.md)
