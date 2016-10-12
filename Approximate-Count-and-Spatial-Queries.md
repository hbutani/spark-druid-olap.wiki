We can push _approximate count_ and _spatial_ filters to Druid, if the index has the relevant HyperLogLog, Sketch or Spatial Index on the column.

## Approximate Count Queries
Approximate Aggregations are pushed to Druid if the **pushHLLTODruid** option is true on the Druid DataSource(by default this is true). The **approx_count_distinct** is translated to a **hyperUnique** aggregation in Druid; whereas [DataSketch](https://datasketches.github.io/docs/KeyFeatures.html#theta-sketches)hive udfs are pushed down as a [ThetaSketch](http://druid.io/docs/0.9.1.1/development/extensions-core/datasketches-aggregators.html) aggregator to druid.

When defining a Druid DataSource define _DruidRelationColumnInfos_ to describe the association of source columns to the relevant HyperLogLog, Sketch or Spatial Index. For example consider a ZipCodes DataSet where each row captures the recording of presence(no other metric) at a given time, location(longitude, latitude) and place(state, county, city, zipcode). We build a Druid Index with a HLL and Sketch for the City column(i.e. the city dimension is replaced by an approximate sketch data-structure of it) and a Spatial Index based on the latitude/longitude fields. The Field definition will be:

```json
[  
   {  
      "jsonClass":"DruidRelationColumnInfo",
      "column":"city",
      "hllMetric":"unique_city",
      "sketchMetric":"city_sketch"
   },
   {  
      "jsonClass":"DruidRelationColumnInfo",
      "column":"latitude",
      "spatialIndex":{  
         "druidColumn":"coordinates",
         "spatialPosition":0,
         "minValue":-90.0,
         "maxValue":90.0
      }
   },
   {  
      "jsonClass":"DruidRelationColumnInfo",
      "column":"longitude",
      "spatialIndex":{  
         "druidColumn":"coordinates",
         "spatialPosition":1,
         "minValue":-180.0,
         "maxValue":180.0
      }
   }
]
```
The entire DDL for the Druid DataSource is:
```sql
CREATE TABLE if not exists zipCodes
      USING org.sparklinedata.druid
      OPTIONS (sourceDataframe "default.zipCodesBase",
      timeDimensionColumn "record_date",
      druidDatasource "zipCodes",
      druidHost 'localhost',
      zkQualifyDiscoveryNames "true",
      numProcessingThreadsPerHistorical '1',
      columnInfos '[ {   "jsonClass" : "DruidRelationColumnInfo",   "column" : "city",   "hllMetric" : "unique_city",   "sketchMetric" : "city_sketch" }, {   "jsonClass" : "DruidRelationColumnInfo",   "column" : "latitude",   "spatialIndex" : {     "druidColumn" : "coordinates",     "spatialPosition" : 0,     "minValue" : -90.0,     "maxValue" : 90.0   } }, {   "jsonClass" : "DruidRelationColumnInfo",   "column" : "longitude",   "spatialIndex" : {     "druidColumn" : "coordinates",     "spatialPosition" : 1,     "minValue" : -180.0,     "maxValue" : 180.0   } } ]',
      allowTopNRewrite "true")
```
### Approx_Count_Distinct Examples
Now we can write queries that compute the approximate count for cities. Here are couple of examples:

```sql
select approx_count_distinct(city)  
from zipCodes;

select approx_count_distinct(city)
from zipCodesFull 
where substring(state,1,1) = 'N';
```

These get executed as hyperunique aggregations on Druid. For the second query the Druid Query is:
```json
{  
   "jsonClass":"TimeSeriesQuerySpec",
   "queryType":"timeseries",
   "dataSource":"zipCodesAll",
   "intervals":[  
      "2016-01-01T00:00:00.000Z/2016-01-01T00:00:01.000Z"
   ],
   "granularity":"all",
   "filter":{  
      "jsonClass":"JavascriptFilterSpec",
      "type":"javascript",
      "dimension":"state",
      "function":"function (state) {\n            \n            \n              \n\n            return(((state).substr(0, 1))  ==  (\"N\"));\n            }"
   },
   "aggregations":[  
      {  
         "type":"hyperUnique",
         "name":"alias-1",
         "fieldName":"unique_city"
      }
   ],
   "context":{  
      "queryId":"query-1091728133402033"
   }
}
```

## DataSketch Queries
_Coming Soon_

## Spatial Queries
_Coming Soon_