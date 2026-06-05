# Segmentation de clients — Olist (clustering)

Projet de **segmentation client** pour Olist, place de marché e-commerce brésilienne. L'objectif : identifier des profils de clients exploitables par une équipe marketing, à partir de leur comportement d'achat.

## Objectifs

1. Comprendre les différents types de clients via leur comportement d'achat
2. Proposer une segmentation actionnable
3. Recommander une fréquence de mise à jour du modèle

## Méthodologie

### 1 — Analyse exploratoire (`1-Notebook_EDA.ipynb`)
- Fusion des différents jeux de données Olist
- Nettoyage et préparation
- Création des variables clients

### 2 — Modélisation (`2-Notebook_Modelisation.ipynb`)
- **Approche RFM** : Récence (jours depuis la dernière commande), Fréquence (nombre de commandes), Montant (total dépensé)
- **K-Means** pour regrouper les clients similaires
- **Méthode du coude** pour le choix du nombre de clusters

### 3 — Stabilité du modèle (`3-Notebook_ARI.ipynb`)
- **ARI (Adjusted Rand Index)** pour mesurer la similarité entre deux clusterings
- Simulation de l'évolution des segments dans le temps
- Recommandation sur la fréquence de ré-entraînement

## Segments identifiés

| Cluster | Profil | Caractéristiques |
|---------|--------|------------------|
| 0 | Clients occasionnels | Faible fréquence, montant moyen |
| 1 | Bons clients | Fréquence élevée, bonne satisfaction |
| 2 | Clients à risque | Faible satisfaction, réclamations |
| 3 | Clients premium | Montant élevé, fidèles |

**Recommandation :** ré-entraînement mensuel du modèle selon l'évolution de l'ARI.

## Stack

- Python 3 — Pandas, NumPy
- Scikit-learn (KMeans, StandardScaler, adjusted_rand_score)
- Matplotlib, Seaborn

## Données

Les données ne sont pas versionnées (volumineuses). Télécharge-les sur Kaggle :
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

Place les fichiers CSV à la racine du projet, puis exécute les notebooks dans l'ordre (1 → 2 → 3).

## Installation

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Auteurs

Projet de groupe — Silène, Gautier, Meriem Abdelouahed.
Formation Développeur en Intelligence Artificielle (Simplon x Microsoft).
