
# Annuaire de Contacts — Projet DevOps

## 1. Présentation du projet

Ce mini-projet consiste à mettre en place une chaîne CI/CD pour une application web de gestion d'un annuaire de contacts développée avec Python et Flask.

L'objectif est d'automatiser les étapes de construction, de test et de déploiement de l'application à l'aide de Docker et GitHub Actions.

## 2. Membres de l'équipe

- Nom et prénom : BERDANE Fatima Zina Ibtihel
- Formation : M1 SI
- Matière : DevOps
- Année universitaire : 2026-2027

## 3. Technologies utilisées

- Python
- Flask
- Pytest
- Git et GitHub
- Docker
- GitHub Actions
- GitHub Container Registry (GHCR)

## 4. Structure du projet

- `app.py` : application web Flask.
- `contacts.csv` : fichier de stockage des contacts.
- `test_app.py` : tests automatisés avec Pytest.
- `requirements.txt` : dépendances Python.
- `Dockerfile` : configuration de l'image Docker.
- `.dockerignore` : fichiers exclus de la construction Docker.
- `.github/workflows/ci-cd.yml` : définition du pipeline CI/CD.

## 5. Containerisation avec Docker

L'application est exécutée dans un conteneur Docker et accessible sur le port 5000.

La persistance des données est assurée par un volume Docker nommé `contacts-data`, monté dans le répertoire `/data`.

Le fichier CSV est utilisé depuis le répertoire de travail `/data`, sans modification du code original de l'application.

### Commandes utilisées

```bash
docker build -t annuaire-contacts:1.0 .
docker volume create contacts-data
docker run -d --name annuaire-contacts -p 5000:5000 -v contacts-data:/data annuaire-contacts:1.0
```

La persistance a été vérifiée en arrêtant et en supprimant le conteneur, puis en le recréant avec le même volume.

## 6. Pipeline CI/CD

Le pipeline est automatisé avec GitHub Actions et déclenché à chaque push sur la branche `main`.

Il comporte trois étapes séquentielles :

### Build
- Construction de l'image Docker.
- Publication de l'image sur GitHub Container Registry.

### Test
- Installation des dépendances Python.
- Exécution des tests automatisés avec Pytest.

### Deploy
- Récupération de l'image publiée.
- Création d'un volume Docker.
- Démarrage du conteneur.
- Vérification de la disponibilité de l'application sur le port 5000.

## 7. Captures d'écran

Ajouter ici les captures d'écran suivantes :

- Résultat des tests Pytest.
- Construction de l'image Docker.
- Application accessible sur localhost:5000.
- Vérification de la persistance des contacts.
- Pipeline GitHub Actions réussi.
- Image publiée sur GHCR.

## 8. Difficultés rencontrées et solutions

| Difficulté | Solution |
|---|---|
| Gestion de l'environnement Python | Utilisation d'un environnement virtuel et installation des dépendances. |
| Persistance des données CSV | Utilisation d'un volume Docker nommé. |
| Construction de l'image Docker | Création d'un Dockerfile adapté à l'application Flask. |
| Automatisation des étapes | Configuration d'un pipeline GitHub Actions séquentiel. |
| Publication de l'image | Authentification à GHCR avec le GITHUB_TOKEN. |

## 9. Dépôt GitHub

Repository : https://github.com/ibtihel-berdane/annuaire-contacts-csv

## 10. Image Docker

[View Docker Image on GHCR](https://github.com/ibtihel-berdane/annuaire-contacts-csv/pkgs/container/annuaire-contacts-csv)

### Pytest Results
![Pytest results](./screenshots/pytest.png)

### Docker Image Build
![Docker build](./screenshots/docker-build.png)

### Flask Application
![Flask application](./screenshots/application.png)

### Data Persistence
![Data persistence](./screenshots/persistence.png)

### GitHub Actions Pipeline
![CI/CD pipeline](./screenshots/pipeline-success.png)

### Published Docker Image
![GHCR package](./screenshots/ghcr-package.png)