# Sprint 3 
Auteur : Arnaud 
**Période :** **20/10/2026 13h45** AU **13/11/2026 13h45**  
**Équipe :**  
**Product Owner :** Noah KETELS  
**Scrum Master :** Kylian MOSTIN-VANDERPLANCK  
**Développeurs :** Arnaud, Ethan, Leo, Kylian, Noah, Mustafa, Lucas  

## Sprint Planning Meeting
Responsable de la prise de note : Noah  
Nous avons fait un planning poker pour avoir la vélocité de nos US.  
### Liste des US choisies

| ID | Titre / Description | Type (US / Bug / Task) | Estimation | Statut | Responsable |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Divers-1** | Remplissage du rapport d'activité, rétrospective | Task | 1 | En cours | Ethan |
| **Divers-2** | Rédaction du wiki sprint 3 | Task | 2 | En cours | Arnaud |
| **Divers-3** | Test des différents composants électroniques reçus | Task | 2 | À faire | Arnaud, Ethan, Lucas |
| **US-1.7** | En tant qu'utilisateur, je veux pouvoir déclarer quand une mue commence et se termine et pouvoir voir l'historique afin de m'assurer que le cycle de mue de mon serpent est normal | User Story | 8 | En relecture | Leo |
| **US-1.5** | En tant qu'utilisateur, je veux pouvoir modifier le statut de la lumière | User Story | 8 | En cours | Arnaud |
| **US-3.1** | En tant que visiteur, je veux pouvoir créer un compte avec mon adresse e-mail et un mot de passe | User Story | 13 | Terminé | Kylian |
| **US-3.4** | En tant qu'administrateur du vivarium, je veux pouvoir attribuer un rôle "Famille" (lecture seule) à d'autres utilisateurs | User Story | 14 | En relecture | Noah |
| **US-1.3** | Historique des données | User Story | 13 | En cours | Lucas |
| **Technic1** | Création du serveur web | Task | 7 | Terminé | Mustafa |

## Daily Scrum Meeting
Responsable de la prise de note : Kylian  
Fréquence : Tous les 2 jours à 18h  
Lieu et Outils : Présentiel a l'EPHEC et distanciel  
Discord, Teams  
Personnes présentes : Arnaud, Ethan, Leo, Kylian, Noah, Mustafa, Lucas  

## Sprint Review
Ce que nous avons terminé (Done) :
- La création de la page de connexion, de la page d'inscription et de la page du tableau de bord (Dashboard).
- Le système de création de compte (US 3.1).
- La connexion au compte (US 3.2) et la déconnexion du compte (US 3.3).
- La création de la base de données.
- La réception et le stockage des données capteurs via l'API (US 4.1).
- La direction artistique du site (US 3.5).

Ce qui est en relecture (In review) :
- La déclaration et la gestion de la mue (US 1.7). Le code inclut l'ajout des routes, la récupération de la mue active, l'historique des données de mue et les tests.
- Le gestionnaire de compte (US 3.4), qui inclut désormais la "Vision famille".
- L'historique des données (US 1.3).
Ce qui est en cours ou à faire (In progress / Sprint Backlog) :
- Le suivi du cycle jour/nuit et la gestion de la lumière (US 1.5). Bien que le script gestionLumiere.py ait été ajouté, la tâche globale est toujours en cours.
- L'affichage graphique frontend pour les logs des capteurs et l'implémentation des routes backend.
- Le déploiement du site web (US 3.5).
- Le setup de l'électronique du projet.
- La lecture de la température (US 1.1).
- Le visionnage de la caméra principale (US 2.1).
- La détection du dernier emplacement du python (US 2.2), qui est toujours dans le Sprint Backlog.
## Sprint Retrospective
Tout se passe plus ou moins comme prévu. Nous avons juste des problèmes d'électronique ce qui nous ralenti dans la progression de certains points.