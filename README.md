# Projet BD – Plateforme CTF (Partie 1 : MCD)

*Groupe : Elisa ZHANG / Anna WONGSAWAT / Ihssene EL ABASSI*

Sujet n°1 : CTF Outil utilisé : Looping

Sujet :

Nous avons choisi le sujet « Capture The Flag (CTF) ». Notre objectif est de concevoir une base de données pour gérer les participants, les équipes, les événements, les épreuves et leurs tentatives de résolution.

Modèle conceptuel de données :

Nous avons réalisé notre MCD avec Looping. Il représente les entités, leurs attributs et identifiants, les associations et leurs cardinalités. Nous avons organisé les données pour éviter les répétitions et respecter la troisième forme normale (3FN).

MCD du projet CTF

Choix de modélisation :

Nous avons séparé les participants, les équipes, les événements et les épreuves afin que chaque entité regroupe les informations qui lui sont propres.

Les joueurs et les organisateurs ont exactement les mêmes informations (pseudo, email, mot de passe haché, date d'inscription, pays). Nous avons donc gardé une seule entité 'Participant' avec un attribut 'rôle' (joueur ou organisateur), plutôt que deux entités qui répéteraient les mêmes attributs. Un participant n'a qu'un seul rôle, et le pseudo et l'email restent uniques pour tout le monde.

Les dates d'inscription et les informations de disqualification sont rattachées à l'inscription d'une équipe à un événement, car elles décrivent cette relation. Nous en avons fait une entité (et pas une simple association) pour pouvoir y rattacher aussi les soumissions.

Nous avons modélisé les tentatives séparément pour conserver l'historique des soumissions d'un joueur. Chaque soumission est rattachée à une inscription (association Rattacher) sinon, si un joueur change d'équipe, ses anciennes soumissions seraient comptées pour la mauvaise équipe.

Les indices débloqués sont également liés aux équipes, afin de tenir compte de leur coût dans le score. Le score et le classement sont calculés à partir des épreuves validées et des indices utilisés, donc nous ne les stockons pas.

Le domaine d'une épreuve est une entité à part, pour ne pas répéter son nom dans chaque épreuve.

Respect de la 3FN.
Chaque entité a un identifiant simple et des attributs simples. Dans chaque entité, les attributs ne dépendent que de l'identifiant et pas d'un autre attribut. Par exemple, le nom du domaine est dans 'Domaine' et pas dans 'Épreuve', et les informations de disqualification sont dans 'Inscription'.

Règles qu'on ne peut pas représenter dans le MCD seront vérifiées lors de l'implémentation de la base (contraintes SQL ou requêtes) :

- Le "rôle” vaut seulement “joueur” ou “organisateur”.
- Seuls les joueurs fondent une équipe, rejoignent une équipe et soumettent des flags. Seuls les organisateurs créent des événements et des épreuves et disqualifient une équipe.
- Le capitaine fait partie de son équipe, et une équipe a au maximum 5 membres.
- Une équipe ne peut s'inscrire qu'une seule fois à un même événement.
- Pour une soumission : l'épreuve doit appartenir à l'événement de l'inscription, le joueur doit être dans l'équipe de l'inscription, et une équipe disqualifiée ne peut plus soumettre.
- La date de fin d'un événement est après sa date de début.
- La date et le motif de disqualification sont remplis ensemble ou pas du tout.
- Une équipe disqualifiée n'apparaît pas dans le classement de l'événement.
- Une épreuve n'est comptée qu'une fois dans le score d'une équipe, même si plusieurs membres la valident.
