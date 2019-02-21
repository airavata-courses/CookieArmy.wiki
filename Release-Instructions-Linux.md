**Setup and Deploy Flask Microservice on Linux Environment** 

Below steps tested on Ubuntu 18.04-amd-64-server.

**STEP 1:** Deploy setupflask.sh file on Ubuntu OS present in Cookie Army repo in branch development and Assignment 1.<br/>Command:<br>
          ./setupflask.sh

**STEP 2:** After deploying the above script a directory "environments" will be created.<br/>
         Clone https://github.com/airavata-courses/CookieArmy.git   (from Assignment 1 branch) inside environments 
         directory

**STEP 3:** Activate flask environment.<br/>Command:<br>
            source myflaskenv/bin/activate

**Step 4:** Go to path:
       (myflaskenv) ubuntu@ip-xxx-xx-xx-x:~/environments/CookieArmy/authorization_microservice

**STEP 5:** Run Flask microservice
Commands: <br>
* export FLASK_APP=run.py
* set FLASK_APP=run.py
* set FLASK_DEBUG=1
* flask run --port=7998

**API CALLS:**

POST : https://127.0.0.1:7998/registration
{
“email”: “email of the user”, “name”: “name of the user”, “password”: “password of the user” }

POST: https://127.0.0.1:7998/login
{
“email”: “email of the user”, “password”: “password of the user” }


**Installing MYSQL on Ubuntu**

1)sudo apt update

2)sudo apt install mysql-server

3)sudo mysql

4)ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';

5)FLUSH PRIVILEGES;

if you wanna connect to mysql in general use the below line
**sudo mysql -u root -p**

**Please run the below Queries on MySQL Database.**
1)  CREATE SCHEMA offering ;
2)  use offering;
    CREATE TABLE offering.offering_a_ride ( ID INT NOT NULL AUTO_INCREMENT, DATE VARCHAR(45) NOT NULL, Name VARCHAR(45) 
    NOT NULL, source VARCHAR(45) NOT NULL, destination VARCHAR(45) NOT NULL, time VARCHAR(45) NOT NULL, amount VARCHAR(45) 
    NOT NULL, Passenger1 VARCHAR(45) NULL DEFAULT 'Available', Passenger2 VARCHAR(45) NULL DEFAULT 'Available', Passenger3 
    VARCHAR(45) NULL DEFAULT 'Available', Contact_Details VARCHAR(45) NOT NULL, PRIMARY KEY (ID));
3)  USE offering; CREATE OR REPLACE VIEW offer_ride_view AS select Date,ID,name,source,destination,time,amount from 
    offering_a_ride order by Date ASC;
4)  INSERT INTO offering.offering_a_ride (DATE, Name, Source, Destination, time, amount, Contact_Details) VALUES ('Feb 09 
    2019', 'Gattu', 'Bloomington', 'Chicago', '11:30', '25', 'ramgattu@iu.edu'); INSERT INTO offering.offering_a_ride 
    (DATE, Name, Source, Destination, time, amount, Contact_Details) VALUES ('Feb 10 2019', 'Ishneet', 'Chicago', 
    'Bloomington', '17:30', '45', 'iarora@iu.edu'); INSERT INTO offering.offering_a_ride (DATE, Name, Source, Destination, 
    time, amount, Contact_Details) VALUES ('Feb 10 2019', 'Jainendra', 'Indianapolis', 'Bloomington', '21:30', '15', 
    'jainendrakumar10@gmail.com');

**For SGA-mysql-Final application**
1)  The Folder name for this Service is -SGA-mysql-FINAL
2)  You need to make a small change in application.properties file which is in SGA-mysql-FINAL/src/main/resources
3)  spring.datasource.username=username and spring.datasource.password=password This is going to be your mysql username and password which is required for setting up the connection
4)  We need Java to run the Application.<br>
    You can install Java by-<br>
    sudo apt update;<br>
    sudo apt install openjdk-8-jdk;<br>
    Just check java version to see if installation was fine<br>
    java -version;

5)  Need to install Maven <br>
    sudo apt install maven;

6)  Now in  SGA-mysql-FINAL folder run- mvn install <br>
    then go to target folder and run- <br>
    java -jar SGA-mysql-FINAL-0.0.1-SNAPSHOT.jar

**For Email service**
Folder name is -'EMAIL SERVICE' Go to the path of email service in cmd/terminal

1) sudo apt update;
2) sudo apt install nodejs;
3) sudo apt install npm;
4)  Now inside 'EMAIL SERVICE' foder run- <br>npm install
5) node app.js

**For UI**

Folder name is - 'Hybrid Mobile App' We require ionic and Node JS. go to the path of UI in cmd

1) sudo npm install;
2) sudo npm install -g @angular/cli;
3) sudo npm install -g cordova ionic;
4) sudo ionic serve;

### 
It runs on localhost:8100. Currently this application has been designed for 5 inch Screens. After inspect in chrome, use toggle device toolbar select the device.

