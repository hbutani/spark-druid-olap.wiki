These are against the denormalized(flattened) TPCH sales star schema as described in the [Simple Example](https://github.com/SparklineData/spark-druid-olap/wiki/Simple-Example)

### Basic Aggregation
**SQL**
```sql
select l_returnflag, l_linestatus, count(*), 
       sum(l_extendedprice) as s, max(ps_supplycost) as m, avg(ps_availqty) as a,count(distinct o_orderkey)  
from orderLineItemPartSupplier 
group by l_returnflag, l_linestatus
```

**Logical Plan**
```
Aggregate [l_returnflag#69,l_linestatus#70], [l_returnflag#69,l_linestatus#70,COUNT(1) AS c2#109L,SUM(l_extendedprice#66) AS s#106,MAX(ps_supplycost#81) AS m#107,AVG(CAST(ps_availqty#80, LongType)) AS a#108,COUNT(DISTINCT o_orderkey#53) AS c6#110L]
 Project [l_extendedprice#66,o_orderkey#53,ps_supplycost#81,l_returnflag#69,l_linestatus#70,ps_availqty#80]
  Relation[o_orderkey#53,o_custkey#54,o_orderstatus#55,...
```

**Physical Plan**
```
Project [l_returnflag#69,l_linestatus#70,alias-1#112L AS c2#109L,alias-2#111 AS s#106,alias-3#115 AS m#107,alias-4#113 AS a#108,alias-7#114L AS c6#110L]
 PhysicalRDD [alias-2#111,alias-3#115,alias-7#114L,alias-4#113,l_returnflag#69,l_linestatus#70,alias-1#112L], DruidRDD[2] at RDD at DruidRDD.scala:16
```

**Druid Query**
```
{
    "jsonClass" : "GroupByQuerySpec",
    "queryType" : "groupBy",
    "dataSource" : "tpch",
    "dimensions" : [ {
      "jsonClass" : "DefaultDimensionSpec",
      "type" : "default",
      "dimension" : "l_returnflag",
      "outputName" : "l_returnflag"
    }, {
      "jsonClass" : "DefaultDimensionSpec",
      "type" : "default",
      "dimension" : "l_linestatus",
      "outputName" : "l_linestatus"
    } ],
    "granularity" : "all",
    "aggregations" : [ {
      "jsonClass" : "FunctionAggregationSpec",
      "type" : "count",
      "name" : "alias-1",
      "fieldName" : "count"
    }, {
      "jsonClass" : "FunctionAggregationSpec",
      "type" : "doubleSum",
      "name" : "alias-2",
      "fieldName" : "l_extendedprice"
    }, {
      "jsonClass" : "FunctionAggregationSpec",
      "type" : "doubleMax",
      "name" : "alias-3",
      "fieldName" : "ps_supplycost"
    }, {
      "jsonClass" : "FunctionAggregationSpec",
      "type" : "longSum",
      "name" : "alias-5",
      "fieldName" : "sum_ps_availqty"
    }, {
      "jsonClass" : "FunctionAggregationSpec",
      "type" : "count",
      "name" : "alias-6",
      "fieldName" : "count"
    }, {
      "jsonClass" : "CardinalityAggregationSpec",
      "type" : "cardinality",
      "name" : "alias-7",
      "fieldNames" : [ "o_orderkey" ],
      "byRow" : true
    } ],
    "postAggregations" : [ {
      "jsonClass" : "ArithmeticPostAggregationSpec",
      "type" : "arithmetic",
      "name" : "alias-4",
      "fn" : "/",
      "fields" : [ {
        "jsonClass" : "FieldAccessPostAggregationSpec",
        "type" : "fieldAccess",
        "fieldName" : "alias-5"
      }, {
        "jsonClass" : "FieldAccessPostAggregationSpec",
        "type" : "fieldAccess",
        "fieldName" : "alias-6"
      } ]
    } ],
    "intervals" : [ "1992-12-31T16:00:00.000-08:00/1997-12-31T16:00:00.000-08:00" ]
  }
```