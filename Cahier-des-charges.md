**Cahier des charges : Projet "BadProjectAI"**

**1. Introduction**

Le projet "BadProjectAI" vise à développer une application web utilisant le framework Django, permettant aux utilisateurs de déterminer leur humeur en temps réel à travers un système de chat. L'application utilisera l'outil d'analyse de sentiments VADER (Valence Aware Dictionary and sEntiment Reasoner) pour évaluer l'humeur des utilisateurs en fonction de leurs messages textuels.

**2. Objectifs**

- Créer une plateforme web interactive permettant aux utilisateurs de communiquer via un chat.
- Intégrer l'outil VADER pour analyser le sentiment des messages textuels des utilisateurs et déterminer leur humeur.
- Afficher les résultats de l'analyse de sentiment dans le chat en temps réel.
- Permettre aux utilisateurs de visualiser leur historique de conversation et les résultats d'analyse de sentiment associés.

**3. Fonctionnalités principales**

**3.1. Interface Utilisateur**

- Authentification des utilisateurs (inscription, connexion).
- Interface de chat conviviale permettant aux utilisateurs de saisir et d'envoyer des messages.
- Affichage en temps réel des messages envoyés par les utilisateurs et des résultats d'analyse de sentiment associés.
- Historique des conversations avec les résultats d'analyse de sentiment archivés.

**3.2. Analyse de Sentiment**

- Intégration de l'outil VADER pour l'analyse de sentiment des messages textuels.
- Traitement des messages entrants en temps réel pour évaluer le sentiment.
- Attribution d'une polarité (positive, négative, neutre) à chaque message en fonction de l'analyse de sentiment.

**3.3. Gestion des Utilisateurs**

- Authentification des utilisateurs avec gestion des sessions.
- Possibilité de modifier le profil utilisateur (photo, nom, etc.).
- Fonctionnalités de gestion de compte utilisateur (modification de mot de passe, suppression de compte, etc.).

**4. Technologies utilisées**

- Framework Django pour le développement backend.
- Base de données SQLite pour le stockage des données utilisateur et des messages.
- Bibliothèque VADER pour l'analyse de sentiment.
- HTML, CSS, JavaScript pour le développement frontend.

**5. Contraintes Techniques**

- L'application doit être développée en utilisant Python 3.x et Django.
- Assurer la sécurité des données utilisateur en implémentant des mécanismes d'authentification robustes.
- Optimiser les performances de l'application pour gérer un grand nombre d'utilisateurs et de messages en temps réel.

**6. Livrables**

- Code source complet de l'application.
- Documentation détaillée du code, y compris les instructions d'installation et de déploiement.
- Test unitaire pour garantir la fiabilité et la stabilité de l'application.
- Rapport final décrivant les fonctionnalités implémentées, les défis rencontrés et les perspectives d'amélioration.

**7. Calendrier et Budget**

- Le projet sera réalisé sur une période de [X mois/semaines].
- Le budget alloué pour le projet est de [montant].

**8. Responsabilités**

- L'équipe de développement est responsable de la conception, du développement et du déploiement de l'application conformément aux spécifications fournies.
- Le client est responsable de fournir les ressources nécessaires et de valider les étapes clés du projet.

**9. Acceptation**

Le projet sera considéré comme terminé une fois que toutes les fonctionnalités spécifiées auront été implémentées et que le client aura validé les livrables conformément aux exigences convenues.

**10. Références**

- [Lien vers la documentation de VADER](https://github.com/cjhutto/vaderSentiment)
- [Documentation officielle de Django](https://docs.djangoproject.com/en/stable/)