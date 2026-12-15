**Bienvenue dans le projet du Python en python !**

# 0. Infos
## Membres : 

| Etudiant| Nom sur GitHub |
| :--- | :--- |
| Kylian Mostin-Vanderplanck | kylianmv |
| Léo Lelievre | Touiiix |
| Ethan Scherlippens | EthanScherli |
| Arnaud Peeters | arnaudpeeters104-bit |
| Lucas Schenkel | Lucas-schnkl |
| Mustafa Hasanov | LeRoiJeanKins |
| Noah Ketels | Nigmabprod |

| Sujet | Lien |
| :--- | :--- |
| Github Project | [Projects](https://github.com/users/EthanScherli/projects/4) |
| Site | [Python Gentil](https://python-gentil.ephec-ti.be/) |
| Gestionnaire | [Github](https://github.com/EthanScherli/ProjetIntegration)|

# 1. Le Client

Le client est le père de Noah, il compte s'acheter un serpent et le placer dans un terrarium. L'objectif est donc de créer un terrarium connecté qui permet de faciliter la surveillance du python et d'augmenter son confort. Les utilisateurs cibles sont donc des propriétaires de python. Noah a des rendez-vous avec son père toutes les semaines pour lui partager l'avancée et lui poser les questions pour la suite du projet. Les clients cibles autre que le père de Noah serait toutes les personnes qui voudraient adopter un serpent et les placer dans un terrarium connecté.

# 2. Le Projet

L'objectif est de de créer un terrarium connecté avec une caméra qui permettra d'indiquer la dernière position du python. Nous avons des éléments électroniques permettant de surveiller la température, l'humidité et la luminosité. Un graphique avec les anciennes données enregistrées ainsi qu'un historique de déplacement qui stocke des vidéos des derniers déplacements enregistrés. Il y aura aussi un cycle jour/nuit qui pourra être modifié à la guise du client pour le python. La possibilité de déclarer une mue du python pour suivre son cycle. Il y a un système de compte et de famille pour permettre à plusieurs personnes de pouvoir surveiller le python tout en ayant que le créateur de la famille qui peut déclarer une mue. On a un historique des 10 dernières vidéos en mouvant vu à la caméra.

Ce projet permettra au client d'avoir un Terrarium connecté qui coûtera bien moins cher qu'un préconstruit et qui est facilement modifiable si un composant vient à être cassé. Ce projet permet d'avoir une alternative bien moins chère. Financièrement nous avons opté pour des solutions à moindre coût répondant totalement à nos demandes. Nous avons rencontré des difficultés par rapport au site qui était à la base hébergé sur la box internet de Mustafa.


# 3. Backlog et gestionnaire de tâches

## Lien des sprints : <br />
**Sprint 1 : [Lien 1](https://github.com/EthanScherli/ProjetIntegration/wiki/Sprint-1) <br />**
**Sprint 2 : [Lien 2](https://github.com/EthanScherli/ProjetIntegration/wiki/Sprint-2) <br />**
**Sprint 3 : [Lien 3](https://github.com/EthanScherli/ProjetIntegration/wiki/Sprint-3) <br />**
**Sprint 4 : [Lien 4](https://github.com/EthanScherli/ProjetIntegration/wiki/Sprint-4) <br />**
**Sprint 5 : [Lien 5](https://github.com/EthanScherli/ProjetIntegration/wiki/Sprint-5) <br />**

# 4. Intégrations

- Dev : Backend/Frontend, Python, Javascript, react
- Gestion de projet
- Électronique

# 5. Sprint Planning

# 5. Sprints

Sprints de 2 semaines (3 semaines pour le Sprint 3). Vélocité visée : ~20 à 35 points par sprint selon la charge matérielle et logicielle.

### Rôles Scrum

| Rôle | Sprints 1 à 5 |
| :--- | :--- |
| **Product Owner** | Noah KETELS |
| **Scrum Master** | Kylian MOSTIN-VANDERPLANCK |
| **Développement** | Arnaud PEETERS, Ethan SCHERLIPPENS, Léo LELIEVRE, Kylian MOSTIN-VANDERPLANCK, Noah KETELS, Mustafa HASANOV, Lucas SCHENKEL |

### Responsables des rapports

| Sprint | A. Planning | B. Daily | C. Review | D. Rétrospective |
| :--- | :--- | :--- | :--- | :--- |
| **S1** | Noah KETELS | Léo LELIEVRE | Mustafa HASANOV | Léo LELIEVRE |
| **S2** | Noah KETELS | Kylian MOSTIN-VANDERPLANCK | Léo LELIEVRE | Ethan SCHERLIPPENS |
| **S3** | Noah KETELS | Kylian MOSTIN-VANDERPLANCK | Arnaud PEETERS & Lucas SCHENKEL | Ethan SCHERLIPPENS |
| **S4** | Noah KETELS | Kylian MOSTIN-VANDERPLANCK | Kylian MOSTIN-VANDERPLANCK & Léo LELIEVRE | Kylian MOSTIN-VANDERPLANCK & Léo LELIEVRE |
| **S5** | Noah KETELS | Kylian MOSTIN-VANDERPLANCK | Ethan SCHERLIPPENS | Ethan SCHERLIPPENS |

---

## Sprint 1 — 29 septembre au 6 octobre 2026

**Objectif :** Initialisation du projet, mise en place de l'environnement collaboratif et rédaction du backlog.

#### A. Planning — Noah KETELS
* **Quand :** 29/09/2026, 13h45 (tous présents).
* **Déroulement :** Mise en place du dépôt GitHub, structuration du GitHub Project (Epics `E01 Suivi des données`, `E02 Télésurveillance visuelle`, `E03 Utilisateurs`) et rédaction des premières User Stories et tâches techniques (`Créer la DB`, `Setup l'électronique du projet`).

#### B. Daily — Léo LELIEVRE
* **Outils :** Discord, GitHub Project.
* **Rythme :** Travail autonome de chacun de son côté avec partage régulier des avancées sur Discord au fur et à mesure des tâches terminées.

#### C. Review — Mustafa HASANOV
* **Date :** 06/10/2026 à 13h45 (durée : 15 min, tous présents).
* **Démo :** Présentation du GitHub Project, des Epics et des premières User Stories.
* **Avis des encadrants :** Abandon de l'application native Android Studio au profit d'une **Progressive Web App (PWA)**, plus pertinente et multi-supports. Validation de l'hébergement sur serveur dédié et du capteur **DHT11** (tolérance max de 2 °C acceptable pour le prototype).

#### D. Rétrospective — Léo LELIEVRE
* **Vélocité :** 0 pt (sprint d'initialisation et de cadrage).
* **Positif :** Architecture du backlog et du GitHub Project opérationnelle.
* **À améliorer :** Équipe encore en phase de prise en main de la méthodologie Scrum ; aucune US fonctionnelle livrée sur ce premier sprint.
* **Actions :** Organiser un véritable *Planning Poker* dès le début du Sprint 2 pour chiffrer le backlog et lancer les développements.

---

## Sprint 2 — 6 octobre au 20 octobre 2026

**Objectif :** Mettre en place les fondations techniques (base de données, authentification, structure du dashboard) et tester les premiers composants électroniques.

#### A. Planning — Noah KETELS
* **Quand :** 06/10/2026, 13h45.
* **US & Tâches engagées :** `US-1.1` (3), `US-1.5` (5), `US-3.1` (13), `US-3.4` (14), `Technic1` (15), `Divers-1` (1), `Divers-2` (2), `Divers-3` (1), `Divers-4` (1) → **55 pts**.
* **Déroulement :** Réalisation d'un *Planning Poker* pour estimer la vélocité des US et discussion autour du périmètre de contrôle des actionneurs (modification de température/lumière).

#### B. Daily — Kylian MOSTIN-VANDERPLANCK
* **Outils :** Présentiel à l'EPHEC et distanciel via Discord et Microsoft Teams.
* **Rythme :** Point de synchronisation tous les 2 jours à 18h (tous présents).

#### C. Review — Léo LELIEVRE
* **Date :** 20/10/2026.
* **Livré :** Pages de connexion, d'inscription et structure du dashboard ; système complet d'authentification (création de compte, connexion, déconnexion) ; création de la base de données PostgreSQL.
* **Non terminé / reporté :** Lecture/modification des capteurs (`US-1.1`, `US-1.5`), visionnage caméra et détection de position du python (`US-2.2`).

#### D. Rétrospective — Ethan SCHERLIPPENS
* **Positif :** Socle web et base de données en place rapidement.
* **Problèmes :**
  * Surestimation de certaines tâches techniques (notamment la création de la base de données à 15 pts) et difficulté d'estimation sur la détection du serpent (`US-2.2`).
  * Problèmes matériels sur la partie électronique qui ont ralenti l'intégration des capteurs.
* **Actions :** Recalibrer les estimations au Sprint 3 et concentrer l'équipe électronique sur la stabilisation du câblage et du DHT11.

---

## Sprint 3 — 20 octobre au 13 novembre 2026

**Objectif :** Connecter le frontend à l'API et la base de données, déployer une première version en ligne et livrer les graphiques, la gestion des mues et le flux caméra.

#### A. Planning — Noah KETELS
* **Quand :** 20/10/2026, 13h45 (sprint de 3 semaines).
* **US & Tâches engagées :** `US-1.3` (13), `US-1.5` (8), `US-1.7` (8), `US-3.1` (13), `US-3.4` (14), `Technic1` (7), `Divers-1` (1), `Divers-2` (2), `Divers-3` (2) → **68 pts**.
* **Déroulement :** Réévaluation par Planning Poker des US reportées et répartition claire par pôles (Frontend, Backend/Sécurité, Électronique).

#### B. Daily — Kylian MOSTIN-VANDERPLANCK
* **Outils :** Présentiel à l'EPHEC et distanciel (Discord, Teams).
* **Rythme :** Tous les 2 jours à 18h (tous présents).

#### C. Review — Arnaud PEETERS & Lucas SCHENKEL
* **Date :** 10/11/2026.
* **Démo / Livré :**
  * Graphique temporel affichant l'historique des données (température, humidité, luminosité) (`US-1.3`).
  * Historique et affichage des captures/clips vidéo de la caméra.
  * Déploiement du serveur web et mise en ligne du site (`http://python-gentil.ephec-ti.be:18000`) (`Technic1`).
  * Système de cycle jour/nuit, direction artistique du site, intégration des appels API et gestion de la mue (`US-1.7`).

| ID | Titre | Pts | Résultat |
| :--- | :--- | :---: | :---: |
| **US-3.1** | Création de compte (e-mail et mot de passe) | 13 | ✅ Terminé (Kylian) |
| **Technic1** | Création et déploiement du serveur web | 7 | ✅ Terminé (Mustafa) |
| **US-1.7** | Déclarer début/fin de mue et consulter l'historique | 8 | ⏳ En relecture (Léo) |
| **US-3.4** | Attribuer un rôle « Famille » (lecture seule) | 14 | ⏳ En relecture (Noah) |
| **US-1.3** | Historique des données et graphiques | 13 | ↪ En cours (Lucas) |
| **US-1.5** | Suivre et modifier le cycle jour/nuit | 8 | ↪ En cours (Arnaud) |
| **Divers-3** | Test des composants électroniques reçus | 2 | ↪ À faire (Arnaud, Ethan, Lucas) |

#### D. Rétrospective — Ethan SCHERLIPPENS
* **Positif :** Forte avancée fonctionnelle sur le site web, mise en ligne réussie et direction artistique validée.
* **Problèmes :** Les principales difficultés rencontrées concernent la fiabilité des relevés du capteur **DHT11** et le câblage électronique.
* **Actions :** Souder les composants pour éliminer les faux contacts de la breadboard et finaliser la relecture des US en attente (`In Review`).

---

## Sprint 4 — 13 novembre au 24 novembre 2026

**Objectif :** Finaliser le cycle jour/nuit personnalisé, améliorer le suivi des mues et l'ergonomie mobile, sécuriser l'application et souder l'électronique.

#### A. Planning — Noah KETELS
* **Quand :** 13/11/2026, 13h45.
* **US & Tâches engagées :** `US-1.5` (3), `US-1.6` (5), `US-1.8` (1), `US-1.9` (2), `US-2.3` (2), `US-5.1` (4), `US-6.2` (3), `TT-01` (3), `TT-04` (2), `Divers-1` à `Divers-6` (12) → **37 pts**.
* **Déroulement :** Découpage plus fin des US (estimations entre 1 et 5 pts) via Planning Poker afin d'avoir des livrables plus rapides à tester.

#### B. Daily — Kylian MOSTIN-VANDERPLANCK
* **Outils :** Présentiel à l'EPHEC et distanciel (Discord, Teams).
* **Rythme :** Tous les 2 jours à 18h (présence complète de l'équipe).

#### C. Review — Kylian MOSTIN-VANDERPLANCK & Léo LELIEVRE
* **Date :** 24/11/2026.
* **Vélocité réalisée :** **22 / 37 points** clôturés (dont 28 pts codés mais encore en attente de revue).
* **Démo / Livré :**
  * Suivi et modification personnalisée du cycle jour/nuit (`US-1.5`).
  * Affichage détaillé des dates de mue avec heures/minutes/secondes (`US-1.8`) et ajout manuel d'une mue (`US-1.9`).
  * Association sécurisée de la caméra au compte utilisateur (`US-2.3`) et sécurisation globale de l'application (`TT-01`).
  * Adaptation mobile de l'interface (`US-5.1`), mode hors-ligne pour les dernières données (`US-6.2`), correction du calcul de confort en % (`Divers-4`) et soudure des composants électroniques (`Divers-6`).

| ID | Titre | Pts | Résultat |
| :--- | :--- | :---: | :---: |
| **US-1.5** | Suivre et modifier le cycle jour/nuit à sa guise | 3 | ✅ Terminé (Arnaud) |
| **US-1.8** | Voir les dates de mue avec heures/minutes/secondes | 1 | ✅ Terminé (Léo) |
| **US-1.9** | Zone d'ajout manuel des mues | 2 | ✅ Terminé (Léo) |
| **US-2.3** | Associer la caméra à mon compte et la sécuriser | 2 | ✅ Terminé (Mustafa) |
| **US-5.1** | Navigation simplifiée sur téléphone | 4 | ✅ Terminé (Noah) |
| **US-6.2** | Voir les dernières données même sans connexion | 3 | ✅ Terminé (Noah) |
| **TT-01** | Sécurisation de l'application (HTTPS, JWT, pont caméra) | 3 | ✅ Terminé (Mustafa) |
| **Divers-3/4/6** | Tests électroniques, confort %, soudure composants | 7 | ✅ Terminé (Arnaud, Ethan, Lucas, Kylian) |
| **US-1.6** | Associer le compte au Raspberry Pi Pico W | 5 | ↪ Reporté S5 (Ethan) |
| **Divers-5** | Solutionner le problème de chauffage | 2 | ↪ Reporté S5 (Ethan) |
| **TT-04** | Création du logo de l'application | 2 | ↪ Reporté S5 (Léo) |

#### D. Rétrospective — Kylian MOSTIN-VANDERPLANCK & Léo LELIEVRE
* **Positif :** Excellente assiduité aux Daily Scrums et quasi-totalité des fonctionnalités critiques codées.
* **À améliorer :**
  * **Charge engagée trop importante (37 pts) :** Trop de tâches menées en parallèle.
  * **Goulot d'étranglement sur les Code Reviews :** Plusieurs tâches terminées en fin de sprint sont restées bloquées en `In Review` faute de temps pour effectuer les relectures croisées.
  * **Dépendances matérielles :** Le problème de régulation du chauffage (`Divers-5`) freine encore l'association complète du Pico W (`US-1.6`).
* **Actions pour le Sprint 5 :**
  1. Clôturer en priorité les tâches en `In Review` dès le début du sprint.
  2. Réduire la charge engagée lors du Planning Poker pour l'aligner sur la capacité réelle de l'équipe.
  3. Finaliser le circuit de chauffage (`Divers-5`) pour débloquer l'intégration matérielle complète (`US-3.5`).

---

## Sprint 5 — 24 novembre au 8 décembre 2026

**Objectif :** Clôturer les relectures en attente, finaliser l'association matérielle du Raspberry Pi Pico W, intégrer le logo et stabiliser la version finale (MVP complet).

#### A. Planning — Noah KETELS
* **Quand :** 24/11/2026, 13h45.
* **US & Tâches engagées :** `US-3.5` (5), `US-6.2` (3), `TT-01` (3), `US-2.3` (2), `US-1.8` (1), `US-1.9` (2), `TT-04` (2), `Divers-1` (1), `Divers-2` (2), `Divers-3` (2), `Divers-5` (2) → **25 pts** (charge volontairement réduite suite à la rétrospective du S4).

#### B. Daily — Kylian MOSTIN-VANDERPLANCK
* **Outils :** Présentiel à l'EPHEC et distanciel (Discord, Teams).
* **Rythme :** Tous les 2 jours à 18h (tous présents).
* **Suivi :** Validation rapide des Pull Requests en relecture (`TT-01`, `US-2.3`, `US-1.8`, `US-1.9`), intégration finale du calcul de confort pondéré jour/nuit (`Divers-4`) et résolution des derniers ajustements matériels et graphiques (`TT-04`).

#### C. Review — Ethan SCHERLIPPENS
* **Date :** 08/12/2026.
* **Vélocité réalisée :** **25 / 25 points** (100 % des objectifs du sprint atteints).
* **Démo / Livré :**
  * Finalisation et fusion de l'ensemble des tâches en relecture : sécurisation complète HTTPS/Nginx/Docker (`TT-01`), flux caméra authentifié (`/flux-cam`, `US-2.3`) et suivi complet des mues avec restriction lecture seule pour les membres de la famille (`US-1.8`, `US-1.9`).
  * Finalisation du calcul dynamique de l'indice de confort pondéré selon le cycle jour/nuit (`Divers-4`).
  * Intégration de l'identité visuelle et du logo officiel du projet (`TT-04`).
  * Association fonctionnelle du Raspberry Pi Pico W au compte utilisateur (`US-3.5`) et validation du circuit de chauffage/relais (`Divers-5`).
  * Mise à jour complète de la documentation technique, RGPD et RSE sur le Wiki (`Divers-1`, `Divers-2`).

#### D. Rétrospective — Ethan SCHERLIPPENS
* **Positif :** La réduction de la charge engagée (25 pts contre 37 pts au S4) a permis d'éliminer l'effet goulot d'étranglement sur les Pull Requests et de livrer un produit stable, sécurisé et complet dans les temps.
* **Bilan global :** L'ensemble des fonctionnalités attendues par le client (surveillance temps réel, caméra sécurisée, historique des clips, suivi des mues, gestion des rôles famille et cycle jour/nuit) est opérationnel en production sur `https://python-gentil.ephec-ti.be/`.

# 6. Technologies 

### Liste de nos choix et justifications : 

#### 6.1 Unités de traitement
- Raspberry Pi (modèle 5) avec alimentation, carte Micro SD et boîtier. Ce modèle a été choisis car le flux vidéo et la webapp qui tourne dessus demande une quantité significative de puissance de calcul.
- Raspberry Pi Pico W (Pico W besoin de Wi-Fi) pour faire l'interface avec les capteurs.
#### 6.2 Capteurs
- 2x Capteurs de température/humidité : DHT11 (idéalement DHT22 pour plus de précision dans un vivarium).
- 1x Capteur de luminosité : Photorésistance (LDR) ou capteur I2C.
#### 6.3 Actionneurs et Caméra
- 1x Module Caméra (Webcam USB). Nous avons utilisé ce type de caméra car on en avait une en notre possession et qu'elle était compatible avec le pi5.
- 2x Module Relais (2 canaux minimum) pour piloter le chauffage et la lumière.

#### 6.4 Composants électroniques et câblage
- Résistances : 10kΩ (pour la photorésistance) et 4.7kΩ (pour les capteurs DHT).
- Assortiment de câbles Jumper (Dupont M/M, M/F, F/F).
- Breadboard.

#### 6.5 Langages, librairies et framework
- **Node js** pour gérer le temps réel et les flux de données continus.
- **TypeScript** pour pouvoir gérer les types données dans le code afin que tout soit stable et qu'on ait pas d'erreurs de type au niveau des données.
- **Recharts** pour afficher l'historique des données sous forme de graphique et bien visualiser l'évolution des conditions de vie du python.
- **Let's encrypt** pour sécuriser les connexions au site avec un certificat SSL gratuit et s'assurer que les échanges sont chiffrés.
- **React** pour construire l'interface utilisateur de manière moderne et propre, avec des blocs réactifs.
- **Vite** comme outil de build et de développement, parce qu'il est ultra rapide pour lancer et compiler le projet front-end.
- **Express** pour monter le serveur web et gérer facilement les routes de l'API backend.
- **Supabase** pour stocker toutes les données (historique des relevés, etc.) dans une base de données cloud clé en main.
- **Vitest** pour écrire et exécuter des tests unitaires rapidement dans l'écosystème du projet.
- **Jsdom** pour simuler un navigateur lors des tests front-end, ce qui permet de tester le code sans lancer un vrai navigateur.
- **Motion (logiciel)** pour accéder au flux vidéo du raspberry facilement et pour détecter les mouvements.
- **Bycrypt** pour hacher les mots de passe des utilisateurs en toute sécurité dans la base de données.
- **Webapp vite** pour structurer l'application web côté client avec un outil moderne et performant.
- **Machine** comme module (sur le pipico) pour piloter directement le matériel, les broches et les capteurs branchés.
- **Network** pour gérer la connexion Wi-Fi du pipico connectée au réseau local.
- **Time** pour gérer le temps, faire des pauses entre deux mesures et cadencer le code.
- **NtpTime** pour synchroniser l'heure exacte de la carte via Internet.
- **Urequests** pour permettre au microcontrôleur d'envoyer des requêtes HTTP (pour poster les relevés de capteurs vers le serveur).
- **Ujson** comme version légère de JSON adaptée au microcontrôleur pour formater et lire les données facilement.


# 7. Méthodologie

- Méthode Agile : Nous adoptons une approche itérative et incrémentale découpée en sprints réguliers. Plutôt que de figer l'ensemble du projet dès le départ, notre planification est réévaluée en continu lors de nos réunions. Cette flexibilité nous permet d'ajuster nos priorités face aux imprévus matériels ou logiciels et de livrer des fonctionnalités opérationnelles à chaque étape.

- Tableau Kanban : Nous pilotons l'avancement quotidien de l'équipe via un tableau Kanban structuré en colonnes claires (Backlog / À faire, En cours, En cours de relecture, Terminé). Cet outil offre une visibilité immédiate sur la charge de travail de chacun des 7 membres, permet d'identifier rapidement d'éventuels blocages techniques et évite que deux personnes ne travaillent sur la même tâche en parallèle.

- Epics : Afin de structurer le cahier des charges, nous avons regroupé nos fonctionnalités par grands domaines fonctionnels (par exemple : Gestion des utilisateurs et des rôles, Acquisition et affichage des capteurs, Surveillance vidéo, Suivi biologique et cycle jour/nuit). Ce découpage garantit une vision d'ensemble de l'architecture du projet.

- User Stories : Chaque Epic est déclinée en User Stories précises, rédigées du point de vue de l'utilisateur final. Comme l'US dédiée à la gestion des rôles en lecture seule ou celle du suivi des mues facilite l'estimation de la charge de travail, clarifie l'objectif fonctionnel et permet de répartir équitablement les tâches entre les pôles Web, Base de données et Embarqué.

- Critères d'acceptation : Chaque User Story est accompagnée d'une liste de conditions vérifiables définissant précisément quand la tâche est considérée comme terminée. Avant de clôturer une US, nous testons systématiquement chaque critère en conditions réelles afin de garantir la conformité et la fiabilité du livrable.

- Pull Requests : Pour toute évolution majeure ou modification touchant à des fichiers partagés du dépôt GitHub, le développement s'effectue sur une branche dédiée avant de faire l'objet d'une Pull Request vers la branche principale. Ce mécanisme isole les développements en cours et prévient tout risque de régression sur le code déjà fonctionnel.

- Code Review : Aucune Pull Request n'est fusionnée sans avoir été relue et approuvée par au moins un autre membre de l'équipe. Cette revue croisée permet de vérifier la lisibilité du code, le respect des conventions TypeScript/React, l'absence de failles de sécurité et favorise le partage de connaissances techniques au sein du groupe.

# 8. Architecture et schémas

Maquette de l'application : 

<img width="311" height="473" alt="image" src="https://github.com/user-attachments/assets/561f553c-9e3b-4aa9-b10c-48dd082672ce" />

Schéma DB :  

<img width="620" height="604" alt="image" src="https://github.com/user-attachments/assets/66267a0b-2355-40dd-a458-38faaeeaf0bd" />  

Arborescence actuelle (13 octobre 15h10) : 

<img width="143" height="917" alt="image" src="https://github.com/user-attachments/assets/cff6c37a-e9bd-4f6d-9121-1a6514f81aac" />  

Architecture Pages : 

<img width="604" height="374" alt="image" src="https://github.com/user-attachments/assets/d3a34032-a74c-4493-84ec-ec220525176a" />

Page de connexion initiale : 

<img width="708" height="467" alt="image" src="https://github.com/user-attachments/assets/8a50191b-1d5d-453f-9249-f3478068bbc4" />

Page de connexion finale : 

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/f599f40a-ea08-4a75-a082-153bc1587888" />

Page de création de compte initiale : 

<img width="728" height="464" alt="image" src="https://github.com/user-attachments/assets/6c8844b4-3d6e-42ad-83d6-c6f82ee7bf40" />

Page de création de compte finale :

<img width="954" height="506" alt="image" src="https://github.com/user-attachments/assets/9f38d657-2344-4790-ac1c-d1a4e0701c3e" /> 

Page d'info initiale : 

<img width="709" height="464" alt="image" src="https://github.com/user-attachments/assets/dda75647-4f34-406b-a91c-c7945eddc4af" />

Page d'info finale : 

<img width="959" height="512" alt="image" src="https://github.com/user-attachments/assets/bdadcb49-3304-413a-b50f-21bbef4c1dda" />

## 9. Testing

### A. Tests unitaires & Code Coverage
* **Outils :** Vitest (jsdom) et React Testing Library.
* **Tests implémentés (9 tests automatisés) :**
  * **Register.test.tsx (7 tests) :** vérification du rendu du formulaire d'inscription, de la validation côté client (format d'email HTML5, correspondance des mots de passe, longueur minimale de 6 caractères) et de la réinitialisation des champs après envoi.
  * **suiviMue.test.tsx (2 tests) :** vérification de l'affichage initial (*« Aucune mue en cours »*) et du déclenchement d'une nouvelle mue au clic sur *« Déclarer une mue »*.
* **Résultats du Code Coverage (vitest run --coverage) :**
  * **Register.tsx :** **100 %** des lignes couvertes.
  * **suiviMue.tsx :** **42,42 %** des lignes couvertes.
  * **Couverture globale :** **57,14 %** des lignes et **54,6 %** des instructions.
### B. Tests d'intégration
* **Simulation des échanges API (fetch mocké via vi.spyOn) :**
  * Vérification des appels GET /api/mue/historique et POST /api/mue/demarrer (suiviMue.test.tsx).
  * Vérification de l'envoi JSON sur POST /api/register et du traitement des réponses HTTP (succès 200, conflit email 409, serveur injoignable) (Register.test.tsx).
* **Intégration complète :** Validation des communications entre le frontend React, le proxy inverse Nginx, l'API Express et la base de données dans l'environnement Docker.

### C. Tests End-to-End (E2E)
* **Approche :** Tests fonctionnels manuels sur l'application déployée en production (python-gentil.ephec-ti.be), aucun framework E2E automatisé n'est intégré au projet.
* **Parcours validés :** Création de compte → Connexion → Déclaration d'une mue → Persistance dans l'historique après rechargement.

### D. Tests physiques
* **Matériel & Capteurs :** Vérification en conditions réelles des capteurs environnementaux du vivarium (température, hygrométrie) et de la bonne remontée de leurs données vers l'interface.

### E. Bilan
* **Quoi & Quel type ?** 9 tests unitaires et d'intégration front-end automatisés, complétés par des tests E2E et physiques manuels.
* **Quand & Comment ?** Écrits lors du développement des fonctionnalités avec Vitest en simulant les actions utilisateur et les réponses serveur.
* **Point de vue :** Ces tests garantissent la fiabilité des parcours avant chaque mise en production via CI/CD. L'ajout d'un rapport de *code coverage* automatique dans GitHub Actions et de tests E2E automatisés permettrait d'aller encore plus loin.

# 10. Sécurité

Le site est sécurisé par le protocole HTTPS grâce à un certificat Let’s Encrypt et servi derrière un reverse proxy Nginx. L’administration du serveur hébergé sur AWS est strictement restreinte : l’accès SSH n’est autorisé qu’à l’aide d’une clé privée.

Concernant la caméra, elle est reliée à notre serveur AWS via un pont réseau depuis son adresse IP locale, sans jamais passé par internet. Le flux vidéo transite ensuite par notre API Express (/flux-cam), qui vérifie l’identité de l’utilisateur avant de relayer l’image.

La base de données PostgreSQL est hébergée sur Supabase. Les mots de passe des comptes ne sont jamais stockés en clair, mais hachés avec bcrypt. L’authentification repose sur des jetons JWT et la base utilise des requêtes paramétrées afin de prévenir les injections SQL et de garantir que seuls les utilisateurs autorisés puissent accéder à leurs données.

# 11. Hébergement/Déploiement

L’application web est hébergée sur un serveur AWS et accessible en ligne via le sous-domaine de l’école : [python-gentil.ephec-ti.be](https://python-gentil.ephec-ti.be/).

Le déploiement est entièrement conteneurisé à l’aide de Docker Compose. L’architecture repose sur trois conteneurs principaux : un serveur Nginx qui sert l’interface React et joue le rôle de reverse proxy, l’API backend Express (Node.js) tournant sur le port 3000, ainsi que Certbot pour la gestion et le renouvellement des certificats HTTPS via Let’s Encrypt.

Enfin, la base de données PostgreSQL sont hébergés sur Supabase et les clips vidéos se trouve dans un bucket public.

# 12. DevOps - outils

### PR

Voici un de nos pull requests :

<img width="1328" height="886" alt="image" src="https://github.com/user-attachments/assets/0f421f3b-0863-4bd7-925e-b87a3824168f" />

### Pipeline de tests automatisés CI/CD

<img width="924" height="497" alt="image" src="https://github.com/user-attachments/assets/5da7e664-320b-4071-9637-61b941b9f843" />

### Tests

Les tests sont automatisés à chaque push, si ils réussissent ca push bien mais si ils échouent ca ne push pas

### Outils

Nous avons utilisé **Discord** pour pouvoir communiquer entre nous et partager notre avancée hors rendez-vous physique étant un outil simple à utiliser et que nous avons l'habitude d'utiliser. Nous utilisons **Github Wiki** pour la documentation du projet, ayant l'habitude de l'utiliser pendant nos cours à l'EPHEC. Pour ce qui est du code nous avons utilisés **Github** étant imposé par le projet. Pour ce qui est versionnement et suivi, nous utilisons **Github Project** et **Excel** pour mieux suivre l'avancé du projet avec un task manager.

# 13. RGPD

## Conformité RGPD : Réflexions et mises en place

Dans le cadre du développement de notre application de surveillance de vivarium, nous avons intégré dès la conception (*Privacy by Design*) les exigences du Règlement Général sur la protection des données. Bien que le système surveille principalement un environnement animalier, il collecte et traite des données à caractère personnel liées aux utilisateurs.

### 1. Cartographie des données et base légale

Nous avons identifié les données personnelles traitées par l'application :
* **Données d'identification :** Pseudonyme et adresse e-mail de l'utilisateur.
* **Données d'authentification :** Mot de passe (stocké sous forme hachée) et jetons de session.
* **Données multimédias :** Flux vidéo en direct et clips enregistrés provenant de la caméra du vivarium, susceptibles de capturer involontairement une personne passant devant la vitre.

### 2. Application des principes fondamentaux du RGPD

* **Minimisation des données :** Nous ne collectons que les données strictement nécessaires au fonctionnement du service. Aucune donnée superflue (nom civil complet, adresse postale, numéro de téléphone ou date de naissance) n'est demandée à l'inscription ; seuls un pseudonyme et une adresse e-mail sont requis.
* **Limitation de la conservation :**
  * **Clips vidéo :** L'historique des enregistrements caméra est limité aux **10 derniers clips**, avec rotation automatique et suppression des anciens fichiers sur le stockage afin d'éviter toute conservation illimitée d'images.
* **Confidentialité et sécurité des données :**
  * **Chiffrement et hachage :** Les mots de passe ne sont jamais stockés en clair ; ils sont hachés via l'algorithme **`bcryptjs`** avant insertion en base de données PostgreSQL.
  * **Sécurisation des sessions :** L'authentification utilise des jetons JWT transmis via des cookies **`HttpOnly`**, empêchant leur lecture par des scripts côté client.
  * **Contrôle d'accès et cloisonnement :** Chaque utilisateur n'a accès qu'aux données de son propre vivarium ou de la famille à laquelle il a été explicitement rattaché. La séparation des rôles empêche toute modification non autorisée des paramètres ou de l'historique.
  * **Communication chiffrée :** Les échanges entre le client web, le serveur Express et la base de données sont protégés par HTTPS/TLS.

### 3. Droits des personnes concernées

L'interface de **Gestion du compte** permet aux utilisateurs d'exercer leurs droits directement depuis l'application :
* **Droit d'accès et de rectification :** L'utilisateur peut consulter ses informations de profil et ses rattachements familiaux à tout moment.
* **Droit à l'effacement / Droit à l'oubli :** L'utilisateur dispose de la possibilité de quitter un groupe famille.

# 14. RSE

## Démarche RSE

Dans le cadre de la conception de ce vivarium connecté, une attention particulière a été portée aux enjeux de responsabilité sociétale, environnementale et éthique. Ce projet s'inscrit dans une logique d'éco-conception tout en plaçant le bien-être de l'animal et la sécurité des données au cœur de son architecture.

### Sobriété énergétique

Sur le plan matériel, l'architecture repose sur un microcontrôleur Raspberry Pi Pico W programmé pour la collecte des données des capteurs (température, humidité, luminosité). Ce choix permet de maintenir une consommation électrique extrêmement faible en continu, contrairement à l'utilisation permanente d'un ordinateur complet pour des tâches d'acquisition simples.

Côté logiciel, une démarche de sobriété numérique a été appliquée dans la conception de l'API et de l'interface web. Les requêtes vers la base de données PostgreSQL sont filtrées côté serveur afin de ne transférer sur le réseau que le volume de données strictement nécessaire à l'affichage des graphiques. L'application web, développée avec React et Vite, privilégie des mises à jour ciblées des composants plutôt que le rechargement complet des pages, limitant ainsi la bande passante et les ressources processeur sollicitées chez le client.

### Bien-être animal, sécurité et protection des données

La finalité première du système est de garantir des conditions de vie optimales au python et en assurant un suivi des périodes sensibles comme la mue. L'intégration d'une surveillance vidéo permet aux propriétaires d'observer l'animal à distance sans avoir à ouvrir le vivarium, ce qui limite les manipulations inutiles et le stress causé au reptile.

La sécurité des usages est également encadrée par une gestion fine des permissions. La distinction entre le rôle d'**Administrateur (Chef de famille)** et le rôle **Famille (lecture seule)** permet de partager l'observation du vivarium avec des proches tout en verrouillant les actions critiques, comme la déclaration d'une mue. Cette séparation prévient tout risque d'erreur humaine pouvant nuire à la santé de l'animal.

### Durabilité et réparabilité

Enfin, le choix d'une architecture modulaire basée sur des composants standards et accessibles favorise la durabilité économique et matérielle du projet. En cas de défaillance d'un capteur ou d'un module, il est possible de remplacer uniquement la pièce défectueuse à moindre coût sans devoir renouveler l'ensemble de l'installation, luttant ainsi contre l'obsolescence programmée des solutions propriétaires fermées.

# 15. À mettre en avant

Plusieurs aspects techniques et fonctionnels distinguent notre projet des solutions classiques du commerce :

* **Indice de confort dynamique et pondéré :** Plutôt que d'afficher de simples valeurs brutes, notre algorithme calcule un pourcentage de bien-être global adapté en temps réel au cycle **Jour / Nuit** configurable par l'utilisateur. Il attribue un poids différencié selon l'importance vitale de chaque paramètre pour le python (50 % pour la température, 35 % pour l'humidité et 15 % pour la luminosité) et adapte automatiquement ses seuils la nuit afin de ne pas pénaliser l'obscurité.
* **Architecture hybride sécurisée (IoT + Cloud) :** Le flux vidéo local capturé par le Raspberry Pi 5 et Motion est relayé vers notre serveur AWS via un pont réseau privé, sans exposer directement la caméra sur Internet. L'API Express vérifie l'authentification de l'utilisateur (JWT `HttpOnly`) avant de transmettre l'image sur la route `/flux-cam`, tandis que les détections de mouvement sont automatiquement archivées avec une rotation limitée aux 10 derniers clips sur Supabase Storage.
* **Gestion fine des droits (Chef de famille vs Lecture seule) :** Le système permet de partager l'accès au vivarium avec d'autres membres du foyer tout en verrouillant les actions sensibles (déclaration/fin de mue, modification des heures de lever et de coucher) au seul administrateur du groupe.
* **Suivi biologique des mues :** En plus de l'état en temps réel, l'application calcule automatiquement la durée de chaque mue et la fréquence moyenne entre deux cycles à partir de l'historique enregistré, offrant un véritable outil de suivi de santé au propriétaire.
* **Coût maîtrisé et modularité :** L'association d'un Raspberry Pi Pico W (MicroPython) pour les capteurs et d'un Raspberry Pi 5 pour le traitement vidéo offre une solution complète, réparable pièce par pièce et nettement plus abordable qu'un terrarium connecté propriétaire.

---

# 16. Manuel d'installation

## Prérequis

* **Matériel :** Raspberry Pi 5 (avec carte SD sous Raspberry Pi OS), Raspberry Pi Pico W, capteurs DHT11/DHT22, photorésistance (LDR), module relais, webcam USB.
* **Logiciels :** Node.js (v18+), npm, Git, Docker & Docker Compose (pour le déploiement serveur), Thonny ou VS Code avec MicroPico (pour le Pico W).
* **Services externes :** Un projet **Supabase** (base de données PostgreSQL + bucket de stockage public nommé `clips`).

## 1. Configuration de la base de données (Supabase)

1. Créer un nouveau projet sur [Supabase](https://supabase.com/).
2. Exécuter le script SQL de création des tables (`utilisateurs`, `familles`, `mesures_capteurs`, `mues`, `parametres`, `historique_images`) conformément au schéma de la section 8.
3. Dans l'onglet **Storage**, créer un bucket public nommé `clips` pour recevoir les vidéos de détection de mouvement.

## 2. Installation et lancement de l'application Web (Frontend & Backend)

1. Cloner le dépôt GitHub :

   ```bash
   git clone https://github.com/EthanScherli/ProjetIntegration.git
   cd ProjetIntegration
   ```

2. Configurer les variables d'environnement (créer un fichier `.env` dans le dossier `server` et/ou à la racine selon votre configuration Docker) avec l'URL de connexion PostgreSQL Supabase, les clés API Supabase et le secret JWT.

3. Lancement en développement local :

   ```bash
   npm install
   cd my-app && npm install
   cd ../server && npm install
   cd ..
   npm run dev
   ```

   L'interface React est accessible sur `http://localhost:5173` et l'API Express sur `http://localhost:3000`.

4. Déploiement en production (Docker Compose + Nginx + Certbot) :

   ```bash
   docker compose up -d --build
   ```

## 3. Configuration du Raspberry Pi Pico W (Capteurs)

1. Flasher le firmware MicroPython sur le Raspberry Pi Pico W.
2. Ouvrir le dossier `scriptsPicoW` dans VS Code (avec l'extension MicroPico) ou Thonny.
3. Renseigner les identifiants Wi-Fi (SSID et mot de passe) ainsi que l'adresse URL de l'API backend dans le fichier de configuration.
4. Téléverser les scripts sur le Pico W en renommant le script principal en `main.py` afin qu'il démarre automatiquement à la mise sous tension.

## 4. Configuration de la caméra sur le Raspberry Pi 5

1. Brancher la webcam USB sur le Raspberry Pi 5.
2. Installer et démarrer le service Motion :

   ```bash
   sudo apt update && sudo apt install motion -y
   ```

3. Configurer `/etc/motion/motion.conf` pour activer le flux local, la détection de mouvement et l'envoi automatique des clips `.mp4` vers le bucket Supabase.

---

# 17. Ressources

## Documentation officielle & Frameworks

* **React & TypeScript :** [react.dev](https://react.dev) — Documentation officielle pour la conception des composants et du typage fort.
* **Vite :** [vite.dev](https://vite.dev) — Guide de configuration du serveur de développement et du build de production.
* **Express.js :** [expressjs.com](https://expressjs.com) — Documentation du routage API REST et des middlewares Node.js.
* **Recharts :** [recharts.org](https://recharts.org) — Documentation des graphiques temporels utilisés pour l'historique climatique.
* **Vitest & Testing Library :** [vitest.dev](https://vitest.dev) — Guides pour l'écriture des tests unitaires et d'intégration avec jsdom.

## Base de données, Hébergement & Sécurité

* **Supabase Docs :** [supabase.com/docs](https://supabase.com/docs) — Documentation PostgreSQL et gestion des buckets Storage.
* **Docker & Docker Compose :** [docs.docker.com](https://docs.docker.com) — Conteneurisation des services Nginx, Node.js et Certbot.
* **Let's Encrypt / Certbot :** [certbot.eff.org](https://certbot.eff.org) — Mise en place et renouvellement automatique des certificats SSL/TLS.
* **RGPD (Autorité de Protection des Données, Belgique) :** [autoriteprotectiondonnees.be](https://www.autoriteprotectiondonnees.be) — Référentiel légal sur la minimisation des données et la sécurité des traitements.

## Embarqué & IoT

* **MicroPython (Raspberry Pi Pico W) :** [docs.micropython.org](https://docs.micropython.org) — Documentation des modules `machine`, `network`, `ntptime`, `urequests` et `ujson`.
* **Motion Project :** [motion-project.github.io](https://motion-project.github.io) — Documentation sur le streaming vidéo et la détection de mouvement sous Linux.
* **Guides d'élevage (Python regius) :** Fiches techniques d'herpétologie sur les gradients thermiques (point chaud/froid), l'hygrométrie et les cycles de mue du python royal.

# 19. US Perso

| Etudiant| US |
| :--- | :--- |
| Kylian Mostin-Vanderplanck | Gestionnaire de compte, création de la famille, un chef de famille peut déclarer une mue mais les membres non. Les membres de la famille voient les informations du Pico du chef de la famille |
| Léo Lelievre | Déclaration de mue à une heure précise pour pouvoir surveiller si le cycle de mue suit bien son cours |
| Ethan Scherlippens | Détection de la température par le Pico pour surveiller la température pour le serpent |
| Arnaud Peeters | Déclaration du cycle jour/nuit pour pouvoir gérer la lumière en fonction de l'heure, le temps sera adapté pour le serpent |
| Lucas Schenkel | Historique des données, un graphique qui montre l'histoire des données sur des temps précis pour pouvoir surveiller les moments où on ne peut pas surveiller le serpent |
| Mustafa Hasanov | Détection de déplacement avec la caméra, permet de surveiller les derniers déplacements sur la caméra en indiquant dans un carré/rectangle ce qui bouge en enregistrant les derniers déplacements du serpent |
| Noah Ketels | La direction artistique du site web |