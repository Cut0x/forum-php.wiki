# Forum PHP - Documentation

Bienvenue dans la documentation du projet Forum PHP.

Forum PHP est un forum communautaire construit avec Laravel, Tailwind CSS et Alpine.js. Le projet fournit un forum public (categories, sujets, messages, votes, badges, notifications), un panel d'administration complet et un panel de moderation separe, avec un systeme de signalement, d'avertissement et de suspension d'utilisateurs.

Auteur et mainteneur du projet : Loic VALENCE ([valloic.fr](https://valloic.fr)).

## Sommaire de la documentation

- [Prerequis](Prerequis)
- [Installation locale](Installation-locale)
- [Configuration](Configuration)
- [Compte administrateur](Compte-administrateur)
- [Mise en production avec Apache](Production-Apache)
- [Mise en production avec Nginx](Production-Nginx)
- [Panel Admin](Panel-Admin)
- [Panel de moderation](Panel-Moderation)
- [Licence et attribution](Licence-et-attribution)
- [Depannage](Depannage)

## Demarrage rapide

Si vous voulez juste lancer le projet en local le plus vite possible, suivez ces etapes :

1. Verifiez les [prerequis](Prerequis).
2. Suivez le guide d'[installation locale](Installation-locale).
3. Creez un [compte administrateur](Compte-administrateur).
4. Connectez-vous et explorez le [panel admin](Panel-Admin) et le [panel de moderation](Panel-Moderation).

## Stack technique

- Backend : Laravel (PHP 8.3+), MySQL/MariaDB.
- Frontend : Blade, Tailwind CSS, Alpine.js, Vite. Toutes les actions de publication, modification et suppression sont dynamiques (AJAX), sans rechargement de page.
- Rendu du contenu : Markdown (League CommonMark) avec support des mentions `@pseudo`, des emotes `:nom:` et des images.
- Images : Intervention Image pour le recadrage et le redimensionnement des avatars et des emotes.

## Licence

Ce projet est distribue sous licence Common Public Attribution License 1.0 (CPAL-1.0). Voir la page [Licence et attribution](Licence-et-attribution) pour le detail, ainsi que les fichiers `LICENSE` et `NOTICE` a la racine du depot de code.
