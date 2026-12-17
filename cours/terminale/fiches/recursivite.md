# Récursivité

> Fiche complémentaire de révision — vérifier les méthodes spécifiques travaillées en classe.

## Fonction récursive

Une fonction est récursive si elle s'appelle elle-même. Toute récursion correcte comporte :
1. un ou plusieurs **cas de base**, résolus sans appel récursif ;
2. un **cas récursif**, qui réduit le problème et progresse vers un cas de base.

Exemple : `somme(n) = 0` si `n == 0`, sinon `n + somme(n-1)`. La mesure (ici $n$) doit diminuer et atteindre la base : c'est la terminaison. Chaque appel crée un **cadre d'appel** (paramètres, variables locales, adresse de reprise) empilé sur la pile d'exécution. Une récursion profonde peut dépasser la limite de pile.

## Vocabulaire

**Récursion** : définition faisant appel à elle-même ; **cas de base** : arrêt direct ; **appel récursif** : appel sur un sous-problème ; **profondeur** : nombre d'appels simultanés ; **cadre d'appel** : paramètres, variables locales et adresse de reprise ; **pile d'exécution** : mémoire des appels actifs ; **terminaison** : propriété selon laquelle le calcul finit.

## Réflexes bac

Tracer les appels du plus petit cas vers le résultat ; vérifier précisément l'égalité du cas de base et le progrès vers celui-ci. Pour prouver la correction, raisonner sur la taille du problème (récurrence) ; comparer récursion et itération pour la mémoire.
