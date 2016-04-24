## Broker Mode
This is the **default** mode. In this case the DruidQuery is executed against the Broker. The [DruidRDD](https://github.com/SparklineData/spark-druid-olap/blob/aae401f45e2d84643d74e076a4ae8042ff0452bd/src/main/scala/org/sparklinedata/druid/DruidRDD.scala) is setup with a **Partition** for each Query Interval.

## Historical Mode
This is turned on by setting the **queryHistoricalServer** parameter. In this case a **DruidRDD** _Partition_ is setup for each Historical Server. When there are multiple Historical Servers that are serving a Segment, Segment assignment is made to the Historical Server that is handling the fewest segments. In this we try to spread the load is spread across Historical servers.

### Not supported Queries
Currently this mode is not available when the Query contains
- A **Sort/Limit** Specification
- A **Having Filter**
- Any JavaScript Aggregations
- Any Post Aggregation Specifications