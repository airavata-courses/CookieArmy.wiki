## Revised Architecture Diagram

![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/P3Arch.jpeg)

## Tasks Accomplished

* Containerization of each microservice using Docker.
* Microservice orchestration and load balancing using Docker Swarm.
* Distributed Database synchronization for DB service using Galera cluster.
* Capacity and Load Testing using Apache JMeter.
* Enhanced User Interface.
* Architectural changes in API Gateway.

## Improvements

* Using Docker containers ensure consistency across multiple development and release cycles, standardizing the application environment.
* More effective CI system with Jenkins integrated with Docker.
* Load Balancing on individual microservices.
* Load balancing and synchronization of MYSQL DB using Docker
* Orchestration and replication have ensured high fault tolerance. If one instance of the microservice is down or deleted, docker swarm ensures it is again recreated meanwhile diverting the load on the other microservice.
* UI enhancements are done with better popups and prompts. 
* Services have become more robust, scalable, fault tolerant and portable.

## Server Details

| IP Address     | Service       | Link  |
| -------------  |:-------------:| -----:|
|149.165.156.229|Email 1 |http://149.165.156.229:3000/|
| 149.165.171.157|Email 2|http://149.165.171.157:3000/ |
| 149.165.170.92 |Email 3 |http://149.165.170.92:3000/ |
|149.165.171.155 |	DB Service 1 |http://149.165.171.155:8082/offering |
| 149.165.171.134 |	DB Service 2 |http://149.165.171.134:8082/offering |
| 149.165.171.111 |	DB Service 3 |http://149.165.171.111:8082/offering |
| 149.165.156.229 | Authentication Service 1 |http://149.165.156.229:7998/ |
| 149.165.171.157 | Authentication Service 2 |http://149.165.171.157:7998/ |
| 149.165.170.92 | Authentication Service 3 |http://149.165.170.92:7998/ |
| 149.165.156.229 | DB Service 2.1 |http://149.165.156.229:8082/request |
| 149.165.171.157 | DB Service 2.2 |http://149.165.171.157:8082/request |
| 149.165.170.92 | DB Service 2.3 |http://149.165.170.92:8082/request |

| 149.165.156.229 | User Interface | http://149.165.156.229:8100/ |
| 149.165.171.139 | Jenkins | http://149.165.171.139:8080 |



## Testing using JMeter
[Test Results](https://github.com/airavata-courses/CookieArmy/wiki/JMeter-Testing)

## Challenges Faced
* Understanding subnet configuration in Docker swarm for load balancing was time-consuming and challenging.
* Making the containers communicate with each other in a particular docker swarm cluster so that only any IP could be used to access the particular service
* Solving distributed database synchronization issue for MySQL database required configuration using Galera cluster which was challenging.
* Port configurations in Docker Compose stack file.
* There were issues while testing microservices with JMeter. Initially, the services were not performing well with error percentage as high as 40% due to incorrect load balancing configuration.

## Future Scope
* Implement Chaos Monkey for testing the microservices.
* Add additional microservice as a feature.
* Implement Kubernetes and benchmark it with Docker Swarm to compare the effectiveness in terms of performance and load balancing.
* Data replication for authorization microservice.

## For peer evaluation of Docker and Swarm clusters
We can add your public key to our master instance i.e. ubuntu@149.165.171.139 <br>
Once you have logged into ubuntu@149.165.171.139 from this machine you can log into other machines by commands:<br>

* DB service: 
ssh ubuntu@149.165.156.229 <br>

* Auth service: 
ssh ubuntu@149.165.156.229 <br>

* Email service: 
ssh ubuntu@149.165.156.229 <br> <br>
* And so on and so forth for other instances. <br>
Then you can try running your docker commands, e.g. sudo docker service ls <br>
for other services as well. <br>

Thanks, <br>
Team CookieArmy
