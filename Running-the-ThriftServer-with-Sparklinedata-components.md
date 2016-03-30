1. Download the latest sparklinedata jar from [Spark Packages](http://dl.bintray.com/spark-packages/maven/SparklineData/spark-druid-olap/0.0.3/spark-druid-olap-0.0.3.jar)

2. Copy the scripts from [our Repo](https://github.com/SparklineData/spark-druid-olap/tree/master/scripts) to your spark sbin directory

3. to start the thriftserver issue:
```sh
sbin/start-sparklinedatathriftserver.sh <location of the downloaded jar>
```
**for example:**
```sh
sbin/start-sparklinedatathriftserver.sh ~/Downloads/spark-druid-olap-0.0.3.jar
```
for yarn run
```sh
./start-sparklinedatathriftserver.sh ~/Downloads/spark-druid-olap-assembly-0.0.3.jar --master yarn
```
4. To stop the thriftserver issue:
```sh
sbin/stop-sparklinedatathriftserver.sh 
```