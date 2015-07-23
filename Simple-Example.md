Here we walk you through the _rewrite_ of a basic SQL aggregation query. The query is on the TPCH dataset. This is to give you a sense of the various components involved and the DDL required to link the _raw data_ with the _Druid Index_. 

## Setup
The setup for this example requires denormalizing the TPCH dataset, and creating a Druid index on this dataset.
### Generate TPCH data
We choose the TPCH dataset because of its familiarity and set of 22 queries, which represent a good starting set. 
In order to build the Druid index, TPCH data needs to be denormalized. We build a [simple load tool](https://github.com/SparklineData/tpch-spark-druid) to generate a denormalized fact table from output of the TPCHGen program.

### Load Druid Index
We build a Druid Index of this fact data. We used the following [index configuration](https://github.com/SparklineData/tpch-spark-druid/blob/master/druid/tpch_index_task.json). Instructions on creating a quick index (for datascale1) can be found [here](https://github.com/SparklineData/tpch-spark-druid/blob/master/druid/Notes.md). 

## The Overall Picture
The assumptions are:
* 'Fact' data is landing in hdfs/s3, and a Druid Index is kept upto date.
* The raw 'Fact' data is accessible from Spark.

The *Spark-Druid* DataSource and Rewrite Rules than provide the capability of rewriting eligible SQL queries against the raw data into Druid Queries. 

![Overall Picture](https://github.com/SparklineData/spark-druid-olap/blob/master/docs/druidSparkOverall.png)

## Setting up DataSources in Spark
For this example, we used the [Spark-CSV](https://github.com/databricks/spark-csv) package to load the raw fact table into Spark. We used our [Spark-Datetime](https://github.com/SparklineData/spark-datetime) package for dateTime expressions. We ran a spark-shell with the following settings
```scala
export SPARK_SUBMIT_OPTS="-Xmx8g -XX:MaxPermSize=512M -XX:ReservedCodeCacheSize=512m"
bin/spark-shell --executor-memory 4G --properties-file  /Users/hbutani/sparkline/spark-csv/src/test/scala/com/databricks/spark/csv/tpch/sparkshell/spark.properties --packages com.databricks:spark-csv_2.10:1.1.0 --jars /Users/hbutani/sparkline/spark-datetime/target/scala-2.10/spark-datetime-assembly-0.0.1.jar,/Users/hbutani/sparkline/spark-druid-olap/target/scala-2.10/spark-druid-olap-assembly-0.0.1.jar
```