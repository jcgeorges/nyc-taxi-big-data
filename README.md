# NYC Taxi Trip Duration Prediction — Big Data & Machine Learning

## Présentation du projet

Ce projet porte sur l'analyse et la prédiction de la durée des
déplacements réalisés par les taxis jaunes de New York entre
janvier et juin 2024.

Il repose sur le traitement de plus de 20 millions d'observations
avec Apache Spark dans l'environnement Databricks.

L'approche adoptée combine Data Engineering, Data Analytics
et Machine Learning à grande échelle.

Sa principale particularité réside dans la segmentation
géographique des déplacements, depuis l'organisation des
données jusqu'à la construction des modèles prédictifs.

## Problématique

Dans quelle mesure les caractéristiques temporelles et géographiques
permettent-elles de prédire la durée des trajets de taxi à New York ?

La segmentation des déplacements et l'apprentissage à grande
échelle permettent-ils d'améliorer les performances prédictives ?

## Technologies utilisées

- Python
- Apache Spark / PySpark
- Databricks
- Delta Lake
- Unity Catalog
- Spark MLlib
- Scikit-learn
- Pandas / NumPy
- Matplotlib
- SQL
- LaTeX
- Git / GitHub

## Données

Les données proviennent de la New York City Taxi and
Limousine Commission (NYC TLC).

Source officielle :
[NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

| Indicateur | Valeur |
|---|---:|
| Période étudiée | Janvier à juin 2024 |
| Fichiers Parquet | 6 |
| Trajets bruts | 20 332 093 |
| Trajets nettoyés | 19 946 972 |
| Taux de conservation | 98,11 % |
| Entrées du référentiel géographique | 265 |
| Variables après enrichissement | 36 |

Les données brutes ne sont pas incluses dans ce dépôt.

## Architecture Lakehouse

Le projet repose sur une architecture Medallion
composée de trois couches.

### Bronze

- Ingestion des fichiers Parquet et CSV.
- Conservation des observations brutes.
- Traçabilité des fichiers sources.
- Stockage au format Delta Lake.

### Silver

- Audit de la qualité des données.
- Détection des anomalies et des doublons.
- Nettoyage et validation.
- Enrichissement temporel et géographique.
- Segmentation des déplacements.

Contrairement à une architecture reposant sur une seule
table Silver, les déplacements sont répartis dans six
tables physiques spécialisées.

| Table Silver | Nombre de trajets |
|---|---:|
| silver_intra_zone | 820 739 |
| silver_intra_borough | 16 448 881 |
| silver_inter_borough | 2 439 846 |
| silver_external | 50 155 |
| silver_external_unspecified | 76 725 |
| silver_unknown | 110 626 |
| **Total** | **19 946 972** |

Une vue globale permet de réunir ces populations
sans duplication physique des données.

### Gold

Construction de tables agrégées destinées à l'analyse
statistique, à la visualisation et à la restitution
des résultats expérimentaux.

## Analyse exploratoire

L'analyse met en évidence une forte hétérogénéité
des déplacements selon leur typologie géographique.

| Indicateur | Intra-zone | Intra-arrondissement | Inter-arrondissements |
|---|---:|---:|---:|
| Durée moyenne (min) | 5,57 | 13,41 | 37,92 |
| Durée médiane (min) | 4,33 | 11,67 | 34,20 |
| Écart-type (min) | 5,74 | 8,10 | 18,71 |
| Distance moyenne (miles) | 0,71 | 2,13 | 11,77 |
| Corrélation distance-durée | 0,7089 | 0,6788 | 0,5863 |

Les variations horaires et hebdomadaires diffèrent
également selon les catégories de déplacements.

Ces résultats motivent la construction de modèles
prédictifs spécialisés.

## Optimisation Apache Spark

Plusieurs mécanismes de calcul distribué sont étudiés :

- Lazy Evaluation
- Broadcast Hash Join
- Column Pruning
- Predicate Pushdown
- Adaptive Query Execution
- Shuffle
- Agrégations partielles et finales
- Analyse des plans physiques
- Optimisation automatique avec Photon

### Résultats des benchmarks

| Expérimentation | Référence (s) | Alternative (s) | Réduction observée |
|---|---:|---:|---:|
| Accès direct à une table spécialisée | 0,6399 | 0,4466 | 30,21 % |
| Broadcast explicite | 0,8035 | 0,7569 | 5,80 % |
| Lecture d'une colonne plutôt que six | 0,4736 | 0,4193 | 11,45 % |

Les temps correspondent à la médiane de trois exécutions.

Ces résultats restent dépendants de l'environnement
Serverless, du cache et des stratégies sélectionnées
automatiquement par Spark.

Ils ne constituent pas une démonstration de gains
systématiques pour toutes les requêtes.

## Machine Learning

### Variables explicatives

Les modèles utilisent uniquement des informations
disponibles avant le départ, sous l'hypothèse
que la destination est connue.

- Heure de départ.
- Jour de la semaine.
- Zone géographique de départ.
- Zone géographique d'arrivée.

La distance réellement parcourue, la vitesse moyenne,
l'heure d'arrivée et les montants tarifaires sont exclus
afin d'éviter les fuites de données.

### Protocole expérimental

| Ensemble | Période |
|---|---|
| Entraînement | Janvier à avril 2024 |
| Validation | Mai 2024 |
| Test | Juin 2024 |

Les modèles sont entraînés sur un maximum de
12 644 967 observations.

Les évaluations finales sont réalisées sur un même
échantillon de 99 612 observations du mois de juin.

### Expérimentations réalisées

- Baseline par prédiction constante.
- Étude d'ablation des variables explicatives.
- Régression linéaire globale.
- Régressions linéaires spécialisées.
- Régression pénalisée LASSO.
- Sélection du paramètre de régularisation.
- Analyse de la parcimonie.
- Comparaison entre apprentissage sur échantillon
  et apprentissage à grande échelle.
- Comparaison entre Scikit-learn et Spark MLlib.

### Résultats prédictifs

| Modèle | MAE (min) | RMSE (min) | R² | Temps (s) |
|---|---:|---:|---:|---:|
| Baseline | 9,2876 | 13,9076 | -0,0084 | — |
| Spark global — 1 % | 7,2011 | 10,7689 | 0,3954 | 4,10 |
| Spark global — 100 % | 7,1566 | 10,6074 | 0,4134 | 20,93 |
| LASSO global | 7,1573 | 10,6078 | 0,4134 | 85,29 |
| **Régressions spécialisées** | **6,1893** | **8,8272** | **0,5938** | **28,88** |
| LASSO spécialisé | 6,1893 | 8,8271 | 0,5938 | 94,52 |

### Apport de la segmentation géographique

| Type de déplacement | MAE globale | MAE spécialisée | Réduction |
|---|---:|---:|---:|
| Intra-zone | 10,20 | 3,19 | 68,72 % |
| Intra-arrondissement | 6,01 | 5,78 | 3,79 % |
| Inter-arrondissements | 13,50 | 9,75 | 27,80 % |

Les modèles spécialisés réduisent la MAE globale
de 13,52 % par rapport à la régression globale
entraînée sur l'ensemble des données.

Ils améliorent également la MAE de chacune des
trois catégories étudiées.

### Scikit-learn vs Spark MLlib

| Bibliothèque | Observations | MAE | Temps d'entraînement |
|---|---:|---:|---:|
| Scikit-learn — 1 % | 126 256 | 7,2005 | 1,33 s |
| Spark MLlib — 1 % | 126 256 | 7,2011 | 4,10 s |
| Spark MLlib — 100 % | 12 644 967 | 7,1566 | 20,93 s |

Scikit-learn est plus rapide sur l'échantillon étudié,
tandis que Spark MLlib permet un apprentissage distribué
sur plus de 12,6 millions d'observations.

Le transfert des données vers pandas nécessite
0,50 seconde supplémentaire.

## Principaux enseignements

- Les variables géographiques possèdent un pouvoir
  prédictif supérieur aux variables temporelles seules.
- La combinaison des deux groupes de variables améliore
  les performances.
- La segmentation géographique constitue la principale
  amélioration prédictive observée.
- L'augmentation du volume d'entraînement apporte
  un gain prédictif relativement limité.
- Le LASSO n'améliore pas substantiellement les résultats
  et augmente le coût d'entraînement.

La solution retenue repose sur trois régressions
linéaires spécialisées sans pénalisation.

Elle atteint une MAE globale de 6,19 minutes
et un coefficient de détermination de 59,38 %.

## Organisation du dépôt

    nyc-taxi-big-data/
    ├── README.md
    ├── .gitignore
    ├── requirements.txt
    ├── notebooks/
    │   ├── 01_Bronze_Ingestion.ipynb
    │   ├── 02_Silver_Preparation.ipynb
    │   ├── 03_Exploratory_Analysis.ipynb
    │   ├── 04_Spark_Performance.ipynb
    │   └── 05_Machine_Learning.ipynb
    ├── report/
    ├── figures/
    └── data/
        └── README.md

## Notebooks

| Notebook | Description |
|---|---|
| [01 - Bronze Ingestion](notebooks/01_Bronze_Ingestion.ipynb) | Ingestion et architecture Lakehouse |
| [02 - Silver Preparation](notebooks/02_Silver_Preparation.ipynb) | Qualité, nettoyage et segmentation |
| [03 - Exploratory Analysis](notebooks/03_Exploratory_Analysis.ipynb) | Analyse statistique et couche Gold |
| [04 - Spark Performance](notebooks/04_Spark_Performance.ipynb) | Optimisation des traitements distribués |
| [05 - Machine Learning](notebooks/05_Machine_Learning.ipynb) | Modélisation et évaluation prédictive |

## Reproductibilité

1. Télécharger les six fichiers mensuels Yellow Taxi de 2024.
2. Télécharger le référentiel Taxi Zone Lookup.
3. Importer les fichiers dans un volume Databricks.
4. Adapter les paramètres de catalogue, de schéma
   et de volume dans les notebooks.
5. Exécuter les notebooks dans l'ordre indiqué.

Le projet a été conçu pour Databricks.
Une exécution locale nécessite une adaptation des
fonctionnalités spécifiques à cet environnement.

## Limites

- Les données couvrent uniquement six mois.
- Les modèles prédictifs concernent principalement
  les déplacements internes à New York.
- Les règles de nettoyage influencent la population étudiée.
- Les données de juin ont été consultées pendant
  l'analyse exploratoire et la préparation.
- Les temps d'entraînement correspondent à une seule
  exécution par configuration.
- Les modèles n'ont pas encore été déployés en production.

## Perspectives

- Enrichissement des variables par des statistiques
  historiques de liaisons.
- Modèles non linéaires.
- Validation temporelle sur de nouvelles données.
- Automatisation du pipeline de données.
- Suivi des expérimentations avec MLflow.
- Déploiement d'un service de prédiction.
- Monitoring des performances.

## Auteur

**Jean Constantin Georges**

Master 2 — Mathématiques et Applications, Data Science  
Université d'Angers — 2026-2027

Projet universitaire réalisé dans le cadre
de l'enseignement Big Data at Scale.

- [Portfolio](https://jcgeorges.github.io/)
- [LinkedIn](https://www.linkedin.com/in/georges-jean-constantin/)
- [GitHub](https://github.com/jcgeorges)