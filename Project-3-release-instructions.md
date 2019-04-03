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
* Orchestration and replication have ensured high fault tolerance. If one instance of the microservice is down or deleted, docker swarm ensures it is again recreated meanwhile diverting the load on the other microservice.
* UI enhancements are done with better popups and prompts. 
* Services have become more robust, scalable, fault tolerant and portable.

## Server Details
[Servers](https://github.com/airavata-courses/CookieArmy/wiki/Cookie-Army-Server-Details)

## Testing using JMeter
[Test Results](https://github.com/airavata-courses/CookieArmy/wiki/JMeter-Testing)

## Challenges Faced
* Understanding subnet configuration in Docker swarm for load balancing was time consuming and challenging.
* Solving distributed database synchronization issue for MySQL database required configuration using Galera cluster which was challenging.
* Port configurations in Docker Compose stack file.
* There were issues while testing microservices with JMeter. Initially the services were not performing well with error percentage as high as 40% due to incorrect load balancing configuration.

## Future Scope
* Implement Chaos Monkey for testing the microservices.
* Add additional microservice as a feature.
* Implement Kubernetes and benchmark it with Docker Swarm to compare the effectiveness in terms of performance and load balancing.
