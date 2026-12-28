# Modèle choisi : Isolation Forest

Pourquoi ce modèle :

Il est conçu pour la détection d'anomalies. 
Il apprend sans étiquettes (non supervisé). 
Il est rapide et adapté aux grands volumes de données numériques.
Il prend en compte plusieurs mesures à la fois.
Il est disponible dans scikit-learn et simple à mettre en œuvre.


## Objectif
Détecter les équipements défaillants à partir de leurs mesures, avec l'algorithme
Isolation Forest.

## Contenu
- `maintenance_indus.ipynb` : code de la démonstration
- `equipment_anomaly_data.csv` : données
- `Isolation_FOREST_finalef.pdf` : rapport
- `Isolation_Forest_Presentation_derniere_version1.pptx` : présentation
  
# Source des données

Nom :Ensemble de données de surveillance 🖲️des équipements 🖥️industriels
Lien : https://www.kaggle.com/datasets/dnkumars/industrial-equipment-monitoring-dataset
Fichier utilisé : equipment_anomaly_data.csv (6 687 237 octets), contenant de nombreuses lignes vides que le code supprime

## Données
7 672 lignes utilisées, après suppression des lignes vides.

- Variables utilisées : `temperature`, `pressure`, `vibration`, `humidity`
- `equipment` : type d'équipement, non utilisé par le modèle
- `faulty` : 1 = défaillant, 0 = normal (utilisé pour la séparation et l'évaluation)

## Outils
- Python 3.14.0
- Jupyter Notebook
- pandas, numpy, scikit-learn

## Installation et exécution
```
pip install pandas numpy scikit-learn notebook
jupyter notebook maintenance_indus.ipynb
```
Placer le CSV dans le même dossier que le notebook, puis exécuter les cellules.

## Méthode
1. Séparation : 70 % entraînement, 30 % test (stratifiée, `random_state=42`)
2. Remplacement des valeurs manquantes par la moyenne
3. Normalisation (`StandardScaler`)
4. `IsolationForest` : 200 arbres, contamination 0,10

## Résultats sur le jeu de test (2 302 lignes)
Pour la classe Anomalie :

- Précision : 0,89
- Rappel : 0,91
- F1-score : 0,90
- ROC-AUC : 0,985
- PR-AUC : 0,954

210 anomalies détectées sur 230, avec 27 fausses alertes.

