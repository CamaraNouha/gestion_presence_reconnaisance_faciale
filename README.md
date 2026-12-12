# ENIAD Présence — Gestion de présence par reconnaissance faciale et géolocalisation

Application mobile intelligente qui automatise la prise de présence des étudiants de l'**École Nationale de l'Intelligence Artificielle et du Digital (ENIAD) de Berkane**. Pour valider son pointage, l'étudiant prend un selfie. Le serveur vérifie alors **son identité** par reconnaissance faciale et **sa présence physique** par géolocalisation.

> Projet de Fin d'Année (PFA) — Cycle ingénieur, filière Intelligence Artificielle — 2025/2026

<p align="center">
  <img src="docs/screenshots/01_connexion.png" width="200" alt="Écran de connexion">
  &nbsp;
  <img src="docs/screenshots/13_pointage.png" width="200" alt="Pointage par reconnaissance faciale">
  &nbsp;
  <img src="docs/screenshots/10_suivi_temps_reel.png" width="200" alt="Suivi des présences en temps réel">
</p>

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-YuNet%20%2B%20SFace-5C3EE8?logo=opencv&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?logo=celery&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase%20Cloud%20Messaging-FFCA28?logo=firebase&logoColor=black)

---

## Sommaire

- [Problématique](#problématique)
- [Fonctionnalités](#fonctionnalités)
- [Architecture](#architecture)
- [Conception UML](#conception-uml)
- [Processus de pointage](#processus-de-pointage)
- [Stack technique](#stack-technique)
- [Résultats des tests](#résultats-des-tests)
- [Installation](#installation)
- [Structure du projet](#structure-du-projet)
- [Captures d'écran](#captures-décran)
- [Limites et perspectives](#limites-et-perspectives)
- [Auteurs](#auteurs)

---

## Problématique

L'appel nominal et les feuilles d'émargement prennent du temps sur les cours, produisent des erreurs et permettent la fraude : un étudiant peut signer pour un camarade absent. Les solutions existantes (QR code, badges RFID, bornes biométriques) demandent du matériel coûteux, ou ne vérifient pas à la fois **qui** pointe et **où** il se trouve.

ENIAD Présence combine les deux vérifications, directement depuis le smartphone de l'étudiant, sans aucun matériel à installer.

## Fonctionnalités

### Administrateur
- Création et gestion des comptes étudiants et professeurs
- **Import en masse** des étudiants depuis un fichier CSV ou Excel, avec un rapport d'erreurs ligne par ligne
- Création des modules, affectation des professeurs et gestion des inscriptions

### Professeur
- Ouverture d'une session de pointage : position de la salle enregistrée et délai de pointage configurable
- **Suivi des présences en temps réel** et correction manuelle d'un statut
- Clôture de la session avec bilan statistique
- **Export des relevés** au format Excel ou CSV

### Étudiant
- Ajout d'une photo de référence lors de la première connexion
- **Pointage par selfie**, vérifié automatiquement (visage + position)
- Consultation de l'historique de présence

### Système
- **Notifications push** (Firebase Cloud Messaging) à l'ouverture et à la clôture des sessions
- **Marquage automatique des absents** à l'expiration du délai (Celery + Redis)
- Authentification **JWT** avec contrôle d'accès par rôle, mots de passe hachés avec bcrypt
- Documentation interactive de l'API générée par FastAPI (Swagger UI)

## Architecture

Architecture client-serveur : un backend FastAPI monolithique et modulaire, déployé en **4 conteneurs Docker**.

```mermaid
flowchart LR
    App["Application mobile<br/>Flutter"] -- "REST + JWT" --> API["API<br/>FastAPI"]
    API --> DB[("PostgreSQL<br/>+ pgvector")]
    API -- "tâches" --> Redis[("Redis<br/>broker")]
    Redis --> Worker["Worker<br/>Celery"]
    Worker --> DB
    API -- "notifications" --> FCM["Firebase Cloud<br/>Messaging"]
    FCM -- "push" --> App
```

| Conteneur | Rôle |
|---|---|
| `api` | Logique métier, reconnaissance faciale, accès à la base de données |
| `db` | PostgreSQL 16 avec l'extension pgvector (stockage des empreintes faciales) |
| `redis` | Courtier de messages entre l'API et le worker |
| `worker` | Tâches en arrière-plan, comme le marquage automatique des absences |

<details>
<summary>Schéma d'architecture détaillé</summary>
<br>
<p align="center"><img src="docs/diagrams/architecture.png" width="600" alt="Architecture du système"></p>
</details>

## Conception UML

<details>
<summary>Diagramme de cas d'utilisation</summary>
<br>
<p align="center"><img src="docs/diagrams/cas_utilisation.png" width="700" alt="Diagramme de cas d'utilisation"></p>
</details>

<details>
<summary>Diagramme de classes</summary>
<br>
<p align="center"><img src="docs/diagrams/diagramme_classes.png" width="700" alt="Diagramme de classes"></p>
</details>

## Processus de pointage

```mermaid
flowchart TD
    A["Selfie + position GPS<br/>envoyés par l'application"] --> B{"Étudiant dans le<br/>rayon autorisé ?"}
    B -- Non --> R1["Pointage refusé"]
    B -- Oui --> C["Détection du visage<br/>(YuNet)"]
    C --> D{"Visage détecté ?"}
    D -- Non --> R2["Pointage refusé"]
    D -- Oui --> E["Empreinte faciale de 128 dimensions<br/>(SFace)"]
    E --> F{"Similarité cosinus avec<br/>l'empreinte de référence ≥ 0,363 ?"}
    F -- Non --> R3["Pointage refusé"]
    F -- Oui --> G["Présence validée et enregistrée"]
```

- **Géolocalisation** : le serveur calcule la distance entre l'étudiant et la position enregistrée pour la session, puis la compare au rayon autorisé.
- **Détection** : YuNet localise le visage dans l'image.
- **Empreinte** : SFace transforme le visage en un vecteur de 128 nombres.
- **Comparaison** : la similarité cosinus avec l'empreinte de référence doit atteindre 0,363, le seuil recommandé par OpenCV pour SFace.
- **Confidentialité** : seule l'empreinte vectorielle est stockée, jamais la photo.

## Stack technique

| Domaine | Technologies |
|---|---|
| Application mobile | Flutter (Dart) |
| Backend | Python, FastAPI, Uvicorn, SQLAlchemy, Alembic, Pydantic |
| Reconnaissance faciale | OpenCV — YuNet (détection), SFace (empreintes) |
| Base de données | PostgreSQL 16 + pgvector |
| Tâches asynchrones | Celery + Redis |
| Notifications | Firebase Cloud Messaging |
| Sécurité | JWT, bcrypt |
| Export | openpyxl (Excel), CSV |
| DevOps | Docker, Docker Compose, Git/GitHub, GitHub Actions |

## Résultats des tests

| Test | Résultat |
|---|---|
| Reconnaissance faciale en conditions normales | **20/20 étudiants reconnus** |
| Tentative de pointage avec le visage d'une autre personne | **Rejetée** |
| Géolocalisation (rayons de 20 m, 50 m et 200 m) | Accepté dans le périmètre, refusé en dehors |
| Test de charge (script de connexions simultanées) | **70 utilisateurs simultanés** supportés |

## Installation

### Prérequis
- [Docker](https://www.docker.com/) et Docker Compose
- [Flutter SDK](https://docs.flutter.dev/get-started/install) pour l'application mobile
- Un projet Firebase avec Cloud Messaging activé

### 1. Cloner le dépôt

```bash
git clone https://github.com/CamaraNouha/gestion_presence_reconnaisance_faciale.git
cd gestion_presence_reconnaisance_faciale
```

### 2. Configurer le backend

1. Créer les fichiers `.env` attendus par `docker-compose.yml` : identifiants PostgreSQL, clé secrète JWT, URL Redis.
2. Placer la clé du compte de service Firebase dans `firebase_credentials.json`, à l'emplacement indiqué dans `docker-compose.yml`.
3. Télécharger les modèles ONNX **YuNet** et **SFace** depuis [OpenCV Zoo](https://github.com/opencv/opencv_zoo) et les placer dans le dossier des modèles monté par `docker-compose.yml`.

> ⚠️ Ne jamais committer les fichiers `.env` ni `firebase_credentials.json`.

### 3. Lancer les services

```bash
docker compose up --build
```

| Service | Adresse |
|---|---|
| API | http://localhost:8000 |
| Documentation Swagger | http://localhost:8000/docs |
| PostgreSQL | localhost:5433 |
| Redis | localhost:6379 |

### 4. Lancer l'application mobile

```bash
cd frontend
flutter pub get
flutter run
```

Pensez à configurer l'adresse de l'API dans l'application, ainsi que le fichier Firebase de l'application Android.

## Structure du projet

```
gestion_presence_reconnaisance_faciale/
├── .github/workflows/   # Intégration continue (GitHub Actions)
├── backend/             # API FastAPI, reconnaissance faciale, tâches Celery
├── docs/                # Diagrammes et captures d'écran du README
├── frontend/            # Application mobile Flutter
├── docker-compose.yml   # Orchestration des 4 services
└── README.md
```

## Captures d'écran

### Administrateur

| Connexion | Tableau de bord | Gestion des utilisateurs | Import en masse |
|---|---|---|---|
| <img src="docs/screenshots/01_connexion.png" width="180" alt="Connexion"> | <img src="docs/screenshots/03_admin_tableau_de_bord.png" width="180" alt="Tableau de bord"> | <img src="docs/screenshots/04_gestion_utilisateurs.png" width="180" alt="Gestion des utilisateurs"> | <img src="docs/screenshots/05_import_etudiants.png" width="180" alt="Import en masse"> |

| Gestion des modules | Nouveau module |
|---|---|
| <img src="docs/screenshots/06_gestion_modules.png" width="180" alt="Gestion des modules"> | <img src="docs/screenshots/07_nouveau_module.png" width="180" alt="Nouveau module"> |

### Professeur

| Tableau de bord | Session en cours | Suivi en temps réel | Historique des sessions |
|---|---|---|---|
| <img src="docs/screenshots/08_prof_tableau_de_bord.png" width="180" alt="Tableau de bord"> | <img src="docs/screenshots/09_session_en_cours.png" width="180" alt="Session en cours"> | <img src="docs/screenshots/10_suivi_temps_reel.png" width="180" alt="Suivi en temps réel"> | <img src="docs/screenshots/11_historique_sessions.png" width="180" alt="Historique des sessions"> |

| Export Excel / CSV |
|---|
| <img src="docs/screenshots/16_export.png" width="180" alt="Export Excel / CSV"> |

### Étudiant

| Ajout de la photo | Tableau de bord | Pointage | Historique |
|---|---|---|---|
| <img src="docs/screenshots/02_ajout_photo.png" width="180" alt="Ajout de la photo"> | <img src="docs/screenshots/12_etudiant_tableau_de_bord.png" width="180" alt="Tableau de bord"> | <img src="docs/screenshots/13_pointage.png" width="180" alt="Pointage"> | <img src="docs/screenshots/14_historique_etudiant.png" width="180" alt="Historique"> |

| Notifications push |
|---|
| <img src="docs/screenshots/15_notifications.png" width="180" alt="Notifications push"> |

### Documentation de l'API (Swagger UI)

<details>
<summary>Voir les endpoints</summary>
<br>

![Authentification](docs/screenshots/swagger_authentification.png)
![Administration](docs/screenshots/swagger_administration.png)
![Sessions](docs/screenshots/swagger_sessions.png)
![Utilisateurs](docs/screenshots/swagger_utilisateurs.png)
![Pointage et export](docs/screenshots/swagger_pointage_export.png)
</details>

## Limites et perspectives

**Limites identifiées lors des tests**
- La reconnaissance échoue avec des lunettes de soleil ou en faible luminosité.
- Sans détection de vivacité, une photo de l'étudiant présentée à la caméra peut être acceptée.

**Pistes d'amélioration**
- Ajouter une **détection de vivacité** (liveness detection) contre la fraude par photo.
- Tester des modèles de reconnaissance plus robustes, exécutés sur GPU ou dans le cloud.
- Déployer l'application sur iOS et l'étendre à d'autres établissements.

## Auteurs

- **Nouha Camara** — [GitHub](https://github.com/CamaraNouha) · [LinkedIn](https://www.linkedin.com/in/nouha-camara-1aa150285/)
- **Abdoulaye Djilla**

Encadrant : **Pr. Mostafa Allaoui** — ENIAD Berkane, Université Mohammed Premier

## Références

- W. Wu, H. Peng, S. Yu, *YuNet: A Tiny Millisecond-level Face Detector*, Machine Intelligence Research, 2023.
- Y. Zhong, W. Deng, *SFace: Sigmoid-Constrained Hypersphere Loss for Robust Face Recognition*, IEEE TIP, 2021.
- [OpenCV — DNN-based Face Detection and Recognition](https://docs.opencv.org/4.x/d0/dd4/tutorial_dnn_face.html)
