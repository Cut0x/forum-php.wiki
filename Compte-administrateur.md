# Compte administrateur

Forum PHP gere trois roles utilisateur : `member` (membre, par defaut a l'inscription), `moderator` (acces au panel de moderation) et `admin` (acces au panel de moderation et au panel d'administration).

## Creer ou promouvoir un administrateur

Une commande Artisan dediee permet de creer un compte administrateur ou de promouvoir un compte existant :

```bash
php artisan app:create-admin
```

La commande vous demande une adresse email :

- Si aucun compte n'existe avec cet email, un nouveau compte est cree directement avec le role administrateur (un mot de passe vous sera demande).
- Si un compte existe deja avec cet email, il est simplement promu au role administrateur.

Cette commande est le seul moyen de creer le tout premier administrateur, puisque aucun compte n'a encore acces au panel `/admin` a l'installation initiale.

## Gerer les roles ensuite

Une fois qu'au moins un compte administrateur existe, vous pouvez changer le role de n'importe quel utilisateur directement depuis l'interface, dans `/admin/users` :

1. Connectez-vous avec un compte administrateur.
2. Ouvrez le panel admin, puis la section Utilisateurs.
3. Selectionnez le nouveau role (membre, moderateur ou administrateur) dans la liste deroulante en face de l'utilisateur concerne, et validez.

Le changement est applique immediatement, sans rechargement de page.

## Difference entre moderateur et administrateur

- Un moderateur a acces au panel `/moderation` : file de signalements, verrouillage/epinglage/deplacement de sujets, suppression de messages, avertissements et suspensions d'utilisateurs, journal des actions de moderation.
- Un administrateur a acces au panel `/moderation` ainsi qu'au panel `/admin` : reglages du site, theme, categories, footer, badges, emotes, et gestion des roles des autres utilisateurs.

Voir [Panel Admin](Panel-Admin) et [Panel de moderation](Panel-Moderation) pour le detail de chaque panel.
