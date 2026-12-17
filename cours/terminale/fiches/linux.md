# Linux et ligne de commande

> Fiche mémo complémentaire. Les commandes et sorties exactes peuvent varier selon le système.

## Fichiers et chemins

Le système de fichiers forme une arborescence à partir de `/`. `~` désigne le dossier personnel, `.` le répertoire courant, `..` le parent. Un chemin **absolu** part de `/`; un chemin **relatif** part du répertoire courant. Linux distingue majuscules et minuscules.

| Commande | Fonction |
|---|---|
| `pwd`, `ls`, `ls -la` | chemin courant, lister, lister aussi les fichiers cachés avec détails |
| `cd chemin`, `mkdir dossier` | changer de répertoire, créer un dossier |
| `cat fichier`, `less fichier` | afficher, parcourir un fichier texte |
| `cp source cible`, `mv source cible` | copier, déplacer/renommer |
| `rm fichier`, `rm -r dossier` | supprimer (sans corbeille ; prudence) |
| `man commande`, `commande --help` | consulter l'aide |
| `commande > f`, `commande >> f` | rediriger en écrasant, ajouter à la fin |
| `cmd1 | cmd2` | envoyer la sortie de cmd1 à l'entrée de cmd2 |

## Droits et processus

`ls -l` affiche type puis droits du propriétaire, du groupe et des autres. `r` lire (4), `w` écrire (2), `x` exécuter (1) ; addition en octal : `chmod 750 fichier` signifie propriétaire `rwx`, groupe `r-x`, autres aucun droit. Pour un dossier, `x` permet de le traverser. `chmod` modifie les droits ; `chown` le propriétaire (droits admin requis).

Un **processus** est un programme en exécution ; `ps` liste des processus, `top` les observe, `kill PID` demande l'arrêt. Dans un shell, `Ctrl+C` interrompt généralement la commande au premier plan. `sudo` exécute une commande avec des privilèges élevés : ne pas l'utiliser sans comprendre.

## Vocabulaire

**Shell/interpréteur de commandes**, **terminal**, **commande**, **argument**, **option**, **répertoire courant**, **chemin absolu/relatif**, **arborescence**, **racine**, **redirection**, **pipe**, **permissions**, **propriétaire**, **groupe**, **processus**, **PID**, **privilège**, **administrateur**.

## Réflexes bac

Évaluer les chemins étape par étape ; distinguer `>` et `>>`, déplacement et copie ; lire les trois groupes de permissions sans les décaler ; prudence avec `rm -r` et `sudo`.
