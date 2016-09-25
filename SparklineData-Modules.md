With the `0.4.0` release we support **pluggable modules**. A plugin can provide extra:
- SQL functions
- Logical Optimizer rules.
- Physical Optimizer rules.
- Rules that transform the parsed Logical Plan before they are processed by the Logical Optimizer.

See the [SparklineData Module trait](https://github.com/SparklineData/spark-druid-olap/blob/da15d1182b23041239d1ccc8115c26a41e9d6399/src/main/scala/org/apache/spark/sql/sparklinedata/SparklineDataModule.scala) for details on the extension points.

[Mysql Compatibility Sample module](https://github.com/SparklineData/mysql-compatibility-sample) is an example module.

The `spark.sparklinedata.modules` controls what modules are loaded. By default this is empty. The setting must be provided when the **thriftserver** starts; the settings is loaded once and applied to all sessions created in the server.