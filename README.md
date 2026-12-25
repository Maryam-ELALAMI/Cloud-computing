# PlagCode — Détection de similarité de code (Docker / Compose)

PlagCode est une application web multi-conteneurs qui compare des fichiers de code source (au minimum via **tokenisation + Jaccard**) et affiche des rapports de similarité.

Ce dépôt constitue la variante orientée déploiement du [projet PlagCode-BigData](https://github.com/Maryam-ELALAMI/PlagCode-BigData), centrée sur l'infrastructure conteneurisée : Docker + Docker Compose, réseau dédié, variables d’environnement, persistance des données.

## ✅ Architecture (Mini Projet 3)

La partie « obligatoire » du mini-projet est bien présente :

- **Container 1 — Web Server (Nginx)** : sert le frontend (build statique) + reverse-proxy `/api/*` vers le backend.
- **Container 2 — Application (Python)** : service `api`.
- **Container 3 — Base de données (PostgreSQL)** : service `postgres`.

L’application fonctionne aussi avec des services d’infrastructure supplémentaires (Kafka/Redis/MinIO + workers) car elle traite les scans sous forme de pipeline évènementiel. Ces containers restent **de la configuration/déploiement** (pas de modification de logique métier).

Schéma simplifié :

```
Navigateur
   │
   │  http://localhost:8082
   ▼
  web (nginx)
   ├── /           -> fichiers statiques (frontend)
   └── /api/*      -> proxy -> api:8000
                    
  api (python)
   ├── Postgres (statuts, résultats, alertes)
   ├── MinIO (fichiers uploadés)
   └── Kafka/Redis (pipeline + cache)
```

## 🚀 Démarrage rapide

### 1) Pré-requis

- Docker Desktop installé et démarré.

### 2) Variables d’environnement

1. Copier le fichier d’exemple :
   - Exécute `python scripts/create_dev_env.py` pour générer un `.env` local avec des identifiants aléatoires.
2. Adapter au besoin (utilise uniquement des identifiants de développement locaux et remplace-les pour tout environnement partagé).

### 3) Lancer l’application

```bash
docker compose up -d --build
```

### 4) Accès (ports)

- **Site web (Nginx + Frontend)** : http://localhost:8082
- **API (direct)** : http://localhost:8001
- **PostgreSQL** : `localhost:5432`
- **MinIO Console** : http://localhost:9001

### 5) Arrêter

```bash
docker compose down
```

## 🗄️ Données stockées (résumé)

- **PostgreSQL** (source of truth)
  - `scans` : statuts + progression + logs
  - `files` : metadata des fichiers + clé MinIO (`object_key`)
  - `results` : paires comparées + score + détails JSON
  - `alerts` : erreurs/alertes visualisables dans l’UI
- **MinIO** : fichiers uploadés (stockage objet)
- **Redis** : cache (accélération), pas une source de vérité

## 🧰 Commandes d’administration (à mettre dans le rapport)

- Voir les containers :
  ```bash
  docker ps
  ```

- État du projet :
  ```bash
  docker compose ps
  ```

- Logs (exemples) :
  ```bash
  docker compose logs -f web
  docker compose logs -f api
  docker compose logs -f postgres
  ```

- Ressources (CPU/RAM) :
  ```bash
  docker stats
  ```

- Stop sans supprimer :
  ```bash
  docker compose stop
  ```

- Supprimer containers + réseau (garde les volumes nommés, sauf si tu ajoutes `-v`) :
  ```bash
  docker compose down
  ```

## 🧪 Utilisation de l’application

1. Ouvrir http://localhost:8082
2. Uploader au moins 2 fichiers
3. Lancer un scan
4. Consulter les résultats, la comparaison et les alertes

## 🔁 Portabilité (exécution sur un autre PC)

1. Installer Docker Desktop.
2. Copier le dossier du projet.
3. Exécuter `python scripts/create_dev_env.py` (ou configurer les valeurs de `.env.example` manuellement).
4. Lancer `docker compose up -d --build`.

L’isolation est assurée par Docker (chaque service dans son container) et la communication par un réseau dédié Compose (`plagcode-net`).

## 🧯 Dépannage (les 3 soucis les plus fréquents)

- **Port déjà utilisé** (ex: 8082/8001/5432/9001) : change le port côté gauche dans `docker-compose.yml`.
- **Ancien container “orphan”** :
  ```bash
  docker compose up -d --remove-orphans
  ```
- **Réinitialiser complètement (⚠️ supprime les données)** :
  ```bash
  docker compose down -v
  ```


## Unit tests / Tests unitaires

From the repository root, run:

```bash
python -m unittest discover -s backend/tests -v
```

These lightweight tests cover normalization, tokenization, Jaccard overlap and empty inputs. They do not require Docker or validate the complete Kafka/MinIO/PostgreSQL pipeline.


## Secure local setup and integration tests

Generate fresh local credentials with `python scripts/create_dev_env.py` rather than using literal placeholder values from `.env.example`. See [SECURITY.md](SECURITY.md) for migration of an existing `.env`, port restrictions, and the end-to-end integration test. The CI workflow uses disposable test data only.
