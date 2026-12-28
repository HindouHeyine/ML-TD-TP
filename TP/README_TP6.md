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

Les trois modèles de régression présentent des performances relativement proches sur les données de test. Le modèle Linear Regression obtient un RMSE de 53,853 et un R² de 0,453, tandis que Ridge atteint un RMSE de 53,777 et un R² de 0,454.

Le modèle Lasso obtient les meilleurs résultats avec une MAE de 42,805, un RMSE de 53,709 et un R² de 0,456. Il présente donc les erreurs de prédiction les plus faibles parmi les trois modèles, même si les différences restent limitées.

Le coefficient R² de 0,456 indique que Lasso explique environ 45,6 % de la variation de la variable cible sur les données de test.

Le graphique comparant les valeurs réelles et prédites montre que plusieurs observations s'éloignent de la ligne diagonale, ce qui révèle des erreurs de prédiction parfois importantes.

Ces résultats montrent que Lasso est légèrement plus performant dans cette expérimentation, mais que les trois modèles présentent encore des limites pour prédire précisément la progression de la maladie.
