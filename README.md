# Portfolio Data Engineering

Site : https://slyzze.github.io

Projets de démonstration sur des données d'exemple d'assurance.

## Pipeline médaillon des sinistres auto

[slyzze.github.io/pipeline-medaillon](https://slyzze.github.io/pipeline-medaillon/)

- Azure Databricks, PySpark, Delta Lake, Auto Loader, Databricks Workflows
- Bronze : ingestion incrémentale des exports déposés dans Azure Storage
- Silver : dédoublonnage, contrôles qualité, quarantaine, historisation SCD2 avec MERGE Delta
- Gold : modèle en étoile et indicateurs (ratio S/P, fréquence, coût moyen)
- Lineage cliquable des tables, des sources jusqu'à Power BI

## Rapport Power BI sinistres

[slyzze.github.io/rapport-sinistres](https://slyzze.github.io/rapport-sinistres/)

- Maquette interactive d'un rapport alimenté par la couche Gold
- Filtres par exercice, formule, région et type de sinistre
- KPI avec évolution N-1, charge mensuelle, S/P par région, matrice région × formule

## Autres dépôts

- [Customer-Behavior-DAG](https://github.com/Slyzze/Customer-Behavior-DAG) : DAG Airflow d'analyse de l'engagement client et de la rétention par cohorte
- [dbt-Looker-project](https://github.com/Slyzze/dbt-Looker-project) : challenge BI Engineer avec dbt et BigQuery
