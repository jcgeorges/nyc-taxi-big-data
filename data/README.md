# Dataset

## Source

New York City Taxi and Limousine Commission (NYC TLC).

https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

## Fichiers nécessaires

- yellow_tripdata_2024-01.parquet
- yellow_tripdata_2024-02.parquet
- yellow_tripdata_2024-03.parquet
- yellow_tripdata_2024-04.parquet
- yellow_tripdata_2024-05.parquet
- yellow_tripdata_2024-06.parquet
- taxi_zone_lookup.csv

## Installation

Télécharger les fichiers depuis la source officielle,
puis les importer dans un volume Databricks.

Adapter la variable RAW dans le notebook
01_Bronze_Ingestion selon le chemin du volume.

Les noms locaux des fichiers peuvent différer
des noms des fichiers sources.

Les données brutes ne sont pas versionnées
dans ce dépôt GitHub.