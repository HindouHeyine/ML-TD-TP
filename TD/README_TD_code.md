#TD code: Détection d'anomalies avec Isolation Forest

# 1. Description du code

Ce code a pour objectif de mettre en pratique la détection d'anomalies à l'aide de l'algorithme Isolation Forest.
Il consiste à analyser des données d'équipements afin d'identifier les observations présentant un comportement inhabituel.
Le modèle est entraîné sans utiliser les étiquettes, puis ses performances sont évaluées à l'aide des classes réelles disponibles dans le dataset.

# 2. Dataset utilisé

Le dataset utilisé est equipment_anomaly_data.csv.
Il contient des observations relatives à des équipements, avec différentes caractéristiques numériques permettant d'analyser leur fonctionnement.

La colonne faulty indique l'état de chaque observation :
0 correspond à un équipement normal et 1 à un équipement défectueux.

L'objectif est de détecter automatiquement les observations anormales à partir des caractéristiques disponibles.

# 3. Bibliothèques utilisées

Ce TP utilise principalement :
- Pandas pour charger, manipuler et nettoyer les données.
- NumPy pour sélectionner et manipuler les données numériques.
- sklearn.ensemble pour utiliser l'algorithme Isolation Forest.
- sklearn.model_selection pour séparer les données d'entraînement et de test.
- sklearn.pipeline pour regrouper les différentes étapes de traitement.
- sklearn.impute pour remplacer les valeurs manquantes avec SimpleImputer.
- sklearn.preprocessing pour standardiser les variables avec StandardScaler.
- sklearn.metrics pour calculer les métriques d'évaluation du modèle.

# 4. Préparation et entraînement du modèle

Les données sont d'abord chargées et nettoyées afin de supprimer les lignes entièrement vides ainsi que les observations sans étiquette.

Les caractéristiques numériques sont ensuite sélectionnées pour l'entraînement.
Les étiquettes sont transformées afin de respecter le format utilisé par Isolation Forest : 1 pour les observations normales et -1 pour les anomalies.

Le dataset est divisé en deux ensembles :
70 % pour l'entraînement et 30 % pour le test.

Un pipeline est ensuite construit pour remplacer les valeurs manquantes, standardiser les variables et entraîner le modèle Isolation Forest.

Le modèle utilise 200 arbres et une contamination estimée à 10 %.

# 5. Évaluation du modèle

Les performances du modèle sont évaluées à l'aide de plusieurs métriques.

La matrice de confusion permet d'identifier les observations correctement classées ainsi que les erreurs de détection.

Le rapport de classification présente la précision, le rappel et le F1-score pour les observations normales et anormales.

Le ROC-AUC permet d'évaluer la capacité du modèle à distinguer les anomalies des observations normales.

Le PR-AUC, calculé ici avec average_precision_score, permet d'évaluer les performances de détection en tenant compte de la précision et du rappel.

# 6. Résultats obtenus et interprétation

Le modèle Isolation Forest a été évalué sur 2 302 observations, dont 230 anomalies et 2 072 observations normales.

La matrice de confusion montre que le modèle a correctement détecté 210 anomalies sur 230, tandis que 20 anomalies n'ont pas été identifiées. Il a également correctement reconnu 2 045 observations normales, avec 27 fausses alertes.

Le rapport de classification indique une précision de 89 %, un rappel de 91 % et un F1-score de 90 % pour la classe Anomalie. Ces résultats montrent que le modèle détecte une grande partie des anomalies, tout en produisant relativement peu de fausses alertes.

Les scores ROC-AUC de 0,9854 et PR-AUC de 0,9545 montrent une bonne capacité à distinguer les observations normales des anomalies.

Globalement, Isolation Forest présente de bonnes performances sur ce jeu de données, même si certaines anomalies restent non détectées.
