These instructions are for creating the _Flattened_ dataset when running locally(in developer environment).

1. Use [TPCH DBGen tool](http://www.tpc.org/tpch/tools_download/dbgen-download-request.asp) to generate the tpch dataset for a certain datascale. DataScale 1 should be more than enough for a dev. environment.

2. Clone and build the [spark-druid-olap](https://github.com/SparklineData/spark-druid-olap) package. To build issue the command `build/sbt clean compile assembly`

3. Clone and build [tpch utils](https://github.com/SparklineData/tpch-spark-druid) package. To build issue the commands: `cd tpchData; sbt clean compile package` (You need sbt installed for this)

4. [Download](http://spark.apache.org/downloads.html) a spark version. As of this writing, we have tested with spark-1.5.2

5. Issue the following to create the flattened dataset:
```scala
bin/spark-submit --packages com.databricks:spark-csv_2.10:1.1.0,SparklineData:spark-datetime:0.0.2 \
  --jars /Users/hbutani/sparkline/spark-druid-olap/target/scala-2.10/spark-druid-olap-assembly-0.0.1.jar \
  --class org.sparklinedata.tpch.TpchGenMain \
  /Users/hbutani/sparkline/tpch-spark-druid/tpchData/target/scala-2.10/tpchdata-assembly-0.0.1.jar \
  --baseDir /Users/hbutani/tpch/ --scale 1
```
where:
  - "/Users/hbutani/sparkline/spark-druid-olap/target/scala-2.10/spark-druid-olap-assembly-0.0.1.jar" is the location of the spark-druid-olap jar
  - "/Users/hbutani/sparkline/tpch-spark-druid/tpchData/target/scala-2.10/tpchdata-assembly-0.0.1.jar' is the location of the tpch-utils jar
  - "/Users/hbutani/tpch/" is the location of the tpch data. Under this folder there are one or more datascale folders whose names are of the form 'datascale%n'(for e.g. 'datascale1')

6. The flattened dataset is written to a subfolder named 'orderLineItemPartSupplierCustomer' under the datascale folder 