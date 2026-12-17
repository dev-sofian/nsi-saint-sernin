# Diviser pour régner

> Fiche dédiée, distincte de la récursivité générale. Les coûts sont des ordres de grandeur dans les modèles classiques.

## Principe en trois étapes

1. **Diviser** une instance en sous-problèmes plus petits, souvent de même nature.
2. **Régner** : résoudre directement les petites instances ; sinon résoudre les sous-problèmes.
3. **Combiner** les solutions partielles pour construire la solution complète.

Le principe est efficace si les sous-problèmes sont assez réduits et si leur résultat est combinable sans coût excessif. Une terminaison demande une mesure qui diminue jusqu'au cas de base.

## Algorithmes classiques

- **Recherche dichotomique** : garder la moitié contenant la valeur recherchée dans une séquence triée ; coût $O(\log n)$, espace $O(1)$ en version itérative.
- **Tri fusion** : couper en deux, trier les deux moitiés, fusionner. Récurrence $T(n)=2T(n/2)+O(n)$, donc $O(n\log n)$ ; mémoire auxiliaire souvent $O(n)$.
- **Tri rapide** : choisir un pivot, partitionner en valeurs plus petites/plus grandes puis trier les parties. Moyenne $O(n\log n)$, pire cas $O(n^2)$ si les partitions sont très déséquilibrées.

Pour analyser, compter le nombre de sous-problèmes, leur taille et le travail de combinaison. La profondeur d'une division par deux est environ $\log_2 n$.

## Vocabulaire

**Diviser pour régner**, **instance**, **sous-problème**, **décomposition**, **cas de base**, **combinaison**, **partition**, **pivot**, **fusion**, **récurrence**, **profondeur de récursion**, **équilibré/déséquilibré**.

## Réflexes bac

Présenter explicitement les trois étapes et le cas de base ; expliquer la mesure qui diminue ; suivre les partitions sur un exemple ; justifier le coût des appels et de la combinaison séparément.
