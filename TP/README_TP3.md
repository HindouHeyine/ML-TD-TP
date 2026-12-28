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

# 6. Résultats obtenus et interprétation

Le modèle Random Forest a obtenu une accuracy de 96 % sur les données de test, ce qui signifie que 432 images sur 450 ont été correctement classées.

La précision, le rappel et le F1-score moyens sont également proches de 96 %, ce qui montre que le modèle présente de bonnes performances globales pour reconnaître les chiffres manuscrits.

La matrice de confusion montre que les chiffres 3, 4 et 7 ont été correctement reconnus dans toutes les observations de leurs classes respectives. En revanche, le chiffre 8 présente davantage de difficultés, avec un rappel de 86 % et plusieurs confusions avec les chiffres 1, 3 et 7.

La validation croisée à cinq plis donne une accuracy moyenne de 97,83 % avec un écart-type de 0,0062. Cette faible variation entre les scores indique que les performances du modèle sont relativement stables selon les différentes répartitions des données.

Ces résultats montrent que Random Forest est efficace pour la reconnaissance des chiffres manuscrits, même si certaines classes restent plus difficiles à distinguer.
