Databricks is [Delta Architecture](https://tinalekse.substack.com/p/lambda-kappa-and-delta-architectures)
- A three-layered architecture that addresses the limitations of both Kappa and Lambda architectures, and offers the ability to update and delete data in real time.
- Neither Kappa nor lambda

Databricks is [Medallion architecture]


[Partner solution center](https://www.databricks.com/company/partners/consulting-and-si/partner-solutions?itm_data=demo_center)

[certification](https://www.databricks.com/learn/training/certification)

# Limit
> Databricks 并不能取代数据仓库和桌面分析工具
> 不能下云
> 集群突然崩溃的事情迟早发生，即使提供了大量的日志，但是要据此确定集群为何突然崩溃是非常痛苦的。

# Databricks Cloud
## Community Cloud

Community Edition is a limited, single node version of Databricks

### Limit
- No **Workflows** in SaaS GUI
- cluster will be automatically terminated after 60 minutes of inactivity.
  - terminated: it shows as stopped, but cannot be restarted
  - `Cluster Start feature is currently disabled.`
  - You have to clone the terminated cluster(but **databases in catelog will be cloned along**). Then cleanup the terminated
- No **Git integration** in Linked accounts
   



## Premium Cloud
[Platform Tiers page](https://www.databricks.com/product/pricing/platform-addons)

select cloud provider to deploy
- [Azure Databricks](https://github.com/davidkhala/azure-utils/tree/main/data/bricks)
- [GCP](https://github.com/davidkhala/gcp-collections/wiki/Marketplace#databricks)











