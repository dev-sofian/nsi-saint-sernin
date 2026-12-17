# Bases de données relationnelles, SGBD et SQL

> Fiche complémentaire pour le bac ; tester toute requête sur le schéma donné dans le sujet.

## Modèle relationnel

Une base relationnelle est composée de **relations** (tables). Une ligne est un **tuple** (enregistrement), une colonne un **attribut**. Le **schéma** précise noms et domaines des attributs. Une **clé primaire** identifie chaque tuple de façon unique et non nulle ; une **clé étrangère** référence la clé primaire d'une autre table et assure une liaison. L'**intégrité référentielle** interdit une référence vers une ligne inexistante. La **cardinalité** décrit ici souvent le nombre de lignes (attention : le mot peut aussi désigner une multiplicité de relation).

Un **SGBD** (système de gestion de base de données) permet de définir, interroger et modifier les données ; il gère accès concurrents, droits, cohérence, sauvegarde et reprise. Le modèle relationnel limite les redondances en répartissant les informations dans des tables reliées par des clés.

## SQL essentiel

```sql
SELECT nom, age
FROM Eleve
WHERE age >= 17
ORDER BY nom;
```

```sql
SELECT classe, COUNT(*) AS effectif
FROM Eleve
GROUP BY classe
HAVING COUNT(*) >= 10;
```

- `SELECT` choisit les colonnes ; `FROM` les tables ; `WHERE` filtre les lignes ; `ORDER BY` trie (`ASC` par défaut, `DESC` décroissant).
- Jointure : `FROM Eleve JOIN Classe ON Eleve.id_classe = Classe.id`.
- Agrégats : `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`. `GROUP BY` forme les groupes ; `HAVING` filtre les groupes après agrégation. `DISTINCT` élimine les doublons.
- `INSERT INTO ... VALUES ...`, `UPDATE ... SET ... WHERE ...`, `DELETE FROM ... WHERE ...` modifient les données. Sans `WHERE`, `UPDATE`/`DELETE` peuvent toucher toutes les lignes.
- Comparaisons : `=`, `<>`, `<`, `<=`; logique `AND`, `OR`, `NOT`; motif `LIKE 'A%'`; valeurs nulles : `IS NULL`, pas `= NULL`.

## Vocabulaire

**Base de données**, **SGBD**, **relation/table**, **tuple/enregistrement**, **attribut/colonne**, **schéma**, **domaine**, **clé primaire**, **clé étrangère**, **intégrité référentielle**, **requête**, **projection** (choix des colonnes), **sélection** (filtrage des lignes), **jointure**, **agrégat**, **regroupement**, **NULL** (valeur inconnue/absente, distincte de zéro).

## Réflexes bac

Repérer les clés et l'égalité de jointure ; différencier `WHERE` de `HAVING` ; déterminer les colonnes produites et le nombre de lignes possibles ; vérifier qu'une condition évite les mises à jour ou suppressions globales.
