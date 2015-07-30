## Query Building
The [DruidQueryBuilder](https://github.com/SparklineData/spark-druid-olap/blob/master/src/main/scala/org/sparklinedata/druid/DruidQueryBuilder.scala) mainatins a map from the Druid Query Result columnName to the triple: (Expression, spark DataType, druid DataType):
- Expression is the [Catalyst Expression](https://github.com/apache/spark/blob/9914b1b2c5d5fe020f54d95f59f03023de2ea78a/sql/catalyst/src/main/scala/org/apache/spark/sql/catalyst/expressions/Expression.scala) that the Druid column in the Result row represents. 
- The DataType of the Expression in the original SQL plan.
- The DataType of the value returned by Druid.
The 2 datatypes need not match; during rewrite a check is made to see if the conversion from the Druid datatype to Spark Expression datatype is valid. If not, the rewrite doesn't happen.

This map as populated as expressions from the Aggregate Operator are added to the DruidQueryBuilder.

## Setting up the Output Schema of the PhysicalRDD Operator that wraps the Druid RDD
The Physical Plan in Spark contains a PhysicalRDD Operator at its base that wraps the [DruidRDD](https://github.com/SparklineData/spark-druid-olap/blob/master/src/main/scala/org/sparklinedata/druid/DruidRDD.scala) build by the [DruidRelation](https://github.com/SparklineData/spark-druid-olap/blob/master/src/main/scala/org/sparklinedata/druid/DruidRelation.scala). More on the overall translation process can be found here ???
The schema for the PhysicalRDD Operator is formed by creating a StructType of each of the columns in the Map maintained by the DruidQueryBuilder. For Grouping Expressions that were AttributeReferences in the original Plan, we reuse their ExprIds; for non AttributeReferences new ExprIds are generated. 

## Projection on top of the PhysicalRDD Operator.
The Projection Operator exposes the same schema as the Aggregation Operator it replaces. Its ProjectionList is formed from the aggregation expressions of the original Agg. Operator. Each expression is transformed by replacing any expressions that have output columns in the child PhysicalRDD to AttributeReferences. This mapping relation is exactly what the DruidQueryBuilder map provides. The following rules are followed:
* The AttributeReference 