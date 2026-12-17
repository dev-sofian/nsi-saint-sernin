# Python et algorithmique — fiche express

> Fiche de révision complémentaire, rédigée pour ce site. Vérifie les conventions vues en classe et le programme officiel de ta session.

## Types, expressions et contrôle

- Types usuels : `int` (entier), `float` (flottant), `bool` (`True`/`False`), `str` (chaîne), `list` (liste mutable), `tuple` (séquence immuable), `dict` (association clé-valeur), `None` (absence de valeur).
- `=` affecte une valeur ; `==` compare. `and`, `or`, `not` combinent des booléens. `//` est la division entière, `%` le reste, `**` la puissance.
- Indices de séquence : de `0` à `len(s)-1`; `s[a:b]` exclut `b`; `s[-1]` est le dernier élément. Une liste est modifiable : `L[i] = x`, `append`, `pop`.
- Conditions : `if / elif / else`. Répétitions : `for x in sequence` parcourt les éléments ; `while condition` répète tant que la condition est vraie. Attention à l'initialisation et à la terminaison.

## Fonctions et appels

```python
def somme(a, b=0):
    return a + b
```

Une **fonction** reçoit des paramètres, calcule et renvoie éventuellement un résultat avec `return`. Un **argument** est la valeur fournie lors de l'appel. Une variable **locale** n'existe que durant l'appel ; une variable **globale** est définie hors fonction. Distingue `print` (affiche) de `return` (transmet une valeur). Une fonction peut renvoyer plusieurs valeurs sous forme de tuple.

## Tracer et tester

Pour lire un programme, fais un tableau des variables à chaque tour, suis les appels et les retours, puis contrôle les bornes. Un test unitaire compare le résultat attendu au résultat obtenu. Penser aux cas limites : séquence vide, un seul élément, valeur absente, minimum/maximum, doublons.

## Vocabulaire à savoir

**Instruction** : commande exécutée ; **expression** : calcul qui produit une valeur ; **affectation** : liaison d'un nom à une valeur ; **itération** : passage d'une boucle ; **condition** : expression booléenne ; **paramètre** : nom dans la définition ; **argument** : valeur à l'appel ; **valeur de retour** : résultat transmis ; **mutable** : modifiable après création ; **invariant** : propriété qui reste vraie à chaque étape ; **précondition** : condition exigée avant l'appel ; **postcondition** : propriété garantie au retour.

## Réflexes bac

1. Repérer entrées, sorties, préconditions et cas limites.
2. Simuler à la main avec des valeurs concrètes avant de coder.
3. Respecter les indices et les types ; expliquer pourquoi la boucle termine.
4. Ne pas modifier une collection pendant qu'on l'itère sans justification.
