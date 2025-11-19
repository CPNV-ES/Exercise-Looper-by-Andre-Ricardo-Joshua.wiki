## Objectif :
- La page "manage an exercise" doit afficher tous les exercices dans les bonnes colonnes. Les boutons pour passer une question en status "answering" ou en "closed" doivent également fonctionner.
- Avant la création d'un exercice, une vérification est faîtes pour savoir si le titre de l'exercice contient au minimum 4 caractères. Une contraint doit également être mise en place pour vérifier si l'exercice contient au minimum une question avant de le passer en "complete and be read for answers".

## DoD Client :
Toutes les page doivent être responsive.
Le site doit avoir globalement les mêmes visuels que le template/exemple.
Le site doit avoir les mêmes éléments demandé.
La navigation doit rediriger dans les bonnes pages.
## DoD tech/dev :
Le MVC Framework doit être implémenté pour charger correctement les pages.
Le design doit respecter la charte graphique.
Le code doit être revue pas les membres de l'équipe lors d'un commit.
Le code PHP doit respecter la convention PSR-2.
Respect des conventions de commits 1.0.0
Le code ainsi que les commentaires sont réalisé en anglais.

## Review de Sprint :

- Les task doivent être expliqué dans IceScrum comme si on l'expliquait en anglais métieret non pour un développeur.
- Le titre dans la page "Manage an exercise" ne doit pas être dans le header.
- La disposition des icons ne sont pas identique à celle du site d'exemple pour la page "Manage an exercise".
- Afficher un message d'information pour l'utilisateur s'il créé une question sans titre lors de la création d'un exercice.
- Créer une user story pour vérifier la bonne responsivité, la charte graphique, la disposition des boutons et les mêmes couleurs. Vérifier la DoD si elle est respectée (En créer un user story).
- Pour les résults, si c'est 0 caractères : croix, 5 caractères et moins : 1 vue, de 6 et plus : 2 vues.

## Rétrospective :

- La mise en place des pull requests se sont bien passé. Nous avons eu la validation du code reviewer (monsieur Ithurbide) pour notre pull request.
- Joshua Surico a endossé le rôle de Scrum Master pour ce sprint et tout c'est bien passé. Tout le monde a été content du déroulement du sprint.
- Nous avons pu mettre en pratique nos idées pour la validation des tests. La personne qui a codé une feature ne doit pas être celle qui la teste.
- Nous avons regardé plus régulièrement iceScrum durant le sprint, et nous avons également pris une marge de temps pour la création des stories, des tests et des task avant le prochain sprint planning.
- Nous avons également réalisé la rétrospective du sprint 2 T2 avant la review de sprint avec le PO.
- Une meilleur répartition des tâches, surtout pour la partie de la réalisation de code.
- Création d'une branch, même quand il d'agit d'un petit chagement. Un pull request reste nécessaire même dans ces cas de figure.