# Le Web et les échanges client-serveur

> Fiche synthétique complémentaire. Les détails d'implémentation varient ; se concentrer sur le rôle de chaque composant.

## De l'URL à la page

Le **Web** est un service utilisant Internet. Une **URL** localise une ressource : schéma (ex. `https`), nom d'hôte (domaine), chemin, éventuellement paramètres. Le **DNS** résout le nom d'hôte vers une adresse IP. Le navigateur (**client**) envoie une requête HTTP(S) à un **serveur** ; celui-ci répond avec un code d'état, des en-têtes et éventuellement un corps (HTML, image, JSON…). HTTP est un protocole applicatif sans état par défaut ; HTTPS ajoute la protection TLS.

- **HTML** décrit la structure et le contenu (titres, liens, formulaires) ; **CSS** décrit la présentation ; **JavaScript** peut rendre la page interactive côté client.
- Méthodes HTTP : `GET` demande une ressource ; `POST` transmet des données (par exemple un formulaire). Le choix de méthode ne suffit pas à lui seul à garantir confidentialité ou sécurité.
- Un **cookie** est une petite donnée conservée par le navigateur et renvoyée selon des règles de domaine/chemin ; il peut maintenir une session. Ne pas y mettre un secret non protégé.
- **API** : interface d'échange entre programmes ; souvent une ressource renvoie du JSON. Le navigateur ne doit pas être considéré comme un environnement de confiance pour décider seul des droits.

## Architecture et sécurité

Le navigateur interprète HTML, applique CSS et exécute JavaScript dans une **zone d'origine** (origine = schéma, hôte, port). La politique de même origine limite certains accès entre sites ; CORS permet au serveur d'indiquer quelles origines sont autorisées à lire certaines réponses. Une page doit échapper/nettoyer les textes non fiables avant de les interpréter en HTML pour prévenir les injections de script (XSS). Les données sensibles se transmettent uniquement par HTTPS et les droits sont vérifiés côté serveur.

## Vocabulaire

**Web**, **Internet**, **client**, **serveur**, **requête**, **réponse**, **URL**, **nom de domaine**, **DNS**, **HTTP**, **HTTPS**, **méthode GET/POST**, **code d'état**, **HTML**, **CSS**, **JavaScript**, **API**, **JSON**, **cookie**, **session**, **origine**, **CORS**, **XSS**.

## Réflexes bac

Suivre la chaîne navigateur → DNS → adresse IP → serveur → réponse ; distinguer URL, nom de domaine et IP. Identifier les rôles HTML/CSS/JavaScript et client/serveur. Ne pas confondre POST et chiffrement, cookie et mot de passe, ni validation d'interface et contrôle d'accès serveur.
