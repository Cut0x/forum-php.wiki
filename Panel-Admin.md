# Panel Admin

Le panel d'administration est accessible sur `/admin`, uniquement pour les comptes ayant le role `admin` (voir [Compte administrateur](Compte-administrateur)). Toutes les actions du panel (creation, modification, suppression) sont dynamiques : elles s'executent en AJAX et mettent a jour la page sans jamais la recharger.

## Vue d'ensemble

Le tableau de bord d'accueil du panel admin (`/admin`) donne un apercu rapide de l'etat du forum.

## Reglages du site (`/admin/settings`)

Permet de configurer :

- Le titre et la description du site.
- Le texte et le lien affiches dans le pied de page.
- L'activation et l'URL d'un bouton de soutien (Stripe).

## Theme (`/admin/theme`)

Permet de personnaliser l'apparence du forum sans toucher au code :

- Couleurs du mode clair (fond, surface, texte, texte attenue, couleur principale, accent).
- Couleurs du mode sombre (memes champs).
- Police (valeur CSS `font-family`).
- Plusieurs presets de couleurs preconfigures, applicables en un clic.
- Un bouton de reinitialisation qui restaure les valeurs par defaut de l'application.

Ces reglages sont appliques immediatement a tout le site, cote client comme cote serveur, via des variables CSS injectees dans le layout.

## Categories (`/admin/categories`)

Creation, modification et suppression des categories du forum, avec ordre d'affichage.

## Footer (`/admin/footer`)

Gestion des categories de liens et des liens affiches dans le pied de page du site (par exemple : liens utiles, reseaux sociaux, pages legales).

## Badges (`/admin/badges`)

Creation, modification et suppression des badges attribuables aux utilisateurs, avec upload d'une icone pour chaque badge.

## Emotes (`/admin/emotes`)

Gestion des emotes utilisables dans les messages via la syntaxe `:nom:`. Chaque emote uploadee est automatiquement recadree et redimensionnee en 64x64 pixels pour garantir un affichage uniforme et coherent dans tout le forum, quelle que soit la taille de l'image d'origine.

## Utilisateurs (`/admin/users`)

Liste de tous les utilisateurs du forum, avec pour chacun :

- Le changement de role (membre, moderateur, administrateur).
- L'attribution ou le retrait de badges.

Pour les actions de moderation a proprement parler (avertissement, suspension, signalements, verrouillage de sujets), voir le panel separe : [Panel de moderation](Panel-Moderation).
