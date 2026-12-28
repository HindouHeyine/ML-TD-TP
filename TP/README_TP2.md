# TP2_comparaison KNN, arbre et foret

# 1. Description du TP

Ce TP a pour objectif d'entraîner et de comparer plusieurs modèles de classification en utilisant Python et la bibliothèque Scikit-learn. Trois algorithmes sont étudiés :
K-Nearest Neighbors (KNN), Decision Tree et Random Forest.
Leurs performances sont évaluées afin d'observer les différences entre les modèles sur un même jeu de données.

# 2. Dataset utilisé

Le dataset utilisé est Iris, disponible directement dans Scikit-learn. 
Il contient 150 observations de fleurs appartenant à trois espèces différentes.
Chaque observation possède quatre caractéristiques : 
la longueur et la largeur des sépales ainsi que la longueur et la largeur des pétales.
L'objectif est de prédire l'espèce d'une fleur à partir de ces caractéristiques.


# 3. Bibliothèques utilisées

Ce TP utilise principalement: 
- Scikit-learn, une bibliothèque Python dédiée au Machine Learning.
- Le module sklearn.datasets permet de charger le dataset Iris.
- sklearn.model_selection sert à séparer les données d'entraînement et de test.
- Les modules sklearn.neighbors, sklearn.tree
- sklearn.ensemble permettent respectivement d'utiliser les modèles KNN, Decision Tree et Random Forest.
- Les modules sklearn.pipeline et sklearn.preprocessing sont utilisés pour intégrer la standardisation au modèle KNN.
- sklearn.metrics permet d'évaluer les performances des modèles.

# 4. Préparation et entraînement des modèles

Les données sont divisées en deux ensembles :
75 % pour l'entraînement et 25 % pour le test.
Trois modèles sont ensuite entraînés sur les mêmes données. 
Le modèle KNN utilise neuf voisins et une standardisation des variables, tandis que l'arbre de décision possède une profondeur maximale de quatre niveaux. 
Le modèle Random Forest utilise une combinaison de 100 arbres de décision.

# 5. Évaluation et comparaison

Les performances des trois modèles sont évaluées à l'aide de l'accuracy, qui mesure la proportion de prédictions correctes sur les données de test.
Chaque modèle effectue des prédictions sur le même ensemble de test, puis son score est calculé et affiché.
Cette comparaison permet d'identifier le modèle ayant obtenu la meilleure accuracy dans cette expérimentation.

# 6. Résultats obtenus et interprétation

Le modèle KNN a obtenu la meilleure accuracy avec 97,37 %, suivi de Decision Tree et Random Forest qui présentent des performances identiques de 92,11 %.

Ces résultats montrent que KNN est le modèle le plus performant sur ce jeu de test, avec une meilleure capacité à classer correctement les observations du dataset Iris.

Les deux modèles basés sur les arbres obtiennent des résultats satisfaisants, mais légèrement inférieurs à ceux de KNN.

Cette comparaison montre que les performances peuvent varier selon l'algorithme utilisé, même lorsque les modèles sont entraînés et évalués sur les mêmes données.

