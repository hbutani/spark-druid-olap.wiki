# Analyzing and reporting Ad impressions and clicks

In the advertising world there are two kinds of reporting and analysis needs. 

1. Aggregating and reporting on data in near real time. ( count of users by dimension, or sum of revenue by media type) 
2. Batch mode datawarehouse analysis across a large time period with slice and dice and drill downs. 

In this example we are going to look at the #2 - where the data volume can be large and many dimensions with high cardinality makes interactive analysis using BI tools like Tableau a burden. 

Sample data sets and star schema. 

We take a dataset that has been combined and cleaned. This dataset is derived from an event log capturing ad impressions and clicks. 

This set of ad event facts is combined with master data information about advertisers, campaigns, domains ( sites) and Geo information. The following is a star schema. 

