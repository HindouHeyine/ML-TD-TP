# TP6: régression Comparaison des modèles de 

# 1. Description du TP

Ce TP a pour objectif d'entraîner et de comparer plusieurs modèles de régression en utilisant Python et Scikit-learn.
Trois modèles sont étudiés : Linear Regression, Ridge et Lasso.
Leurs performances sont évaluées afin de déterminer lequel fournit les prédictions les plus précises sur un même jeu de données.

# 2. Dataset utilisé

Le dataset utilisé est Diabetes, disponible directement dans Scikit-learn.
Il contient 442 observations décrites par 10 caractéristiques numériques.
La variable cible représente une mesure quantitative de la progression de la maladie.
L'objectif est de prédire cette valeur à partir des caractéristiques disponibles.

# 3. Bibliothèques utilisées

Ce TP utilise principalement :
- Pandas pour manipuler et explorer les données.
- Matplotlib pour visualiser la distribution des données et les prédictions.
- sklearn.datasets pour charger le dataset Diabetes.
- sklearn.model_selection pour séparer les données d'entraînement et de test.
- sklearn.pipeline pour organiser les étapes de standardisation et de régression.
- sklearn.preprocessing pour standardiser les variables avec StandardScaler.
- sklearn.linear_model pour utiliser Linear Regression, Ridge et Lasso.
- sklearn.metrics pour calculer les métriques d'évaluation des modèles.

# 4. Préparation et entraînement des modèles

Les données sont d'abord chargées et explorées afin de comprendre leur structure et la distribution de la variable cible.
Elles sont ensuite divisées en deux ensembles : 80 % pour l'entraînement et 20 % pour le test.

Trois modèles sont entraînés sur les mêmes données.
Linear Regression est utilisé comme modèle de référence, tandis que Ridge et Lasso introduisent une régularisation afin de limiter la complexité du modèle.
Une standardisation des variables est appliquée avant l'entraînement.

# 5. Évaluation et comparaison des modèles

Les performances des modèles sont évaluées à l'aide de trois métriques : MAE, RMSE et R².

La MAE mesure l'erreur absolue moyenne entre les valeurs réelles et les valeurs prédites.
Le RMSE mesure également les erreurs de prédiction, en accordant davantage d'importance aux erreurs importantes.
Le coefficient R² permet d'évaluer la capacité du modèle à expliquer les variations de la variable cible.

Les résultats sont regroupés dans un tableau comparatif.
Les modèles sont ensuite classés selon leur RMSE, du plus faible au plus élevé.

# 6. Résultats obtenus et interprétation

Les résultats obtenus permettent de comparer les performances des trois modèles sur les données de test.

Le modèle présentant le RMSE le plus faible est considéré comme le meilleur selon ce critère, car il produit globalement des erreurs de prédiction moins importantes.

La comparaison des valeurs réelles et prédites permet également d'observer la qualité des prédictions.
Plus les points sont proches de la ligne diagonale, plus les prédictions correspondent aux valeurs réelles.

L'analyse des métriques MAE, RMSE et R² permet ainsi d'identifier les différences de performance entre Linear Regression, Ridge et Lasso.
