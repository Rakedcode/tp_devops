# TP DevOps - GitHub Actions

Application Flask simple avec pipeline CI/CD automatisé via GitHub Actions.

## Description

L'API expose deux routes :
- `GET /` : message de bienvenue et version de l'application
- `GET /health` : endpoint de health heck, renvoie `{"status": "ok"}`

## Structure du projet

├── app.py # Application Flask
├── test_app.py # Tests unitaires (pytest)
├── requirements.txt # Dépendances Python
├── Dockerfile # Image Docker de l'application
├── .dockerignore # Fichiers exclus du build Docker
└── .github/workflows/ci.yml # Pipeline CI/CD

## Lancer en local

```bash
pip install -r requirements.txt
python app.py
```

L'app est accessible sur `http://localhost:5000`.

## Lancer les tests

```bash
pytest -v
```

## Docker

```bash
docker build -t tp-devops .
docker run -d -p 5000:5000 --name test tp-devops
curl http://localhost:5000/health
docker stop test && docker rm test
```

## CI/CD

Le workflow GitHub Actions (`.github/workflows/ci.yml`) se déclenche à chaque `push` ou `pull_request` sur `main` :

1. **Job `test`** : installe les dépendances et exécute les tests pytest
2. **Job `docker`** : si les tests passent, build l'image Docker et vérifie que le conteneur répond correctement sur `/health`

Résultats visibles dans l'onglet **Actions** du repository.