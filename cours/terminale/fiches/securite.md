# Sécurisation des communications et chiffrement

> Fiche complémentaire de culture et révision. Le chiffrement ne remplace ni mises à jour, ni contrôle d'accès, ni sauvegardes.

## Objectifs de sécurité

- **Confidentialité** : seules les personnes autorisées peuvent lire.
- **Intégrité** : détecter toute modification non autorisée.
- **Authentification** : vérifier l'identité d'une partie.
- **Disponibilité** : service accessible aux utilisateurs autorisés.
- **Non-répudiation** : éléments permettant d'attribuer une action (selon le dispositif et le contexte juridique).

## Chiffrement et clés

Le **chiffrement symétrique** utilise la même clé secrète pour chiffrer et déchiffrer : rapide, mais nécessite de partager la clé sans l'exposer. Le **chiffrement asymétrique** utilise une paire liée : clé publique (diffusée) et clé privée (gardée secrète). Un message chiffré avec la clé publique du destinataire est déchiffrable par sa clé privée.

Une **fonction de hachage cryptographique** produit une empreinte de taille fixe ; elle est conçue pour rendre difficile la reconstruction du message ou la recherche de collisions. Le hachage seul n'est pas du chiffrement et ne permet pas de retrouver le texte initial. Un **MAC/HMAC** authentifie l'intégrité avec un secret partagé. Une **signature numérique** est produite avec la clé privée du signataire et vérifiée avec sa clé publique : intégrité et authentification, pas confidentialité à elle seule.

## Établir une communication sûre

TLS (utilisé par HTTPS) authentifie notamment le serveur avec un **certificat** lié à une identité par une **autorité de certification** ; la négociation établit des clés de session, ensuite utilisées par un chiffrement symétrique efficace. Vérifier certificat, nom de domaine et chaîne de confiance est essentiel. Le **phishing** cherche à tromper l'utilisateur ; un **pare-feu** filtre des communications ; le contrôle d'accès limite les actions selon des droits.

## Vocabulaire

**Cryptographie**, **chiffrement**, **déchiffrement**, **clé secrète**, **clé publique/privée**, **symétrique/asymétrique**, **hachage/empreinte**, **collision**, **MAC/HMAC**, **signature numérique**, **certificat**, **autorité de certification**, **TLS**, **HTTPS**, **authentification**, **confidentialité**, **intégrité**, **phishing**, **pare-feu**, **secret de session**.

## Réflexes bac

Associer chaque mécanisme à son objectif ; ne pas confondre hash et chiffrement, signature et confidentialité, certificat et clé privée. La clé privée ne se partage jamais ; le chiffrement avec une clé publique n'authentifie pas nécessairement l'expéditeur.
