## JMeter Load and Capacity Testing
### JMeter Test on DB Microservice:

Maximum Number of Threads passed: 1500 <br>
Ramp-up period: 1 second <br>
DB Microservice did not break at 1500 samples. Error of 0.21% was observed at a load of 2100 samples while 0.24% at completed load of 2500 samples. <br>
Throughput at 0% error rate: 68.9 per second <br>
Test Scripts: https://github.com/airavata-courses/CookieArmy/tree/TestOps/DB_Test/JMeter
<br>
<br>

[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/DB_Test/screenshots/Test1K.JPG]]
[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/DB_Test/screenshots/Summary1.5K.JPG]]
[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/DB_Test/screenshots/Graph1.5K.JPG]]
![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/DB_Test/screenshots/Latency.JPG)
![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/DB_Test/screenshots/Response%20Time.JPG)
<br>
<br>
### JMeter Test on Email Microservice:

Maximum Number of Threads passed: 1620 <br>
Ramp-up period: 1 second <br>
Email Microservice did not break at 1620 samples. Error of 0.11% was observed at a load of 1780 samples while 0.30% at completed load of 2000 samples. <br>
Throughput at 0% error rate: 45.0 per second <br>
Test Scripts: https://github.com/airavata-courses/CookieArmy/tree/TestOps/Email_Test/JMeter
<br>
<br>
[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/Email_Test/Screenshots/1.6KCmdline.JPG]]
[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/Email_Test/Screenshots/Summary1.6K.JPG]]
[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/Email_Test/Screenshots/Graph1.6K.JPG]]
[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/Email_Test/Screenshots/Summary1.7K.JPG]]
![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/Email_Test/Screenshots/RSummary.JPG)
![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/Email_Test/Screenshots/Throughput.JPG)
### JMeter Test on Auth Microservice:

Maximum Number of Threads passed: 1300 <br>
Ramp-up period: 1 second <br>
Auth Microservice did not break at 1300 samples. Error of 0.30% was observed at a load of 1380 samples while 0.70% at completed load of 1500 samples. <br>
Throughput at 0% error rate: 59.5.0 per second <br>
Test Scripts: https://github.com/airavata-courses/CookieArmy/tree/TestOps/Auth_Test/JMeter
<br>
<br>
[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/Cmd.JPG]]
[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/Summary1.3K.JPG]]
[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/Graph1.3K.JPG]]
![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/RTime.JPG)
<br>
<br>
## Overall Test results
<br>

![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/J_table.JPG)

![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/J_Graph.JPG)

As we can see from the above test results all our microservices are able to take near about 1500-2000 thread dumps in a ramp up period of 1 second without giving significant error rate. The best performing microservice is EMail microservice as it is a stateless microservice i.e. all instances of the microservice is completely isolated without maintaining any data dependency or synchronization between the different replicas of email service. In the other two microservices there is a data dependency among them in the form of relational database management system which doesn't scale up very well and affects data latency and throughput values. 
<br>
One way to improve our load results would be to setup read replicas (slaves), or even multi-master replication (read and writes possible from several DB instances which ultimately sync). Another architectural change would be using distributed key value store which can have lot of nodes which synchronize among themselves e.g. Hazelcast or to use secondary load-balancer like HAProxy.
