# Portfolio Analytics Engineering

Site : https://slyzze.github.io

Projets de démonstration sur des données d'exemple d'assurance et d'e-commerce.

## Voix du Client : NPS et NLP

[slyzze.github.io/voix-du-client.html](https://slyzze.github.io/voix-du-client.html) · [code](https://github.com/Slyzze/voix-du-client-nlp)

- Python : sentiment par phrase (lexique français, négation, intensifieurs), versionné et mesuré face au NPS
- dbt : staging, intermediate, marts, taxonomie des thèmes en seed, macro regex portable DuckDB / BigQuery / Snowflake
- Leviers du NPS par thème, alertes de dérive par agence routées vers l'équipe responsable
- 36 tests de données, 2 tests unitaires dbt, contrat de schéma, semantic layer, CI GitHub Actions

## Pipeline médaillon des sinistres auto

[slyzze.github.io/pipeline-medaillon.html](https://slyzze.github.io/pipeline-medaillon.html)

- Azure Databricks, PySpark, Delta Lake, Auto Loader, Databricks Workflows
- Bronze : ingestion incrémentale des exports déposés dans Azure Storage
- Silver : dédoublonnage, contrôles qualité, quarantaine, historisation SCD2 avec MERGE Delta
- Gold : modèle en étoile et indicateurs (ratio S/P, fréquence, coût moyen)
- Lineage cliquable des tables, des sources jusqu'à Power BI

## Rapport Power BI sinistres

[slyzze.github.io/rapport-sinistres.html](https://slyzze.github.io/rapport-sinistres.html)

- Maquette interactive d'un rapport alimenté par la couche Gold
- Filtres par exercice, formule, région et type de sinistre
- KPI avec évolution N-1, charge mensuelle, S/P par région, matrice région × formule

## Autres dépôts

- [dbt-Looker-project](https://github.com/Slyzze/dbt-Looker-project) : dbt sur BigQuery, segmentation client sur 12 mois glissants, LookML
- [Customer-Behavior-DAG](https://github.com/Slyzze/Customer-Behavior-DAG) : DAG Airflow idempotent, RFM et rétention par cohorte
- [Dbt-cli-agent-test](https://github.com/Slyzze/Dbt-cli-agent-test) : agent IA qui génère un projet dbt et LookML
