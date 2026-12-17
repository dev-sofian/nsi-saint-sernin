# Données structurées, tables et fichiers CSV

> Fiche de révision complémentaire ; les bases relationnelles et SQL ont une fiche dédiée.

## Table et format CSV

Une **table** organise des données en **lignes** (enregistrements) et **colonnes** (champs/attributs). Chaque colonne a un nom et un domaine/type ; une ligne décrit une entité ou observation. CSV (*Comma-Separated Values*) est un format texte tabulaire : séparateur (virgule ou point-virgule selon le fichier), ligne d'en-tête facultative, guillemets pour protéger séparateurs dans une valeur. Une extension `.csv` ne garantit pas à elle seule le séparateur ni l'encodage.

En Python, `csv.DictReader` lit chaque ligne comme un dictionnaire indexé par nom de colonne. Les valeurs lues sont des chaînes : convertir explicitement nombres et dates. Utiliser `with open(..., encoding="utf-8", newline="")` pour gérer proprement fichier et encodage.

## Qualité et données personnelles

**Métadonnées** : données qui décrivent un jeu (source, date, format, unités). Vérifier unités, valeurs manquantes, doublons et cohérence. **Anonymisation** retire le lien avec une personne, mais les croisements peuvent permettre une ré-identification ; **pseudonymisation** remplace les identifiants mais reste réversible avec une information supplémentaire.

## Vocabulaire

**Donnée**, **information**, **table**, **enregistrement/tuple**, **champ/attribut**, **schéma**, **domaine**, **CSV**, **délimiteur**, **en-tête**, **encodage**, **valeur manquante**, **métadonnée**, **anonymisation**, **pseudonymisation**, **donnée personnelle**.

## Réflexes bac

Lire l'en-tête et repérer le délimiteur avant de traiter le fichier ; ne pas supposer que les nombres lus sont déjà des nombres ; filtrer ou agréger en explicitant la condition et la colonne concernée.
