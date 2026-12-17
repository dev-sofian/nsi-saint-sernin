# Bases de données relationnelles et SQL — cours détaillé

> Fiche complémentaire pour réviser. Les noms de tables/colonnes et le dialecte SQL varient selon les sujets : s'appuyer d'abord sur le schéma et les conventions donnés dans l'énoncé.

## 1. Modèle relationnel : le vocabulaire

Une base relationnelle contient des **relations**, généralement représentées par des tables. Une ligne est un **tuple** (ou enregistrement) ; une colonne est un **attribut** (ou champ). Le **schéma** indique les attributs et leurs domaines/types.

Exemple de schéma utilisé dans cette fiche :

```text
Eleve(id_eleve, nom, prenom, age, id_classe, email)
Classe(id_classe, nom_classe, salle)
Note(id_note, id_eleve, matiere, valeur)
```

- `id_eleve`, `id_classe` et `id_note` sont des **clés primaires** : chaque valeur identifie une ligne, sans doublon ni valeur absente.
- `Eleve.id_classe` est une **clé étrangère** qui référence `Classe.id_classe` ; `Note.id_eleve` référence `Eleve.id_eleve`.
- Une clé étrangère matérialise un lien et contribue à l'**intégrité référentielle** : elle ne doit pas référencer une ligne inexistante, sauf règle particulière du schéma.
- `NULL` signifie qu'une valeur est inconnue, absente ou non applicable. Ce n'est ni le nombre zéro, ni une chaîne vide.

Un **SGBD** (système de gestion de base de données) crée les tables, exécute les requêtes, contrôle les accès et contribue à la cohérence, à la persistance et aux accès simultanés aux données.

## 2. Lire des données : SELECT et FROM

Une requête de consultation commence généralement par `SELECT`, qui choisit les colonnes à afficher, puis `FROM`, qui indique la table source :

```sql
SELECT nom, prenom
FROM Eleve;
```

Le résultat est une table temporaire contenant les colonnes demandées. `SELECT *` demande toutes les colonnes ; c'est pratique pour explorer un petit exemple, mais il vaut mieux nommer les colonnes utiles dans une vraie requête.

```sql
-- Afficher toutes les colonnes de la table Classe
SELECT *
FROM Classe;
```

Une requête SQL se termine souvent par `;`. Les mots-clés sont généralement insensibles à la casse (`SELECT` et `select` fonctionnent pareil), mais les règles sur les noms dépendent du SGBD. Une requête ne modifie pas la table : elle produit un résultat.

## 3. Ajouter des lignes : INSERT INTO et VALUES

`INSERT INTO` ajoute un ou plusieurs enregistrements. La liste de colonnes nommée après la table précise l'ordre des valeurs de `VALUES` :

```sql
INSERT INTO Classe (id_classe, nom_classe, salle)
VALUES (1, 'TG1', 'B12');
```

Les valeurs doivent correspondre aux colonnes, dans le même ordre et avec des types compatibles. Les textes sont entourés d'apostrophes ; les nombres ne le sont pas. On peut ajouter plusieurs lignes avec une liste de parenthèses séparées par des virgules :

```sql
INSERT INTO Eleve (id_eleve, nom, prenom, age, id_classe, email)
VALUES
    (101, 'Martin', 'Lina', 17, 1, 'lina@example.fr'),
    (102, 'Bernard', 'Noé', 18, 1, NULL);
```

L'ordre des colonnes explicite est important : il évite de dépendre de l'ordre interne de la table. Une clé primaire déjà utilisée ou une clé étrangère invalide peut faire échouer l'insertion. `VALUES` fournit des données ; il ne remplace pas `SELECT` pour consulter les lignes.

## 4. Filtrer des lignes : WHERE

`WHERE` conserve seulement les lignes satisfaisant une condition. Il s'applique avant le tri et avant le regroupement :

```sql
SELECT nom, age
FROM Eleve
WHERE age >= 18;
```

Comparaisons courantes : `=`, `<>` (différent), `<`, `<=`, `>`, `>=`. On peut combiner les conditions avec `AND`, `OR` et `NOT`. `AND` est prioritaire sur `OR` dans SQL ; utiliser des parenthèses pour rendre l'intention claire :

```sql
SELECT nom, age, id_classe
FROM Eleve
WHERE age >= 18 AND (id_classe = 1 OR id_classe = 2);
```

`BETWEEN a AND b` inclut les deux bornes ; `IN (...)` teste l'appartenance à une liste :

```sql
SELECT nom, age
FROM Eleve
WHERE age BETWEEN 16 AND 18;

SELECT nom, id_classe
FROM Eleve
WHERE id_classe IN (1, 3, 5);
```

## 5. Rechercher un motif : LIKE et le caractère %

`LIKE` compare une chaîne à un **motif**. Le caractère `%` remplace zéro, un ou plusieurs caractères. Il ne faut pas le confondre avec le caractère `_`, qui remplace exactement un caractère.

| Motif | Signification | Exemple avec `Martin` |
|---|---|---|
| `'str'` | texte exactement égal à `str` | ne correspond qu'à `str` |
| `'str%'` | commence par `str` | `strasbourg`, `str-01` |
| `'%str'` | se termine par `str` | `monstr`, `abcstr` |
| `'%str%'` | contient `str` n'importe où | `monstre`, `astro` |

Exemples sur la colonne `nom` :

```sql
-- Nom exactement égal à Martin
SELECT nom FROM Eleve WHERE nom LIKE 'Martin';

-- Nom qui commence par Mar
SELECT nom FROM Eleve WHERE nom LIKE 'Mar%';

-- Nom qui se termine par ard
SELECT nom FROM Eleve WHERE nom LIKE '%ard';

-- Nom qui contient la suite art
SELECT nom FROM Eleve WHERE nom LIKE '%art%';
```

La sensibilité aux majuscules/minuscules dépend du SGBD et de sa collation. Si le texte recherché contient `%` ou `_` comme caractère littéral, il faut l'échapper selon les règles du SGBD.

## 6. Renommer une colonne dans le résultat : AS

`AS` donne un **alias**, c'est-à-dire un nom temporaire à une colonne ou à une table. Il ne renomme pas la colonne dans la base.

```sql
SELECT nom AS nom_eleve, age AS age_en_annees
FROM Eleve;
```

Alias souvent utile avec les calculs et les agrégats :

```sql
SELECT id_classe AS classe, COUNT(*) AS effectif
FROM Eleve
GROUP BY id_classe;
```

Selon le SGBD, `AS` est parfois facultatif pour un alias, mais l'écrire rend la requête plus lisible. Les alias peuvent être affichés comme en-têtes dans le résultat.

## 7. Trier : ORDER BY, ASC et DESC

`ORDER BY` trie les lignes du résultat. `ASC` signifie croissant (valeur par défaut) ; `DESC` signifie décroissant :

```sql
SELECT nom, age
FROM Eleve
ORDER BY nom ASC;

SELECT nom, age
FROM Eleve
ORDER BY age DESC;
```

On peut utiliser plusieurs critères : le second départage les égalités sur le premier.

```sql
SELECT nom, prenom, age
FROM Eleve
ORDER BY nom ASC, prenom ASC, age DESC;
```

L'ordre logique de lecture usuel est `SELECT ... FROM ... WHERE ... ORDER BY ...`. Le tri n'affecte pas les données stockées, seulement l'ordre des lignes renvoyées.

## 8. Relier des tables : FROM, JOIN et ON

Une **jointure** associe des lignes de tables liées. `JOIN` indique la table à relier ; `ON` donne la condition de correspondance, souvent l'égalité entre une clé étrangère et une clé primaire :

```sql
SELECT Eleve.nom, Eleve.prenom, Classe.nom_classe
FROM Eleve
JOIN Classe ON Eleve.id_classe = Classe.id_classe;
```

Pour chaque élève, le SGBD cherche la classe dont l'identifiant correspond. Les colonnes sont préfixées par le nom de la table (`Eleve.nom`) afin de lever les ambiguïtés si plusieurs tables ont un attribut `nom`.

On peut aussi donner des alias de table avec `AS` :

```sql
SELECT e.nom, c.nom_classe, c.salle
FROM Eleve AS e
JOIN Classe AS c ON e.id_classe = c.id_classe;
```

`JOIN` seul désigne généralement une jointure interne (`INNER JOIN`) : seules les lignes ayant une correspondance des deux côtés apparaissent. Une jointure externe, par exemple `LEFT JOIN`, conserve aussi les lignes de gauche sans correspondance et remplit alors les colonnes manquantes de droite par `NULL` ; utiliser le type de jointure demandé par le sujet.

## 9. Calculer des statistiques : COUNT, SUM, AVG, MIN, MAX

Les fonctions d'agrégation calculent une valeur à partir de plusieurs lignes :

- `COUNT(*)` compte les lignes ; `COUNT(colonne)` compte les valeurs non-`NULL` de cette colonne.
- `SUM(colonne)` calcule une somme numérique.
- `AVG(colonne)` calcule une moyenne numérique.
- `MIN(colonne)` et `MAX(colonne)` donnent respectivement la plus petite et la plus grande valeur.

Exemples :

```sql
-- Nombre total de lignes dans Eleve
SELECT COUNT(*) AS nombre_eleves
FROM Eleve;

-- Statistiques sur les notes
SELECT COUNT(valeur) AS nombre_notes,
       SUM(valeur) AS somme_notes,
       AVG(valeur) AS moyenne,
       MIN(valeur) AS note_minimale,
       MAX(valeur) AS note_maximale
FROM Note;
```

Les valeurs `NULL` ne participent généralement pas à `SUM`, `AVG`, `MIN` et `MAX` ; `COUNT(colonne)` les ignore aussi, alors que `COUNT(*)` compte bien la ligne. Le résultat d'un agrégat sans ligne correspondante peut être `NULL` pour certaines fonctions.

## 10. Regrouper : GROUP BY puis HAVING

`GROUP BY` fabrique des groupes de lignes ayant la même valeur pour un ou plusieurs attributs. Les agrégats sont ensuite calculés séparément dans chaque groupe.

```sql
-- Une ligne de résultat par classe, avec son effectif
SELECT id_classe, COUNT(*) AS effectif
FROM Eleve
GROUP BY id_classe;
```

Quand on utilise `GROUP BY`, les colonnes affichées avec les agrégats doivent être regroupées ou calculées par un agrégat (règles détaillées selon le SGBD). `HAVING` filtre les **groupes** après leur création, notamment selon un résultat agrégé :

```sql
-- Ne conserver que les classes ayant au moins 10 élèves
SELECT id_classe, COUNT(*) AS effectif
FROM Eleve
GROUP BY id_classe
HAVING COUNT(*) >= 10
ORDER BY effectif DESC;
```

Différence importante :

- `WHERE` filtre les lignes **avant** le regroupement ;
- `HAVING` filtre les groupes **après** le regroupement.

Exemple : calculer la moyenne des notes supérieures ou égales à 10 dans chaque matière, puis ne garder que les matières dont la moyenne dépasse 14 :

```sql
SELECT matiere, AVG(valeur) AS moyenne
FROM Note
WHERE valeur >= 10
GROUP BY matiere
HAVING AVG(valeur) > 14;
```

## 11. Modifier des lignes : UPDATE et SET

`UPDATE` modifie des lignes existantes ; `SET` précise les nouvelles valeurs. `WHERE` est essentiel pour limiter les lignes modifiées :

```sql
UPDATE Eleve
SET age = 18
WHERE id_eleve = 101;
```

On peut modifier plusieurs colonnes à la fois :

```sql
UPDATE Eleve
SET age = 18,
    email = 'lina.martin@example.fr'
WHERE id_eleve = 101;
```

Sans `WHERE`, **toutes les lignes** de la table sont modifiées. Avant une requête de modification, écrire d'abord un `SELECT` avec la même condition pour vérifier quelles lignes seront touchées :

```sql
SELECT id_eleve, nom, age
FROM Eleve
WHERE id_classe = 2;

UPDATE Eleve
SET age = age + 1
WHERE id_classe = 2;
```

`SET age = age + 1` calcule la nouvelle valeur à partir de l'ancienne. `UPDATE` ne crée pas une nouvelle ligne ; pour cela, utiliser `INSERT INTO ... VALUES ...`.

## 12. Tester une valeur absente : IS NULL

`NULL` représente une information inconnue/absente. On ne teste pas cette valeur avec `= NULL` ou `<> NULL` ; on utilise `IS NULL` et `IS NOT NULL` :

```sql
-- Élèves dont l'adresse électronique n'est pas renseignée
SELECT nom, prenom
FROM Eleve
WHERE email IS NULL;

-- Élèves pour lesquels on connaît l'adresse électronique
SELECT nom, email
FROM Eleve
WHERE email IS NOT NULL;
```

Une comparaison avec `NULL` ne donne pas vrai ou faux comme une comparaison habituelle : son résultat est inconnu. C'est pourquoi `WHERE email = NULL` ne sélectionne pas les lignes attendues.

## 13. Requête dans une requête : sous-requête

Une **sous-requête** est une requête placée à l'intérieur d'une autre. Elle est entourée de parenthèses. La requête interne peut fournir une valeur utilisée par la requête externe.

### Sous-requête qui renvoie une seule valeur

La forme demandée est adaptée si la sous-requête renvoie **une seule valeur** (par exemple parce que `AUTRE.ID` est une clé primaire et que le filtre identifie une seule ligne) :

```sql
SELECT *
FROM TABLE_PRINCIPALE
WHERE ID_AUTRE = (
    SELECT ID
    FROM AUTRE
    WHERE nom = 'Cible'
);
```

Lecture : chercher d'abord l'identifiant `ID` de la ligne `AUTRE` dont le nom vaut `Cible`, puis sélectionner les lignes de `TABLE_PRINCIPALE` dont `ID_AUTRE` vaut cet identifiant.

Exemple avec le schéma de cette fiche : trouver les élèves de la classe appelée `TG1` :

```sql
SELECT nom, prenom
FROM Eleve
WHERE id_classe = (
    SELECT id_classe
    FROM Classe
    WHERE nom_classe = 'TG1'
);
```

Si la requête interne renvoie plusieurs lignes, l'opérateur `=` n'est pas adapté dans la plupart des SGBD. On peut utiliser `IN` pour comparer à une liste de résultats :

```sql
SELECT nom, prenom
FROM Eleve
WHERE id_classe IN (
    SELECT id_classe
    FROM Classe
    WHERE salle LIKE 'B%'
);
```

`EXISTS` permet de tester l'existence d'au moins une ligne correspondante. Une sous-requête peut aussi être corrélée à la requête externe ; dans ce cas elle utilise une colonne de cette dernière. Lire soigneusement les alias et les portées des noms.

## 14. Ordre logique d'une requête et méthode de lecture

Même si on écrit `SELECT` en premier, une requête simple se comprend souvent dans cet ordre :

1. `FROM` / `JOIN` : quelles tables et quelles liaisons ?
2. `WHERE` : quelles lignes sont conservées ?
3. `GROUP BY` : comment former les groupes ?
4. `HAVING` : quels groupes garder ?
5. `SELECT` : quelles colonnes ou expressions afficher ?
6. `ORDER BY` : dans quel ordre présenter le résultat ?

Pour résoudre une question de bac : relever les colonnes demandées, repérer la table source, identifier les clés, traduire les filtres, ajouter les jointures et agrégats nécessaires, puis vérifier les cas `NULL` et les doublons.

## 15. Vocabulaire à mémoriser

**Base de données**, **SGBD**, **relation/table**, **tuple/enregistrement**, **attribut/colonne**, **schéma**, **domaine**, **clé primaire**, **clé étrangère**, **intégrité référentielle**, **requête**, **projection** (choisir des colonnes), **sélection** (filtrer des lignes), **jointure**, **condition de jointure**, **alias**, **agrégat**, **groupe**, **sous-requête**, **valeur NULL**, **motif**, **wildcard/caractère générique**, **mise à jour**.

## Pièges classiques

- Oublier la condition `ON` d'une jointure : risque de combiner chaque ligne avec toutes les lignes de l'autre table.
- Utiliser `HAVING` à la place de `WHERE` pour un filtre ordinaire sur les lignes.
- Tester `NULL` avec `= NULL` au lieu de `IS NULL`.
- Confondre `COUNT(*)` et `COUNT(colonne)` quand il existe des `NULL`.
- Oublier `WHERE` dans `UPDATE` : toutes les lignes changeraient.
- Utiliser `=` avec une sous-requête susceptible de renvoyer plusieurs lignes ; préférer `IN` dans ce cas.
- Supposer qu'une requête est triée sans `ORDER BY` : SQL ne garantit pas l'ordre sans tri explicite.
