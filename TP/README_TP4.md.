# TP4:Clustering avec K-Means et PCA

# 1. Description du TP

Ce TP a pour objectif de découvrir l'apprentissage non supervisé à travers l'algorithme K-Means.
Il consiste à regrouper des observations présentant des caractéristiques similaires, sans utiliser leurs classes réelles.
La méthode du coude et le coefficient de silhouette sont utilisés pour analyser le nombre de clusters.
Une réduction de dimension avec PCA permet ensuite de visualiser les groupes obtenus.

# 2. Dataset utilisé

Le dataset utilisé est Digits, disponible directement dans Scikit-learn.
Il contient 1 797 images de chiffres manuscrits allant de 0 à 9.
Chaque image possède une dimension de 8 × 8 pixels, représentée par 64 caractéristiques numériques.
L'objectif est de regrouper les images selon leurs ressemblances à l'aide de l'algorithme K-Means.

# 3. Bibliothèques utilisées

Ce TP utilise principalement :
- Pandas pour manipuler et explorer les données.
- Matplotlib pour représenter graphiquement les résultats.
- sklearn.datasets pour charger le dataset Digits.
- sklearn.cluster pour appliquer l'algorithme K-Means.
- sklearn.preprocessing pour standardiser les variables avec StandardScaler.
- sklearn.metrics pour calculer le coefficient de silhouette.
- sklearn.decomposition pour réduire la dimension des données avec PCA.

# 4. Préparation et application de K-Means

Les données sont d'abord chargées et explorées afin de comprendre leur structure et de vérifier la présence de valeurs manquantes.
Une standardisation est ensuite appliquée aux variables pour les placer sur une échelle comparable.
L'algorithme K-Means est utilisé pour répartir les observations en trois clusters.
Le nombre d'observations appartenant à chaque groupe est ensuite affiché.

# 5. Évaluation et visualisation des clusters

La méthode du coude et le coefficient de silhouette sont utilisés pour analyser différents nombres de clusters, allant de 2 à 8.
L'inertie mesure la dispersion des observations autour des centres de leurs clusters, tandis que le coefficient de silhouette évalue la cohésion et la séparation des groupes.

Une analyse en composantes principales (PCA) est ensuite réalisée afin de réduire les données à deux dimensions.
Les clusters obtenus avec K-Means sont représentés graphiquement pour faciliter leur visualisation et leur interprétation.
