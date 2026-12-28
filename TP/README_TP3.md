# TP3: Évaluation des modèles

# 1. Description du TP

Ce TP a pour objectif d'évaluer les performances d'un modèle de classification en utilisant Python et la bibliothèque Scikit-learn.
Le modèle utilisé est Random Forest, un algorithme qui combine plusieurs arbres de décision.
L'évaluation repose sur différentes métriques ainsi que sur une validation croisée permettant d'analyser la stabilité des performances du modèle.

# 2. Dataset utilisé

Le dataset utilisé est Digits, disponible directement dans Scikit-learn.
Il contient 1 797 images de chiffres manuscrits allant de 0 à 9.
Chaque image possède une dimension de 8 × 8 pixels, représentée par 64 caractéristiques numériques.
L'objectif est de prédire le chiffre représenté par chaque image.

# 3. Bibliothèques utilisées

Ce TP utilise principalement :
- Scikit-learn, une bibliothèque Python dédiée au Machine Learning.
- Le module sklearn.datasets permet de charger le dataset Digits.
- sklearn.model_selection sert à séparer les données d'entraînement et de test et à effectuer la validation croisée.
- sklearn.ensemble permet d'utiliser le modèle Random Forest.
- sklearn.metrics permet de calculer les métriques d'évaluation et d'afficher la matrice de confusion.
- Matplotlib est utilisé pour visualiser graphiquement la matrice de confusion.

# 4. Préparation et entraînement du modèle

Les données sont divisées en deux ensembles :
75 % pour l'entraînement et 25 % pour le test.
Le modèle Random Forest est entraîné avec 100 arbres de décision.
Après l'entraînement, il effectue des prédictions sur les données de test afin d'évaluer sa capacité à reconnaître les chiffres manuscrits.

# 5. Évaluation et validation du modèle

Les performances du modèle sont évaluées à l'aide de plusieurs métriques :
l'accuracy, la précision, le rappel et le F1-score.
La matrice de confusion permet d'identifier les chiffres correctement classés ainsi que les erreurs de prédiction.

Une validation croisée stratifiée à cinq plis est également réalisée afin d'évaluer le modèle sur différentes répartitions des données.
Les scores obtenus permettent de calculer l'accuracy moyenne et l'écart-type, afin d'analyser la stabilité des performances du modèle.

Enfin, la matrice de confusion est représentée graphiquement pour faciliter l'interprétation des résultats.
