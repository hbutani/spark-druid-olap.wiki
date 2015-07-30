## Query Building
The [DruidQueryBuilder](https://github.com/SparklineData/spark-druid-olap/blob/master/src/main/scala/org/sparklinedata/druid/DruidQueryBuilder.scala) mainatins a map from the Druid Query Result columnName to the triple: (Expression, spark DataType, druid DataType):
- Expression is the [Catalyst Expression](https://github.com/apache/spark/blob/9914b1b2c5d5fe020f54d95f59f03023de2ea78a/sql/catalyst/src/main/scala/org/apache/spark/sql/catalyst/expressions/Expression.scala) that the Druid column in the Result row represents. 
- The DataType of the Expression in the original SQL plan.
- The DataType of the value returned by Druid.
The 2 datatypes need not match; during rewrite a check is made to see if the conversion from the Druid datatype to Spark Expression datatype is valid. If not, the rewrite doesn't happen.

This map as populated as expressions from the Aggregate Operator are added to the DruidQueryBuilder.