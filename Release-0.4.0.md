**Released October 24th, 2016**

**Maven**
```xml
<dependency>
  <groupId>com.sparklinedata</groupId>
  <artifactId>spl-accel_2.10</artifactId>
  <version>0.4.0</version>
</dependency>
```
or
```xml
<dependency>
  <groupId>com.sparklinedata</groupId>
  <artifactId>spl-accel-onesixone_2.10</artifactId>
  <version>0.4.0</version>
</dependency>
```

**Downloads**
- [Sparkline Accelerator Spark 1.6.2 jar](https://repo1.maven.org/maven2/com/sparklinedata/spl-accel_2.10/0.4.0/spl-accel_2.10-0.4.0.jar)
- [Sparkline Accelerator Spark 1.6.1 jar](https://repo1.maven.org/maven2/com/sparklinedata/spl-accel-onesixone_2.10/0.4.0/spl-accel-onesixone_2.10-0.4.0.jar)
- [Source Code](https://github.com/SparklineData/spark-druid-olap/releases/tag/0.4.0)

**ChangeLog**
- [Changes](https://github.com/SparklineData/spark-druid-olap/compare/0.3.0...0.4.0)

**Feature/Bug Fixes**
- Support **qualified** tableNames; StarSchema tables and Druid DataSource can be defined across any number of databases.
- allow use of Druid's v2 GroupBy Engine. ([Commit](https://github.com/SparklineData/spark-druid-olap/commit/17679a1d35392d0b6d456a805271d6d90ff5bd4e))
- rework SelectQuery Iterator for Druid 0.9.1 ([Commit](https://github.com/SparklineData/spark-druid-olap/commit/ed5b133fa3aaad22efc870ade734b6cc8a36a7a2))
- Handle Task Cancellation before Query is issued ([Commit](https://github.com/SparklineData/spark-druid-olap/commit/9f9ae5bcfc9313597682c10c1b332904794e1837))
- Choose between lonSum and Count Aggregator for counts ([Commit](https://github.com/SparklineData/spark-druid-olap/commit/fb8d5e708ce2e5a23e343f66887fde39690ce7b1))
- More JS support: DateFormat, IF functions ([Commit](https://github.com/SparklineData/spark-druid-olap/commit/4f12e1d5f87ff5eef2d52d9053469cc0a7e11b7d), [Commit](https://github.com/SparklineData/spark-druid-olap/commit/ca31baca6ad7fb9eba65256682497883905aa9b9))
- Support ThriftServer HA & LoadBalancing using Zookeeper(SPARK-11100) ([Commit](https://github.com/SparklineData/spark-druid-olap/commit/9e77eab16df49e7ef582bbdcd32b7a741ad92521))
- update CostModel: set cardinality, numRows; special cost models for each query type ([Commit](https://github.com/SparklineData/spark-druid-olap/commit/5b9708bb4d6db4f767e14502cd32fe9932c18ea3))
- Support JS Average ([Commit](https://github.com/SparklineData/spark-druid-olap/commit/a44c81c8fd5b913107629a1882069d6c3c8b3a5b))
- Spark Shim Layering, support for Spark1.6.x
- Introduce SparklineData Modules ([Commit](https://github.com/SparklineData/spark-druid-olap/commit/07a7199c2d9d79e2d64dfb5864d523343917fa1a), [Commit](https://github.com/SparklineData/spark-druid-olap/commit/4390844b49206a2d5f553b1617789a3c425508d1))
- Support Logical Optimization: Pull up VCols into Agg ([Commit] (https://github.com/SparklineData/spark-druid-olap/commit/2d73cd2999c546e42356f5cea41970aa62ef8207))
- Introduce Druid Test Cluster env ([Commit] (https://github.com/SparklineData/spark-druid-olap/commit/e0a0d64fb386810d7993158e86d06b69638495c5)) and Travis CI integration.
- introduce query exts test for hyperlog, thetasketch and spatial queries ([Commit](https://github.com/SparklineData/spark-druid-olap/commit/5923ff832eca7346944deb9ada3b6ffe4f49c1b4)...)
- Several Bug Fixes.

