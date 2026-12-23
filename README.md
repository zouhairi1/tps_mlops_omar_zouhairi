# TP MLOps — Détection de transactions frauduleuses

**Étudiant :** Omar Zouhairi — EMSI, module MLOps

Les 11 travaux pratiques du module, réalisés sur un même fil conducteur :
un modèle de détection de fraude, de l'entraînement jusqu'aux applications web et mobile.

## Où trouver quoi

| Document | Contenu |
|---|---|
| [`reponse_Tp/reponses_questions_tps.pdf`](reponse_Tp/reponses_questions_tps.pdf) | **Réponses à toutes les questions des TP 1 à 11** (source LaTeX : `.tex`) |
| [`project.md`](project.md) | Documentation générale du projet |
| [`MODEL_CARD.md`](MODEL_CARD.md) | Fiche du modèle |
| [`reports/`](reports/) | Comptes rendus des TP 6 à 11, graphiques et métriques |

## Les TP, dossier par dossier

| TP | Sujet | Fichiers principaux |
|---|---|---|
| 1 | Boîte à outils MLOps, suivi MLflow | `donnees.py`, `src/train.py`, `run_tp1.ps1`, `registre.py`, `etape6.py` |
| 2 | Pipeline MLOps simple | `pipeline.py`, `params.yaml`, `MLproject`, `src/preparer.py`, `src/entrainer.py`, `src/evaluer.py` |
| 3 | Modèles et artefacts dans MLflow | `src/train_complet.py` (expérience `tp3-registre` : modèle, artefacts, registre) |
| 4 | Versionner les données avec DVC | `dvc.yaml`, `dvc.lock`, `data/transactions.csv.dvc`, tags Git `v1`, `v2`, `v3` |
| 5 | AutoML et low-code | `workflows/fraude-tp5.ows` (Orange), `models/knime-automl/`, `models/fraude-gb.pkcls`, `src/automl.py` |
| 6 | Créer et déployer un modèle AutoML | `src/flaml_automl.py`, `src/h2o_automl.py`, `models/model_flaml.pkl`, `reports/tp6_*.md` |
| 7 | Automatiser les workflows | `flow_mlops.py` (Prefect), `nodered/flows.json` (Node-RED), `reports/tp7_*.md` |
| 8 | Explicabilité (XAI) | `src/xai_*.py`, `src/h2o_xai.py`, `src/equite.py`, `src/contrefactuel.py`, `src/journaliser.py`, `workflows/explication-tp8.ows`, `reports/tp8_compte_rendu.md` |
| 9 | Docker et Kubernetes | `fraude-api/` (`Dockerfile`, `k8s/deployment.yaml`, `k8s/service.yaml`), `reports/compte_rendu_tp_9_mlops.md` |
| 10 | Déployer et sécuriser l'API REST | `tp10-api/` (API, versions sécurisée et lente, `attaques/`), `reports/tp10_compte_rendu.md` |
| 11 | Applications web et mobile | `tp11-projet/` (API, `web_flask/`, `web_django/`, `app_mobile/`, `captures/`), `reports/tp11_compte_rendu.md` |

## Ce qui n'est pas dans le dépôt (volontairement)

- **Les données brutes** (`data/transactions.csv`) : suivies par DVC, comme demandé au TP 4.
  Git ne contient que le pointeur `.dvc` ; le fichier est dans le stockage DVC local.
  `python donnees.py` régénère le jeu de données.
- **La base et les artefacts MLflow** (`mlflow.db`, `mlartifacts/`, environ 430 Mo) : trop volumineux pour Git.
  Les résultats sont dans les comptes rendus et les captures.
- **L'environnement Python** (`.venv/`).
