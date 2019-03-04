# Welcome to the CookieArmy wiki!

# Carpool Application: 

Carpooling has become a practical, cheap and stress-free way to move around. This project represents the design, architecture and development of a mobile based carpooling application based on microservices architecture. The application is designed to be scalable, efficient and with good performance. 

# Napkin Diagram:

[[https://github.com/psethu/architecture_carpool/blob/master/napkin.png]]

# Architecture Diagram:

[[https://github.com/jkumar10/architecture_carpool/blob/master/architecture.JPG]]




# Revised Architecture Diagram:

[[https://github.com/jkumar10/architecture_carpool/blob/master/revised_arc.JPG]]


## Service Description:

### Authorization microservice:
Authorization microservice written in Python Flask provides user registration and authentication via Json Web Token (JWT). The user information is encrypted and stored in SQLite database along with JWT tokens. 

### DB microservice: 
Developed in Java Spring Boot this microservice provides functionality for the user to view and book the available rides based on from and to destination. If the ride is not available, the user can also post his/her travel request.

### Email microservice:
Developed in Node JS this microservice’s functionality is to give email confirmation to the rider if the ride is booked.
User Interface:Since this application is built primarily for mobile devices the user interface is developed in Ionic which is a mobile app framework. 

### Main Goals:
* Implement continuous integration and deployment (CI/CD) using Jenkins.
* Deploy microservices on JetStream Virtual Machines
* Service Discovery using Consul
* UI enhancement

### Tasks Completed:
* CI/CD using Jenkins
* Deployment on JetStream VMs
* Service Discovery
* UI enhancement

### Testing:
* Jenkins Server:
[Jenkins](http://149.165.171.27:8080/)  <br>
Username: read <br>
Password: read <br>

* Consul for DB Servers: 
[Consul](http://149.165.171.27:8500/)

* Authorization Microservice:
[Auth](http://149.165.170.252:7998/)

* DB Microservice:
[DB](http://149.165.157.87:8082/offering)

* Email Microservice:
[Email](http://149.165.170.87:3000/)

* Application:
[App](http://149.165.168.54:8100/home)  <br>
This being a mobile application, please use a mobile/cellphone device screen layout in your respective browser to test.

### Tasks description and Steps for testing:
* The environment was setup on IU Jetstream OpenStack cloud environment with creation of network, security groups and instances. 

* For continuous integration and continuous delivery we have used Jenkins. Respective services have their own jobs which are connected via a Jenkins Pipeline. A deployment script has been created for each service so that when a build is triggered, the script automates the entire deployment process. Once a commit is triggered in “development” branch the jobs are build and the application goes live. To test the CI/CD a test commit can be made in the "development" branch.

* Jenkins Pipeline:
[[https://github.com/airavata-courses/CookieArmy/blob/api/imgdoc/jenkinspipeline.JPG]]


[[https://github.com/airavata-courses/CookieArmy/blob/api/imgdoc/jenkinsCICD.JPG]]


* For service discovery we have used Consul which provides service registry, health checks and DNS and HTTP interfaces which enable services to be discovered. We have provided service discovery for 3 instances of DB microservice.

[[https://github.com/airavata-courses/CookieArmy/blob/api/imgdoc/consul.JPG]]


* Some UI enhancements are made in comparison to previous milestone. Since it is a mobile application please use a mobile
device mode in your respective browser to test.

### Challenges faced:
* Consul service integration and configuration.
* Jenkins pipeline configuration. 
* Opening of Ports.
* Setting up local DNS.
* Floating/Changing IP Address Changes of Servers.
* Naming Convention of the Servers.
* Faced issues with choosing Service Discovery.
* Architecture issue realizing the Design Flaws and making improvements.
* Insufficient Documentation
* Current decisions on incorporation of Zookeeper, Curator



