| Name        | Description           | Default(if any) |
| ------------- |:-------------:|:-------------:|
| sourceDataframe      | The DataFrame with the raw data | (required) |
| timeDimensionColumn      | The column that represents time in the Druid Index      | (required) |
| druidHost | Zookeeper ensemble used by Druid servers      | (required) |
| druidDatasource | the name of the corresponding Datasource in Druid for this Spark Datasource     | (required) |
| starSchema | The details of the StarSchema, see [Defining a StarSchema](https://github.com/SparklineData/spark-druid-olap/wiki/Defining-a-Star-Schema) for details | (required) |
| columnMapping | mapping of names from the raw schema to Druid | none |
| functionalDependencies | this for future use | none |
|pushHLLTODruid| Push HyperLogLog aggregator to Druid | true |
|streamDruidQueryResults | Controls whether Query results from Druid are streamed into Spark Operator pipeline.| true |
|loadMetadataFromAllSegments| When loading Druid DataSource metadata should the query interval be the entire dataSource interval, or only the latests segment is enough. Default is to load from the latest segment; loading from all segments can be very slow. | false |
|zkSessionTimeoutMilliSecs | Zookeeper connection timeout | 30000 |
| zkEnableCompression | Zookeper connection enable compression | true |
| zkDruidPath | Root Path in Zookeeper for Druid | /druid |
| queryHistoricalServers | A Query Execution Optimization, which directly talks to Historical Servers and does a post aggregation across Historical outputs in Spark | false|
|maxResultCardinality | If the result cardinality of a Query exceeeds this value then Query is not converted to a Druid Query. |
|numSegmentsPerHistoricalQuery| The number of segments queries in 1 DruidQuery to a Historical Server. | Int.MaxInt |
|zkQualifyDiscoveryNames|When connecting to a Druid 0.9 cluster, set this to true | false|
numProcessingThreadsPerHistorical|number of processing threads per druid historical daemon|equal to spark.num.cores|