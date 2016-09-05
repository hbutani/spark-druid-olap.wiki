**Released September 3rd, 2016**

**Maven**
```xml
<dependency>
    <groupId>com.sparklinedata</groupId>
    <artifactId>spl-accelerator_2.10</artifactId>
    <version>0.3.0</version>
</dependency>
```

**Downloads**
- [Sparkline Accelerator jar](http://search.maven.org/remotecontent?filepath=com/sparklinedata/spl-accelerator_2.10/0.3.0/spl-accelerator_2.10-0.3.0-assembly.jar)
- [Source Code](https://github.com/SparklineData/spark-druid-olap/releases/tag/0.3.0)

**ChangeLog**
- [Changes](https://github.com/SparklineData/spark-druid-olap/compare/0.2.1...0.3.0)

**Feature/Bug Fixes**
- Support pushdown of non-aggregation query patterns; controlled by the [nonAggQueryHandling option](https://github.com/SparklineData/spark-druid-olap/wiki/Druid-Datasource-Options)
- Support for TopN Druid Query optimization, controlled by the [allowTopN option](https://github.com/SparklineData/spark-druid-olap/wiki/Druid-Datasource-Options)
- DruidQueries UI tab now shows the associated SQL query
- sparkline properties are now settable as spark properties(in properties file or env, just like any spark sql property)
- Queries issued to Druid can be tracked by a generated queryId
- fix bugs in Metadata caching: react to Druid Segment changes
- relay Spark Task cancellations to Druid Queries in progress, leading much proper cleanup of cancelled queries.
- support for Druid 0.9.1, Spark 1.6.1
- Cost Model fixes and support for SelectQuery. Introduce [queryGranularity option](https://github.com/SparklineData/spark-druid-olap/wiki/Druid-Datasource-Options) for datasources


