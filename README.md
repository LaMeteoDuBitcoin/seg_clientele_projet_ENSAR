# Segmentation de la clientèle

Une entreprise de distribution alimentaire fournit des restaurants, des hôtels et des commerces, et propose aujourd'hui les mêmes offres à tous.
Ce projet identifie des groupes de clients aux habitudes d'achat similaires, sans connaître à l'avance leur nombre ni leur composition, puis propose une action commerciale adaptée à chacun.

## Contexte académique

Projet de groupe réalisé à l'ENSAR (A3 SD) pour l'UE 21 « Apprentissage non supervisé ».
L'énoncé se trouve dans [`docs/`](docs/ENSAR_Projet_Evaluation_V2.pdf).

## Données

Dépenses annuelles de 120 clients dans six catégories : produits frais, produits laitiers, épicerie, surgelés, entretien et papier, épicerie fine.
Il s'agit d'un extrait du jeu [Wholesale Customers](https://archive.ics.uci.edu/dataset/292/wholesale+customers) (UCI Machine Learning Repository).

## Démarche

L'analyse complète est dans [`notebook.ipynb`](notebook.ipynb) :

1. exploration et préparation des données, comparaison des clients selon trois mesures de ressemblance ;
2. représentation de la clientèle en deux dimensions par ACP ;
3. construction des groupes par K-means et classification ascendante hiérarchique (CAH) ;
4. comparaison des deux méthodes et recommandation ;
5. description des profils et offres proposées.
