# Listes, piles, files et listes chaînées

> Fiche complémentaire de révision, en complément des définitions et interfaces utilisées dans le cours.

## Séquences Python

Une liste Python est une séquence indexée, mutable et de taille dynamique. Accès par indice : $O(1)$ ; recherche d'une valeur : $O(n)$ ; insertion/suppression au début : généralement $O(n)$ car les éléments sont décalés. Parcourir une liste coûte $O(n)$.

## Pile et file

- **Pile** : politique **LIFO** (*Last In, First Out*), dernier entré, premier sorti. Opérations abstraites : `empiler`, `dépiler`, `sommet`, `est_vide`. Exemples : historique d'annulation, appels de fonctions.
- **File** : politique **FIFO** (*First In, First Out*), premier entré, premier sorti. Opérations : `enfiler`, `défiler`, `premier`, `est_vide`. Exemple : tâches en attente.
- Une **interface / spécification** décrit les opérations et leur effet, sans imposer leur représentation. Une liste peut représenter une pile ; une file efficace s'appuie souvent sur `collections.deque`.

## Liste chaînée

Suite de **maillons** ; chaque maillon contient une valeur et une référence vers le suivant. La tête référence le premier maillon ; la fin est souvent marquée par `None`. Liste simplement chaînée : parcours dans un seul sens.

Accéder au $i$-ème élément ou chercher une valeur coûte $O(n)$. Insérer en tête coûte $O(1)$. Insérer après un maillon déjà connu coûte $O(1)$. Une liste chaînée ne permet pas l'accès direct par indice en temps constant.

## Vocabulaire

**Structure de données** : organisation de valeurs ; **abstrait** : décrit le comportement, indépendamment de l'implémentation ; **LIFO/FIFO** : ordre d'extraction ; **maillon** : valeur et lien ; **référence** : lien vers un objet ; **tête** : premier maillon ; **queue/fin** : dernier élément ; **liste vide** : tête égale à `None` ; **complexité** : coût d'une opération selon la taille.

## Réflexes bac

Pour chaque opération, indiquer l'état avant/après, le cas vide et le cas d'un seul élément. Distinguer coût d'accès par indice et insertion en tête ; respecter la convention du cours (`sommet`, `tete`, etc.).
