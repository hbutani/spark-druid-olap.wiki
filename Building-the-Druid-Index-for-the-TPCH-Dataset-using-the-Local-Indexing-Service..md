This assumes that you have setup Druid and have created the [Denormalized TPCH Dataset](https://github.com/SparklineData/spark-druid-olap/wiki/Generating-TPCH-Flattened-Dataset).

In the following we describe the procedure to use the [Druid Indexing Service](http://druid.io/docs/latest/configuration/indexing-service.html) in local mode. Use this procedure when indexing a small dataset in a dev. environment. For a production environment use the [HadoopDruidIndexer](http://druid.io/docs/latest/ingestion/batch-ingestion.html)

Ensure that the Druid __overlord__ service is running. Then issue a POST like the following:

```sh
curl -X 'POST' -H 'Content-Type:application/json' \
-d @/Users/hbutani/sparkline/tpch-spark-druid/druid/tpch_index_task.json \
localhost:8090/druid/indexer/v1/task
```

The overlord listens on port 8090 and indexing commands can be posted to it. The [Index Json](https://github.com/SparklineData/tpch-spark-druid/blob/master/druid/tpch_index_task.json) in this case points the TPCH datascale1 denormalized dataset.

The Status of the Indexing can be viewed at its [console](http://localhost:8090/console.html). Note that the local indexing service takes several hours to index even the datascale 1 TPCH dataset. For development purposes consider indexing only a small sample/subset of the datascale1 dataset.