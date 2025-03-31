No official Python API support
# [graphframes](https://graphframes.github.io/graphframes/docs/_site/index.html)
[graphframes](https://github.com/graphframes/graphframes) is the community driven
- It is [endorsed](https://docs.databricks.com/aws/en/integrations/graphframes/)
  - [Announcement at 3 March 2016](https://www.databricks.com/blog/2016/03/03/introducing-graphframes.html)
- > `graphframes-py` is our Official PyPi Package
  - not `graphframes`
  - **header only**: It can be used to provide type hints in IDEs, but does not load the java-side of GraphFrames
  - Installed by $`pyspark --packages graphframes:graphframes:0.8.4-spark3.5-s_2.12`
  - Pre-installed in [Databricks Runtime for Machine Learning](https://docs.databricks.com/aws/en/machine-learning/databricks-runtime-ml)

