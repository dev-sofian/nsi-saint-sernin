# Réseaux, adressage et routage

> Fiche complémentaire. Les détails de configuration dépendent du protocole et de la convention adoptée dans l'exercice.

## Réseau et protocoles

Un réseau relie des **équipements** (hôtes) via des liens et des **routeurs**. Un **protocole** définit le format des messages et les règles d'échange. **Paquet** : unité transportée au niveau réseau ; il porte notamment adresses source et destination. **Commutation** : acheminement selon une table. **Adresse IP** identifie une interface dans un réseau logique ; **masque/préfixe** distingue partie réseau et partie hôte. **Adresse MAC** identifie une interface au niveau liaison sur un réseau local.

Modèle TCP/IP en couches (vue usuelle) : accès réseau, Internet/IP, transport (TCP/UDP), application (HTTP, DNS…). **TCP** fournit un transport fiable et ordonné ; **UDP** est léger, sans garantie intégrée de livraison/ordre. **DNS** traduit un nom de domaine en information d'adressage. Un routeur relie des réseaux ; un commutateur Ethernet relie des équipements d'un même réseau local.

## Routage, RIP et OSPF

Le **routage** choisit un chemin de réseau en réseau. Une table de routage associe destination/préfixe, prochain saut (next hop) et interface/coût. Un **algorithme de routage** calcule les routes à partir de la topologie et des coûts.

- **RIP** (*Routing Information Protocol*) : protocole à vecteur de distance ; métrique fondée sur le nombre de sauts, maximum historique de 15 sauts (16 = injoignable). Échanges périodiques de routes, convergence modeste, adapté aux petits réseaux.
- **OSPF** (*Open Shortest Path First*) : protocole à état de liens ; diffuse l'état des liens, construit une vue de la topologie puis calcule les plus courts chemins (algorithme de Dijkstra), avec coûts configurables. Convergence généralement plus rapide et meilleure adaptation aux réseaux plus grands.
- **RIP** partage principalement des distances et directions ; **OSPF** partage l'état topologique. Tous deux sont des protocoles de routage interne (IGP).

## Vocabulaire

**Hôte**, **interface**, **adresse IP**, **IPv4**, **préfixe/CIDR**, **masque**, **adresse MAC**, **paquet**, **protocole**, **routeur**, **commutateur**, **passerelle**, **table de routage**, **prochain saut**, **métrique**, **saut**, **convergence**, **vecteur de distance**, **état de liens**, **TCP**, **UDP**, **DNS**, **HTTP**, **IGP**.

## Réflexes bac

Distinguer adressage local et routage ; lire la destination la plus spécifique dans une table ; additionner les coûts d'un chemin et comparer les routes. Pour RIP compter les sauts ; pour OSPF comparer les coûts de liens. Ne pas attribuer à TCP ou UDP une fonction de chiffrement.
