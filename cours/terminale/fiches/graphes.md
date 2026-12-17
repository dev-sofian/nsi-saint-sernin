# Graphes — modélisation et parcours

> Fiche complémentaire de révision. Un graphe modélise des relations entre entités.

## Définitions et représentations

Un graphe $G=(S,A)$ comprend des **sommets** $S$ et des **arêtes** $A$ (non orientées) ou **arcs** (orientés). Il est **pondéré** si chaque liaison porte un coût/poids. Deux sommets reliés sont **voisins** ; le **degré** est le nombre de liaisons incidentes (en orienté, degrés entrant et sortant). Un **chemin** relie des sommets successifs ; sa longueur peut compter les arêtes ou additionner leurs poids. Un graphe est **connexe** si tout couple de sommets est relié.

- **Matrice d'adjacence** : tableau $n\times n$ ; `M[i][j]` indique la liaison/son poids. Mémoire $O(n^2)$.
- **Listes d'adjacence** : à chaque sommet, liste de ses voisins (et poids éventuels). Mémoire $O(n+m)$ pour $n$ sommets et $m$ liaisons.

## Parcours et chemin minimal

- **Parcours en profondeur (DFS)** : pile ou récursion ; explore loin puis revient ; marquer les sommets visités pour éviter les cycles.
- **Parcours en largeur (BFS)** : file ; visite par distance en nombre d'arêtes. Dans un graphe non pondéré, il donne un plus court chemin en nombre d'arêtes.
- Dijkstra trouve les plus courts chemins à partir d'une source si les poids sont **non négatifs** (avec une implémentation par tas, souvent $O((n+m)\log n)$).

Un graphe contient un **cycle** s'il existe un chemin fermé non trivial. Un **arbre** est connexe et sans cycle.

## Vocabulaire

**Graphe orienté/non orienté**, **sommet**, **arête**, **arc**, **voisin**, **degré**, **pondération**, **chemin**, **cycle**, **connexité**, **composante connexe**, **graphe complet**, **matrice/liste d'adjacence**, **DFS/BFS**, **plus court chemin**.

## Réflexes bac

Choisir une représentation selon la densité et les opérations attendues. Pour un parcours, préciser la structure utilisée et l'ensemble `visités`. Un poids ne signifie pas toujours une distance géographique ; vérifier les hypothèses avant d'utiliser Dijkstra.
