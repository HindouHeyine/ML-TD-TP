# TP1 : Premier pipeline de Machine Learning

# 1. Description du TP

Ce TP a pour objectif de mettre en pratique les principales étapes d'un pipeline de Machine Learning, depuis le chargement et l'exploration des données jusqu'à l'entraînement et l'évaluation d'un modèle de classification.
Le modèle utilisé est la régression logistique, implémentée avec la bibliothèque Scikit-learn.

# 2. Dataset utilisé

Le dataset utilisé est Iris, disponible directement dans Scikit-learn. 
Il contient 150 observations de fleurs appartenant à trois espèces différentes.
Chaque observation est décrite par quatre caractéristiques : la longueur et la largeur des sépales ainsi que la longueur et la largeur des pétales. 
L'objectif est de prédire l'espèce d'une fleur à partir de ces caractéristiques.

# 3. Bibliothèques utilisées

Ce TP utilise principalement:
- Pandas pour manipuler et explorer les données.
- Scikit-learn pour construire et évaluer le modèle.
- Le module sklearn.datasets permet de charger le dataset Iris.
- sklearn.model_selection sert à séparer les données d'entraînement et de test.
- Les modules sklearn.preprocessing et sklearn.pipeline permettent de standardiser les variables et d'organiser les étapes du traitement.
- sklearn.linear_model est utilisé pour entraîner la régression logistique et sklearn.metrics pour mesurer ses performances.

# 4. Préparation et entraînement du modèle

Les données sont divisées en deux ensembles : 80 % pour l'entraînement et 20 % pour le test. Une standardisation est appliquée aux variables à l'aide de StandardScaler, puis un modèle de régression logistique est entraîné sur les données d'entraînement. Une fois entraîné, le modèle effectue des prédictions sur les données de test.

# 5.Résultats obtenus et interprétation

Le modèle de régression logistique a obtenu une accuracy de 93,33 % sur les données de test, ce qui signifie que 28 observations sur 30 ont été correctement classées.

La matrice de confusion montre que les 10 observations de la classe 0 ont été correctement identifiées, tandis que deux erreurs ont été commises entre les classes 1 et 2.

Le rapport de classification confirme ces résultats avec une précision, un rappel et un F1-score de 1,00 pour la classe 0, contre 0,90 pour les classes 1 et 2.

Ces résultats montrent que le modèle présente de bonnes performances sur ce jeu de test, même s'il rencontre quelques difficultés à distinguer les classes 1 et 2.
