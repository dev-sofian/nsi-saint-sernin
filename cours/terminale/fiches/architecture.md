# Architectures matérielles, SoC et systèmes d'exploitation

> Fiche complémentaire de révision, ciblant composants, processus et ressources.

## Composants d'un ordinateur

- **Processeur (CPU)** : exécute les instructions. L'**unité de contrôle** décode/ordonnance ; l'**UAL** réalise opérations arithmétiques et logiques ; les **registres** sont de très petites mémoires très rapides.
- **Mémoire vive (RAM)** : mémoire de travail volatile, adressable ; son contenu disparaît sans alimentation. Le **stockage** (SSD/disque) est non volatil, plus persistant et généralement plus lent.
- **Bus** : voies de communication des données, adresses et commandes ; **périphériques** : entrées, sorties ou entrées-sorties.
- **SoC** (*System on a Chip*) : intégration sur une même puce de plusieurs composants (CPU, GPU, contrôleurs, parfois mémoire/radio). Avantages : compacité et consommation potentiellement réduite ; compromis : dissipation thermique, évolutivité et partage des ressources.

Cycle simplifié : chercher l'instruction en mémoire, la décoder, exécuter, puis passer à la suivante (cycle *fetch-decode-execute*). Une instruction manipule données et adresses selon l'architecture.

## Système d'exploitation et processus

Le **système d'exploitation (OS)** fait interface entre programmes et matériel ; il gère fichiers, mémoire, périphériques, utilisateurs et processus. Un **programme** est un fichier/instructions ; un **processus** est une instance en cours d'exécution, avec état, mémoire et ressources. Un même programme peut avoir plusieurs processus.

Le **scheduler/ordonnanceur** répartit le temps processeur. États courants : prêt, en exécution, bloqué/en attente, terminé. Un **thread** (fil d'exécution) partage généralement l'espace mémoire de son processus. La **concurrence** alterne ou coordonne les tâches ; le **parallélisme** exécute effectivement plusieurs tâches simultanément sur plusieurs unités.

Ressources gérées : temps CPU, mémoire vive, fichiers, périphériques, accès réseau. Une **interruption** signale un événement au processeur. La **mémoire virtuelle** donne à chaque processus un espace d'adresses abstrait ; pagination et protection isolent les espaces.

## Vocabulaire

**CPU**, **UAL**, **registre**, **RAM**, **mémoire volatile/non volatile**, **bus**, **périphérique**, **SoC**, **instruction**, **système d'exploitation**, **processus**, **PID**, **état**, **ordonnanceur**, **thread**, **interruption**, **mémoire virtuelle**, **concurrence**, **parallélisme**, **ressource**, **système embarqué**.

## Réflexes bac

Ne pas confondre programme et processus, RAM et stockage, concurrence et parallélisme. Pour un ordonnancement, suivre l'état et le temps CPU de chaque processus ; pour un SoC, citer intégration et compromis plutôt qu'une simple liste de composants.
