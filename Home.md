# Welcome to the CookieArmy wiki!

# Carpool Application: 

Carpooling has become a practical, cheap and stress-free way to move around. This project represents the design, architecture and development of a mobile based carpooling application based on microservices architecture. The application is designed to be scalable, efficient and with good performance. 

# Napkin Diagram:

[[https://github.com/psethu/architecture_carpool/blob/master/napkin.png]]

# Architecture Diagram v1:

[[https://github.com/jkumar10/architecture_carpool/blob/master/architecture.JPG]]




# Revised Architecture Diagram v2:

[[https://github.com/jkumar10/architecture_carpool/blob/master/revised_arc.JPG]]

# Revised Architecture Diagram v3:

![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/P3Arch.jpeg)

# Revised Architecture Diagram v4 Final:

![](https://github.com/airavata-courses/CookieArmy/blob/TestOps/Auth_Test/screenshots/a4arch.JPG)

## Service Description

### Authorization microservice:
Authorization microservice written in Python Flask provides user registration and authentication via Json Web Token (JWT). The user information is encrypted and stored in SQLite database along with JWT tokens. 

### DB microservice: 
Developed in Java Spring Boot this microservice provides functionality for the user to view and book the available rides based on from and to destination. If the ride is not available, the user can also post his/her travel request.

### Email microservice:
Developed in Node JS this microservice’s functionality is to give email confirmation to the rider if the ride is booked.
User Interface:Since this application is built primarily for mobile devices the user interface is developed in Ionic which is a mobile app framework.   

### [Assignment 1 Release Instructions Windows](https://github.com/airavata-courses/CookieArmy/wiki/Project-1-release-instructions-windows)

### [Assignment 1 Release Instructions Linux](https://github.com/airavata-courses/CookieArmy/wiki/Project-1-release-instructions-Linux)

### [Assignment 2 Release Instructions](https://github.com/airavata-courses/CookieArmy/wiki/Project-2-release-instructions)

### [Assignment 3 Release Instructions](https://github.com/airavata-courses/CookieArmy/wiki/Project-3-release-instructions)

### [Assignment 4 Release Instructions](https://github.com/airavata-courses/CookieArmy/wiki/Project-4-release-instructions)



      


