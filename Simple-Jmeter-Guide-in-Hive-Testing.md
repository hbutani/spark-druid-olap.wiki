# 1. Special Tips
## 1.1 SQL format
  `Though the hive request share the same sampler format with mysql database query which is JDBC request,
there is still a little difference that the hive query should not be put the semicolon(;) at the end of query.
You need to remove it or the query won't work. As for query type, the select statement can meet many JDBC requests even including create and set.`
## 1.2 Auto Commit Setting
     `In the JDBC Connection Configuration, set the Auto Commit to True, or the hive won't support it. At least
in the version of 3.0.`
## 1.3 Hiding Part of GUI
     `Dragging the right border of GUI and you will see the hidden part. It represent the running time, the console window button(Click it to display/hide console) and currently running threads(users)/total threads(users).`
## 1.4 WorkBench
     `In the test plan sometimes you want just execute part of the thread groups. Then you can cut the part you don't execute and then paste it in the workbench. However, remember recovering it before exit Jmeter or you will lose it.`
## 1.5 Clear History
     `If you execute several times of the test plan. you will find the former history would not be excluded. To 
clear the history. Click the button in the buttons bar to clear it. One is for part remove and the another is for global clear.`
## 1.6 Heap Dump
     `If the runnning stuck and costs several hours(if you don't set the running duration). See the logs or the command line of jmeter. There might be a heap dump which means that you set so many threads that your machine can not handle it. In that time, even it works at end. Sometimes the final result just refelect your machine performance, not your server clusters.`
# 2. Download and Configuration
## 2.1 The Jmeter
## 2.2 Related Jar

# 3. Test Plan
## 3.1 Basic Components
## 3.2 Process

# 4. Running and Monitoring
## 4.1 Tips

# 5. Result Analysis 
## 5.1 Overall Result
## 5.2 Each Sampler(Request) Result