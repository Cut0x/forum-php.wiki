# Panel de moderation

Le panel de moderation est accessible sur `/moderation`, pour les comptes ayant le role `moderator` ou `admin` (voir [Compte administrateur](Compte-administrateur)). Comme le panel admin, toutes les actions sont dynamiques (AJAX), sans rechargement de page.

Ce panel est independant du panel admin : un moderateur y a acces sans pour autant avoir acces aux reglages du site, au theme ou a la gestion des roles.

## Vue d'ensemble (`/moderation`)

Tableau de bord d'accueil du panel de moderation.

## Signalements (`/moderation/reports`)

File d'attente des signalements de sujets et de messages effectues par les utilisateurs, avec trois onglets :

- En attente : signalements a traiter.
- Traites : signalements resolus par un moderateur.
- Rejetes : signalements ecartes par un moderateur.

Pour chaque signalement en attente, le moderateur peut consulter le contenu signale, le motif du signalement, une eventuelle note laissee par l'utilisateur qui a signale, puis choisir de le traiter ou de le rejeter. L'auteur du signalement est notifie de la decision.

## Actions sur les sujets

Les actions de moderation sur un sujet sont directement accessibles depuis la page du sujet concerne (pas depuis le panel de moderation lui-meme), pour les comptes moderateur et administrateur :

- Verrouiller / deverrouiller un sujet (empeche ou autorise a nouveau les reponses).
- Epingler / desepingler un sujet.
- Deplacer un sujet vers une autre categorie.
- Supprimer un sujet ou un message individuel.

## Utilisateurs (`/moderation/users`)

Recherche et liste des utilisateurs, avec pour chacun :

- L'envoi d'un avertissement, accompagne d'un motif. L'utilisateur est notifie.
- La suspension temporaire du compte, avec un motif et une duree en jours. Pendant la suspension, l'utilisateur ne peut plus publier de sujets ni de messages.
- La levee anticipee d'une suspension en cours.

Le nombre d'avertissements recus par chaque utilisateur est affiche directement dans la liste.

## Journal de moderation (`/moderation/log`)

Historique en lecture seule de toutes les actions de moderation effectuees (verrouillages, suspensions, avertissements, resolutions de signalements, etc.), avec le moderateur responsable et la date de chaque action. Ce journal permet la tracabilite des decisions de moderation.
