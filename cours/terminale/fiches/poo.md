# Programmation orientée objet

> Fiche complémentaire — suivre exactement les conventions de nommage et de construction vues en classe.

## Notions et syntaxe

```python
class Compteur:
    def __init__(self, valeur=0):
        self.valeur = valeur

    def incrementer(self):
        self.valeur += 1
```

Une **classe** définit un modèle ; un **objet** (ou instance) est créé à partir de cette classe. Un **attribut** stocke un état ; une **méthode** est une fonction définie dans la classe. `__init__` initialise l'instance ; `self` désigne l'objet courant et est transmis automatiquement lors d'un appel comme `c.incrementer()`.

L'**encapsulation** regroupe état et opérations dans une abstraction. Une **interface** expose les opérations utiles et masque les détails de représentation. Une classe peut **hériter** d'une autre ; une méthode redéfinie peut spécialiser le comportement.

## Vocabulaire

**Classe**, **instance/objet**, **constructeur/initialiseur**, **attribut d'instance**, **attribut de classe**, **méthode**, **self**, **état**, **comportement**, **encapsulation**, **interface**, **abstraction**, **héritage**, **classe mère/superclasse**, **classe fille/sous-classe**, **redéfinition**.

## Réflexes bac

Distinguer appel `objet.methode(arg)` et définition `def methode(self, arg)`. Suivre comment `self.attribut` évolue ; une méthode qui modifie l'objet n'a pas forcément de valeur de retour. Pour la composition, préciser qu'un objet peut contenir/référencer d'autres objets.
