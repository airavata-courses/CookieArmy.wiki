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
Email Microservice did not break at 1300 samples. Error of 0.30% was observed at a load of 1380 samples while 0.70% at completed load of 1500 samples. <br>
Throughput at 0% error rate: 59.5.0 per second <br>
Test Scripts: https://github.com/airavata-courses/CookieArmy/tree/TestOps/Auth_Test/JMeter
<br>
<br>
[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/Cmd.JPG]]
[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/Summary1.3K.JPG]]
[[https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/Graph1.3K.JPG]]
![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/RTime.JPG)
