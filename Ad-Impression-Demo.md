# Analyzing and reporting Ad impressions and clicks

In the advertising world there are two kinds of reporting and analysis needs. 

1. Aggregating and reporting on data in near real time. ( count of users by dimension, or sum of revenue by media type) 
2. Batch mode datawarehouse analysis across a large time period with slice and dice and drill downs. 

In this example we are going to look at the #2 - where the data volume can be large and many dimensions with high cardinality makes interactive analysis using BI tools like Tableau a burden. 

Sample data sets and indexes are available as an Amazon AMI. Please [Contact us](http://sparklinedata.com/contact/) for access  

We take a dataset that has been combined and cleaned. This dataset is derived from an event log capturing ad impressions and clicks. 

This set of ad event facts is combined with master data information about advertisers, campaigns, domains ( sites) and Geo information. The following is the data model with the star schema. 

First we will create the dimension tables representing the master data for our domain( Advertiser, Campaigns, Domains/Sites and Geographical information). These tables are set up in Spark. 

Please see [SparklineData Setup](https://github.com/SparklineData/spark-druid-olap/wiki/Running-the-ThriftServer-with-Sparklinedata-components) for information on running a thrift server on Spark with the necessary components. 
```

### The zip code master table
drop table zipmaster;

create  table zipmaster(
zipcode string,
type string, 
primarycity string, 
acceptablecities string, 
unacccities string, 
state string, 
county string, 
timezone string, 
acode string, 
lat string, 
long string, 
worldregion string,
country string,
decom string, 
estpop string, 
notes string
)
USING com.databricks.spark.csv
      OPTIONS (path "/data/sparkline/Data/datasets/zip_code_db.csv",
      "quote", " ",
      header "false", delimiter ",");

### The Advertiser master table
drop table admaster;
create  table admaster (
advid string,
advname string)
USING com.databricks.spark.csv
      OPTIONS (path "/data/sparkline/Data/datasets/advertisers.csv",
      "quote", " ",
      header "false", delimiter ",");

### The campaign master table

drop table campmaster;
    
create  table campmaster (
campid string,
campname string)
USING com.databricks.spark.csv
      OPTIONS (path "/data/sparkline/Data/datasets/campaigns.csv",
      "quote", " ",
      header "false", delimiter ",");

### The domains/Site master table

drop table sitemaster;
create  table sitemaster (
siteidmaster string,
sitename string)
USING com.databricks.spark.csv
      OPTIONS (path "/data/sparkline/Data/datasets/sitemaster.csv",
      "quote", " ",
      header "false", delimiter ",");
 
### The fact table containing ad impression and click events

drop table ad;
 
CREATE  TABLE ad(
dt string, 
hr string, 
sourcename string, 
uuid string, 
site_id string, 
advertiser_id string, 
campaign_id string, 
zip string, 
revenue double , 
media_type_id string, 
mobile_platform string,
model string, 
numimpr double, 
numclicks double
)
      USING com.databricks.spark.csv
      OPTIONS (path "/data/sparkline/Data/adData/alldata3.csv",
      header "false", delimiter ",")
;
```

##Indexes

SparklineData uses Druid to create an OLAP Index. The OLAP Index increases query performance on Spark by 20-30 times based on our tests. See [benchmark](https://github.com/SparklineData/spark-druid-olap/blob/master/docs/benchmark/BenchMarkDetails.pdf) for more information. 

We have created an Index based on a star join of the ad fact data with the above master data. The Index definition is as follows. We use the Druid Indexing service and create and Index. SparklineData then exposes this indexed data set as a Spark Dataframe that can be queries using Spark SQL/HiveQL. 

```
{
  "type": "index",
  "spec": {
    "dataSchema": {
      "dataSource": "adAll",
      "parser": {
        "type": "string",
        "parseSpec": {
          "format": "csv",
          "timestampSpec": {
            "column": "hr",
            "format": "yyyyMMddHH"
          },
          "columns": [
            "dt",
            "hr",
            "source_name",
            "uuid",
            "advertiser_id",
            "campaign_id",
            "zip",
            "revenue",
            "media_type_id",
            "mobile_platform",
            "model",
            "numimpr",
            "numclicks",
            "zipmaster",
            "primarycity",
            "state",
            "county",
            "areacode",
            "country",
            "advname",
            "campname",
            "siteidmaster",
            "sitename"
          ],
          "delimiter": ",",
          "dimensionsSpec": {
            "dimension": [
              "hr",
              "site_id",
              "advertiser_id",
              "campaign_id",
              "zip",
              "media_type_id",
              "mobile_platform",
              "zipcode",
              "state",
              "country",
                "county",
            "areacode",
            "advid",
            "advname",
            "campid",
            "campname",
            "siteidmaster",
            "sitename",
              "primarycity"
            ],
            "dimensionExclusions": [],
            "spatialDimensions": []
          }
        }
      },
"metricsSpec": [
        {
          "type": "count",
          "name": "count"
        },
        {
          "type": "doubleSum",
          "name": "revenue",
          "fieldName": "revenue"
        },
        {
          "type": "doubleSum",
          "name": "numimpr",
          "fieldName": "numimpr"
        },
        {
          "type": "doubleSum",
          "name": "numclicks",
          "fieldName": "numclicks"
        }
      ],
      "granularitySpec": {
        "type": "uniform",
        "segmentGranularity": "DAY",
        "queryGranularity": "HOUR",
        "intervals": ["2015-08-01/2015-08-02"]
      }
    },
    "ioConfig": {
      "type": "index",
      "firehose": {
        "type": "local",
        "baseDir": "/data/sparkline/Data/adData/",
        "filter": "alldata3.csv"
      }
    },
    "tuningConfig": {
      "type": "index",
      "partitionsSpec": {
        "type": "hashed",
        "targetPartitionSize": 5000000
      },
      "leaveIntermediate": false,
      "cleanupOnFailure": true,
      "overwriteFiles": false,
      "ignoreInvalidRows": false
    }
  }
}

```
## Creating the Indexed ad data frame using SparklineData 

Once the data is indexed, start the druid services and the thrift server( see wiki pages for more details on setup and operations). 

In addition to the fact and master table created earlier, we now are going to create an indexed fact table in Spark.

```
drop table adInd2;

CREATE  TABLE adInd2
      USING org.sparklinedata.druid
      OPTIONS (sourceDataframe "ad",
      timeDimensionColumn "hr",
      druidDatasource "adAll",
      druidHost "localhost",
      druidPort "8082",
      starSchema ' {   "factTable" : "adInd2",   "relations" : [ {     "leftTable" : "adInd2",     "rightTable" : "zipmaster",     "relationType" : "n-1",     "joinCondition" : [ {       "leftAttribute" : "zip",       "rightAttribute" : "zipcode"     } ]   }, {     "leftTable" : "adInd2",     "rightTable" : "admaster",     "relationType" : "n-1",     "joinCondition" : [ {       "leftAttribute" : "advertiser_id",       "rightAttribute" : "advid"     } ]   }, {     "leftTable" : "adInd2",     "rightTable" : "campmaster",     "relationType" : "n-1",     "joinCondition" : [ {       "leftAttribute" : "campaign_id",       "rightAttribute" : "campid"     } ]   }, {     "leftTable" : "adInd2",     "rightTable" : "sitemaster",     "relationType" : "n-1",     "joinCondition" : [ {       "leftAttribute" : "site_id",       "rightAttribute" : "siteidmaster"     } ]   }    ] }   ');

```

This definition specified the Sourcedataframe - ad - that we created earlier and also specifies the star schema relationships between this fact table and the master tables we already created. 

Now you are all set to query against this adInd2 data frame joining it to the master tables for sub second query responses. 

#Key Benefits of the SparklineData Accelerator

1. Leverages the high powered indexing mechanism of [Druid](http://druid.io/).
2. Brings the power of Spark to the speed of OLAP Indexes making interactive BI on very large data sets possible.
3. Uses SQL to query indexed data. This brings the best visualization options like Tableau to a very fast BI backend.
4. Based on Apache Spark and Druid, both open source, removing the burden of yet another database.
5. Plugs in easily to work on AWS, EMR or in house Hadoop clusters. 