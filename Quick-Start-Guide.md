### Install and Setup Druid
You can follow the instructions [here](https://github.com/SparklineData/spark-druid-olap/wiki/Installing-and-Setup-Druid)

### Download and unzip Spark
[Download](http://spark.apache.org/downloads.html) a spark version. As of this writing, we have tested with spark-1.5.2

### The TPCH dataset
We included a sample of the TPCH dataset scale1 in the [quickstart folder](https://github.com/SparklineData/spark-druid-olap/tree/master/quickstart). This is includes a sample of facts from the datascale1 dataset. Note the rows in the flattened dataset and the original lineitem table may not be the same; so don't use these datasets to compare result data values.

### Index sample tpch dataset

Follow the instructions [here](https://github.com/SparklineData/spark-druid-olap/wiki/Building-the-Druid-Index-for-the-TPCH-Dataset-using-the-Local-Indexing-Service) to create the Druid Index for the flattened dataset. Copy and edit the [tpch_index_task.json.template](https://github.com/SparklineData/spark-druid-olap/blob/master/quickstart/tpch_index_task.json.template). You need to change the location of the **baseDir** in your configuration. 

### Starting the spark-shell
When starting the spark-shell, include the SparklineData packages and setup the **DruidPlanner**

For example here is how you can start the spark-shell
```sh
bin/spark-shell \
--packages com.databricks:spark-csv_2.10:1.1.0,SparklineData:spark-datetime:0.0.2,SparklineData:spark-druid-olap:0.0.2
```

In the shell issue the following setup statements: these register the Sparklinedata datetime functions and also register the _Rewrite_ rules of the **Sparklinedata DruidPlanner** with the Spark SQLContext.
```scala
import org.sparklinedata.spark.dateTime.Functions._
import org.apache.spark.sql.sources.druid.DruidPlanner

register(sqlContext)
DruidPlanner(sqlContext)
```

### Use Case 1: Flattened Dataset Queries in the Spark Shell

Setup the Datasets in Spark:
- you need to change the following to point to your folder for the **orderLineItemPartSupplierCustomer** flattened dataset.
```scala
sql("""
CREATE TEMPORARY TABLE orderLineItemPartSupplierBase(o_orderkey integer,
             o_custkey integer,
      o_orderstatus string, o_totalprice double, o_orderdate string, o_orderpriority string,
      o_clerk string,
      o_shippriority integer, o_comment string, l_partkey integer, l_suppkey integer,
      l_linenumber integer,
      l_quantity double, l_extendedprice double, l_discount double, l_tax double,
      l_returnflag string,
      l_linestatus string, l_shipdate string, l_commitdate string, l_receiptdate string,
      l_shipinstruct string,
      l_shipmode string, l_comment string, order_year string, ps_partkey integer,
      ps_suppkey integer,
      ps_availqty integer, ps_supplycost double, ps_comment string, s_name string, s_address string,
      s_phone string, s_acctbal double, s_comment string, s_nation string,
      s_region string, p_name string,
      p_mfgr string, p_brand string, p_type string, p_size integer, p_container string,
      p_retailprice double,
      p_comment string, c_name string , c_address string , c_phone string , c_acctbal double ,
      c_mktsegment string , c_comment string , c_nation string , c_region string)
      USING com.databricks.spark.csv
      OPTIONS (path "<location of orderLineItemPartSupplierCustomer>",
      header "false", delimiter "|")
""".stripMargin
)

// now create the orderLine
```
