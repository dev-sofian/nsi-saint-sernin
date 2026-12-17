# Algorithmes, recherche, tris et complexité

> Fiche complémentaire pour réviser. Les coûts ci-dessous sont des ordres de grandeur dans le modèle usuel, pas des temps exacts.

## Recherche et tris

- **Recherche séquentielle** : examine les éléments un à un. Fonctionne sans tri préalable ; au plus $n$ tests, donc coût linéaire $O(n)$.
- **Recherche dichotomique** : sur une séquence triée, compare au milieu et élimine la moitié à chaque étape ; coût $O(\log n)$. L'intervalle de recherche doit diminuer strictement.
- **Tri par sélection** : cherche le minimum de la partie non triée, l'échange avec son premier élément ; environ $n(n-1)/2$ comparaisons, donc $O(n^2)$.
- **Tri par insertion** : insère chaque élément à sa place dans la partie déjà triée ; pire cas $O(n^2)$, efficace sur petites séquences presque triées.
- Un **tri stable** conserve l'ordre relatif des éléments de même clé. Un tri **en place** utilise peu de mémoire supplémentaire.

## Complexité

La complexité mesure l'évolution des ressources (temps ou mémoire) en fonction de la taille $n$. On conserve l'ordre dominant : $O(1)$ constant, $O(\log n)$ logarithmique, $O(n)$ linéaire, $O(n\log n)$ quasi linéaire, $O(n^2)$ quadratique. Deux boucles imbriquées parcourant chacune $n$ éléments donnent souvent $O(n^2)$ ; deux boucles successives donnent souvent $O(n)$.

**Pire cas** : entrée la plus défavorable ; **meilleur cas** : la plus favorable ; **cas moyen** : moyenne selon un modèle d'entrées. $O$ donne une borne asymptotique, sans constante précise.

## Vocabulaire

**Algorithme** : suite finie et non ambiguë d'étapes ; **terminaison** : l'algorithme finit ; **correction** : il produit le résultat attendu ; **preuve de correction** : justification de cette propriété ; **invariant de boucle** : propriété vraie avant et après chaque itération ; **complexité temporelle/spatiale** : coût en temps/mémoire ; **ordre de grandeur** : croissance asymptotique ; **séquence triée** : éléments rangés selon un ordre donné.

## Réflexes bac

Pour une recherche dichotomique, justifier le tri et écrire les bornes mises à jour. Pour un tri, suivre la partie triée et la partie restante. Pour le coût, compter le nombre de répétitions en fonction de $n$, y compris les boucles imbriquées.
