Databricks is [Medallion architecture](#Medallion-Architecture)
- Neither Kappa nor Lambda architecture
- 化流为微批，与Kappa思想完全相反
- aka. Delta architecture. Thus it relies on Delta Lake concept


# [Medallion Architecture](https://www.databricks.com/glossary/medallion-architecture)
A data design pattern used to logically organize data in a lakehouse
- incrementally and progressively improving the structure and quality of data 
- it flows through each layer of the architecture (from Bronze ⇒ Silver ⇒ Gold layer tables)
- Coined by Databricks

## Ref
- https://dataengineering.wiki/Concepts/Medallion+Architecture


