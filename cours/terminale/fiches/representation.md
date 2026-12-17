# Représentation de l'information

> Fiche synthétique complémentaire. Les largeurs et conventions de représentation sont à lire dans l'énoncé.

## Binaire et entiers

Un bit prend 0 ou 1 ; un octet contient 8 bits. En base 2, les positions valent des puissances de 2 : $101101_2 = 32+8+4+1 = 45_{10}$. Pour convertir un entier positif en binaire, divisions successives par 2 et lecture des restes de bas en haut. Avec $n$ bits non signés, valeurs de 0 à $2^n-1$.

Les entiers signés sont souvent représentés en **complément à deux**. Sur $n$ bits, l'intervalle est $[-2^{n-1}, 2^{n-1}-1]$ ; le bit de poids fort contribue négativement. Ne pas confondre débordement (résultat hors intervalle représentable) et erreur mathématique.

## Texte, image et son

- Texte : une **table de codage** associe des nombres aux caractères. ASCII est limité ; Unicode définit des points de code ; UTF-8 est un encodage variable très répandu.
- Image matricielle : pixels disposés en lignes/colonnes ; résolution = dimensions en pixels ; profondeur de couleur = nombre de bits par pixel. Sans compression, taille approximative = largeur × hauteur × bits/pixel (hors en-tête).
- Son numérique : échantillonnage à intervalles réguliers. **Fréquence d'échantillonnage** (Hz), **quantification** (nombre de bits par échantillon), nombre de canaux et durée déterminent la taille approximative. Un échantillonnage plus fréquent/représentation plus précise augmente données et fidélité potentielle.

## Logique et portes

Une variable booléenne vaut vrai ou faux. Opérateurs : NON (`not`), ET (`and`), OU (`or`). ET est vrai seulement si les deux entrées sont vraies ; OU inclusif est vrai si au moins une entrée est vraie. Les portes logiques réalisent ces opérations en matériel. Une table de vérité énumère les résultats pour toutes les combinaisons d'entrées.

## Vocabulaire

**Bit**, **octet**, **binaire**, **base**, **poids d'un bit**, **entier non signé/signé**, **complément à deux**, **débordement**, **caractère**, **point de code**, **ASCII**, **Unicode**, **UTF-8**, **pixel**, **résolution**, **profondeur de couleur**, **échantillonnage**, **fréquence**, **quantification**, **canal**, **booléen**, **porte logique**, **table de vérité**.

## Réflexes bac

Indiquer la largeur en bits et le caractère signé ou non ; annoter les puissances de 2 pour les conversions ; préciser les unités (Hz, pixels, secondes) ; distinguer fréquence d'échantillonnage et nombre de bits par échantillon.
