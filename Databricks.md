Databricks is [Medallion architecture](https://github.com/davidkhala/spark/wiki/Medallion-Architecture)
- Neither Kappa nor Lambda architecture
- 化流为微批，与Kappa思想完全相反
- aka. Delta architecture

# Partner
[solution center](https://www.databricks.com/company/partners/consulting-and-si/partner-solutions?itm_data=demo_center)

## Partner Connect
Ingest data
- Fivetran
- Rivery
- Hevo Data

Transform data
- DBT
- Prophecy

Visualize data
- PowerBI
- Tableau
- ThoughtSpot
- Sigma Computing



[certification](https://www.databricks.com/learn/training/certification)

# Limit
- > Databricks 并不能取代数据仓库和桌面分析工具
- 不能下云
- > 集群突然崩溃的事情迟早发生，即使提供了大量的日志，但是要据此确定集群为何突然崩溃是非常痛苦的。


# Community Cloud

Community Edition is a limited, single node version of Databricks

## Limit
- No **Workflows** in SaaS GUI
- cluster will be automatically terminated after 60 minutes of inactivity.
  - terminated: it shows as stopped, but cannot be restarted
  - `Cluster Start feature is currently disabled.`
  - You have to clone the terminated cluster(but **databases in catelog will be cloned along**). Then cleanup the terminated
- No **Git integration** in Linked accounts
   



# PAYG Tiers
> 使用单个集群运行大型作业时，单个工作区每月的费用很容易高达上万美元，如果不小心，还可能更高。
[Platform Tiers page](https://www.databricks.com/product/pricing/platform-addons)

Value proposition：胜过自己动手搭建Apache Spark运行环境


select cloud provider to deploy
- [Azure Databricks](https://github.com/davidkhala/azure-utils/tree/main/data/bricks)
- [GCP](https://github.com/davidkhala/gcp-collections/wiki/databricks)
- [aws](https://github.com/davidkhala/aws-collections/wiki/databricks)










