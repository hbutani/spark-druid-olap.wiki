| Name        | Description           | Default(if any) |
| ------------- |:-------------:|:-------------:|
| spark.sparklinedata.cache.tables.tocheck      | A comma separated list of tableNames that should be checked if they are cached. For Star-Schemas with associated Druid Indexes, even if tables are cached, we attempt to rewrite the Query to Druid. In order to do this we need to convert an _InMemoryRelation_ operator with its underlying Logical Plan. This value, will tell us to restrict our check to certain tables.   | No tables are checked. |
|spark.sparklinedata.debug.transformations | When set to true each plan transformation is logged. | false |
|spark.sparklinedata.druid.selectquery.pagesize|Num. of rows fetched on each invocation of Druid Select Query|10000|
|spark.sparklinedata.druid.max.connections|Max. number of Http Connections to Druid Cluster(s)|100|
|spark.sparklinedata.druid.max.connections.per.route|Max. number of Http Connections to each server in Druid Cluster|20|
|spark.sparklinedata.druid.option.numSegmentsPerHistoricalQuery| use this to override the numSegmentsPerHistoricalQuery used on subsequent query executions|none|
|spark.sparklinedata.druid.querycostmodel...| [druid query cost model options](https://github.com/SparklineData/spark-druid-olap/wiki/Druid-Query-Cost-Model)| see cost model page|