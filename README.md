Mini-Projet DevOps – Annuaire de Contacts
Membres du projet

1. BENAMARA Roufaida
2. NAFIR Khaoula

1. Présentation du projet

Ce mini-projet consiste à industrialiser une application web de gestion d'annuaire de contacts développée avec Python et Flask.

L'objectif est d'utiliser Docker et GitHub Actions pour automatiser les étapes Build, Test et Deploy.

2. Technologies utilisées

- Python 3.12
- Flask
- Docker
- GitHub Actions
- GitHub Container Registry (GHCR)
- Pytest

3. Containerisation

Un Dockerfile a été créé pour construire une image Docker de l'application.

L'application fonctionne sur le port 5000.

Un volume Docker est utilisé pour assurer la persistance du fichier contacts.csv.

4. Pipeline CI/CD

Le pipeline GitHub Actions comporte trois étapes :

Build

Construction de l'image Docker et publication sur GitHub Container Registry.

Test

Installation des dépendances et exécution des tests automatisés avec Pytest.

Deploy

Récupération de l'image Docker, lancement du conteneur et vérification du démarrage de l'application.

5. Résultats

Les trois étapes du pipeline CI/CD ont été exécutées avec succès.

L'application a été testée localement avec Docker et la persistance des contacts a été vérifiée après redémarrage du conteneur.

6. Dépôt GitHub

https://github.com/rofeida20/annuaire-contacts-csv

7. Difficultés rencontrées et solutions

- Problème de démarrage de Docker Desktop : démarrage du moteur Docker.
- Erreur dans la commande Docker Build : ajout du chemin courant ".".
- Vérification de la persistance des données : utilisation d'un volume Docker.
- Configuration du pipeline : séparation des étapes Build, Test et Deploy.
- 8. Exécution de l'application avec Docker

Pour télécharger l'image Docker :

docker pull ghcr.io/rofeida20/annuaire-contacts-csv:latest

Pour lancer le conteneur :

docker run -d -p 5000:5000 --name contacts-app ghcr.io/rofeida20/annuaire-contacts-csv:latest

Pour accéder à l'application :

http://localhost:5000

9. Docker Registry

L'image Docker est publiée sur GitHub Container Registry (GHCR).

Image :
"ghcr.io/rofeida20/annuaire-contacts-csv:latest"

10. Conclusion

Ce projet nous a permis de mettre en pratique les concepts DevOps à travers la conteneurisation avec Docker et l'automatisation CI/CD avec GitHub Actions.
11. Captures d'écran

Image Docker publiée sur GHCR

"Docker Image" (screenshots/docker-image.png)

Pipeline CI/CD réussi

"Pipeline Success" (screenshots/pipeline-success.png)
