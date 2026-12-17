# Arbres binaires et arbres de recherche

> Fiche de révision complémentaire : les conventions de hauteur (arête ou nœud) varient. Préciser celle adoptée dans une réponse.

## Vocabulaire fondamental

Un arbre est une structure hiérarchique composée de **nœuds** et de **liens**. La **racine** est le nœud initial ; un **parent** possède un ou plusieurs **enfants** ; une **feuille** n'a pas d'enfant ; un **sous-arbre** est un nœud et ses descendants. La **profondeur** d'un nœud est sa distance à la racine. La **hauteur** d'un arbre est la profondeur maximale (convention à annoncer).

Un arbre **binaire** possède au plus deux enfants par nœud : gauche et droit. Il est vide ou formé d'une racine et de deux sous-arbres binaires. En Python, représentation fréquente : objet nœud avec `valeur`, `gauche`, `droit`, les enfants absents étant `None`.

## Parcours

- **Préfixe** : nœud, gauche, droite.
- **Infixe** : gauche, nœud, droite.
- **Suffixe** : gauche, droite, nœud.
- **En largeur** : niveau après niveau, généralement avec une file.

Chaque parcours visite chaque nœud une fois : temps $O(n)$ ; parcours récursif : pile d'appels proportionnelle à la hauteur $h$.

## Arbre binaire de recherche (ABR)

Pour chaque nœud, les clés du sous-arbre gauche sont inférieures à la clé du nœud, celles du droit supérieures (les doublons dépendent de la convention). Une recherche/insertion coûte $O(h)$ : $O(\log n)$ si équilibré, jusqu'à $O(n)$ si dégénéré en chaîne. Le parcours infixe d'un ABR donne les clés dans l'ordre croissant.

## Vocabulaire

**Nœud**, **racine**, **arête/lien**, **parent**, **enfant**, **frère**, **feuille**, **descendant**, **sous-arbre**, **profondeur**, **hauteur**, **arité** (nombre d'enfants), **arbre équilibré**, **arbre dégénéré**, **ABR** (arbre binaire de recherche).

## Réflexes bac

Dessiner l'arbre après chaque insertion ; identifier les `None` ; écrire le parcours dans l'ordre exact ; analyser le coût en fonction de la hauteur, pas uniquement du nombre de nœuds.
