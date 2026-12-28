# TP5: Optimisation des hyperparamètres avec SVM

# 1. Description du TP

Ce TP a pour objectif d'entraîner et d'optimiser un modèle de classification en utilisant l'algorithme Support Vector Machine (SVM).
Il consiste à construire un premier modèle, puis à améliorer ses performances en recherchant les meilleurs hyperparamètres à l'aide de GridSearchCV.
Les résultats du modèle initial et du modèle optimisé sont ensuite comparés afin d'évaluer l'effet de l'optimisation.

# 2. Dataset utilisé

Le dataset utilisé est Breast Cancer, disponible directement dans Scikit-learn.
Il contient 569 observations correspondant à des tumeurs mammaires, décrites par 30 caractéristiques numériques.
Chaque observation appartient à l'une des deux classes : maligne ou bénigne.
L'objectif est de prédire la classe d'une tumeur à partir de ses caractéristiques.

# 3. Bibliothèques utilisées

Ce TP utilise principalement :
- Pandas pour manipuler et explorer les données.
- Scikit-learn, une bibliothèque Python dédiée au Machine Learning.
- sklearn.datasets pour charger le dataset Breast Cancer.
- sklearn.model_selection pour séparer les données et rechercher les meilleurs hyperparamètres avec GridSearchCV.
- sklearn.pipeline pour regrouper les étapes de standardisation et de classification.
- sklearn.preprocessing pour standardiser les variables avec StandardScaler.
- sklearn.svm pour entraîner le modèle SVM.
- sklearn.metrics pour calculer les métriques d'évaluation et comparer les performances des modèles.

# 4. Préparation et entraînement du modèle

Les données sont d'abord chargées et explorées afin de vérifier leur structure et la présence éventuelle de valeurs manquantes.
Elles sont ensuite divisées en deux ensembles : 75 % pour l'entraînement et 25 % pour le test.

Un premier modèle SVM utilisant le noyau RBF est entraîné à l'aide d'un pipeline intégrant une standardisation des variables.
Ses performances sont évaluées avant de procéder à l'optimisation.

# 5. Optimisation et évaluation du modèle

L'optimisation est réalisée avec GridSearchCV, qui teste différentes combinaisons des hyperparamètres C, kernel et gamma.
Une validation croisée à cinq plis est utilisée pour sélectionner la meilleure combinaison selon le F1-score.

Le modèle optimisé est ensuite évalué sur les données de test à l'aide de l'accuracy, du rapport de classification et de la matrice de confusion.

Enfin, les performances du SVM initial et du SVM optimisé sont comparées à partir de l'accuracy et du F1-score afin d'analyser l'effet de l'optimisation.
