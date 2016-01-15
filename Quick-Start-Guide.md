### Install and Setup Druid
You can follow the instructions [here](https://github.com/SparklineData/spark-druid-olap/wiki/Installing-and-Setup-Druid)

### Download and unzip Spark
[Download](http://spark.apache.org/downloads.html) a spark version. As of this writing, we have tested with spark-1.5.2

### The TPCH dataset
We included a sample of the TPCH dataset scale1 in the [quickstart folder](https://github.com/SparklineData/spark-druid-olap/tree/master/quickstart). This is includes a sample of facts from the datascale1 dataset. Note the rows in the flattened dataset and the original lineitem table may not be the same; so don't use these datasets to compare result data values.

### Index sample tpch dataset

Follow the instructions [here](https://github.com/SparklineData/spark-druid-olap/wiki/Building-the-Druid-Index-for-the-TPCH-Dataset-using-the-Local-Indexing-Service) to create the Druid Index for the flattened dataset. Copy and edit the [tpch_index_task.json.template](https://github.com/SparklineData/spark-druid-olap/blob/master/quickstart/tpch_index_task.json.template). You need to change the location of the *baseDir* in your configuration. 

### Sample Spark Shell