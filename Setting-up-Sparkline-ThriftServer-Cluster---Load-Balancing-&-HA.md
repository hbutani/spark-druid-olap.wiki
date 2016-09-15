To handle multiple concurrent client connections, often it is necessary to setup more than one Sparkline Thrift Server.Client application can be made agnostic of multiple servers using Dynamic Service Discovery feature of SparklineThrift Server. This feature is similar to HiveServer2 Dynamic Service Discovery; refer to following link for more details.
https://docs.hortonworks.com/HDPDocuments/HDP2/HDP-2.3.4/bk_hadoop-ha/content/ha-hs2-service-discovery.html

Follow following steps to enable Dynamic Service Discovery/LB/HA 

1. Install Spark & Sparkline Accelerator Jar on all the machines.

2. Update hive_site.xml
hive.server2.support.dynamic.service.discovery=true
hive.server2.zookeeper.namespace=hiveserver2 (change this to reflect the namespace that you want to use)
hive.zookeeper.quorum="localhost:8080” (ZooKeeper host:port ‘,’ separated list if using ZooKeeper Ensemble)

3. Bring up Sparkline Thrift Server

4. Change client connection URL to point to ZooKeeper
Connection URL:
jdbc:hive2://<zookeeper_ensemble>/<db>;serviceDiscoveryMode=zooKeeper; zooKeeperNamespace=<hiveserver2_namespace>
Example: jdbc:hive2://localhost:2181/default;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=hiveserver2

Each thrift Server will register itself with Zookeeper when it comes up & removes it self when it goes down.
Client specifies ZooKeeper address & HS2 name space; client then gets redirected to one of the available HS2 servers. ZooKeeper load balances client connections in round robin fashion. Note there is no transparent failover for active sessions in case ThriftServer goes down.
