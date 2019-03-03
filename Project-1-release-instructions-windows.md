### All Pre-requisites which required-
1) Python - [Download](https://www.python.org/downloads/ ) ,

   Add python to the PATH  which will allow you call it from command line
2) Pip - Pip is already installed if you are using Python 2 >=2.7.9 or Python 3 >=3.4

   Click for [Instructions](https://www.makeuseof.com/tag/install-pip-for-python/)

3) MYSQL Download - 
        a)  [Windows](https://dev.mysql.com/downloads/windows/installer/8.0.html) , [Instructions](https://dev.mysql.com/doc/refman/8.0/en/windows-installation.html)
        b)  [MAC](https://dev.mysql.com/downloads/mysql/ ) , [Instructions](https://dev.mysql.com/doc/refman/5.6/en/osx-installation-pkg.html)

4) Node.js - [Download](https://nodejs.org/en/download/) , [Instructions](https://www.taniarascia.com/how-to-install-and-use-node-js-and-npm-mac-and-windows/)

5) Spring Tool Suite [Download](https://spring.io/tools)  
        If you already have Eclipse then you from Eclipse Market place download Spring tools

### Step 1: [Clone the development branch](https://github.com/airavata-courses/CookieArmy.git)
   Command-git clone -b  "development" https://github.com/airavata-courses/CookieArmy.git

### Step 2:SETUP PYTHON FLASK MICROSERVICE ENVIRONMENT
  
  1: Install virtualenv

* Run Command: pip install virtualenv
* virtualenv will make it possible to create individual environments to test the code.

 2: Install virtualenvwrapper-win
* Run Command: pip install virtualenvwrapper-win or pip install virtualenvwrapper for Mac
* This will help you to manage multiple virtual environments.

 3: In the command prompt go inside the cloned directory and make a virtual environment
* Run Command:   mkvirtualenv [virtual environment name]       
* e.g you can run like:  E:\CookieArmy> mkvirtualenv myflaskenv
* This will also activate the virtual environment.
* Successful execution will display like: (myflaskenv) E:\CookieArmy\

 4: Go inside authorization_microservice folder 
* Run Command: pip install -r requirements.txt
* This will install all the required dependencies

 5: Set project directory
* Run Command : setprojectdir .
* e.g. you can run like: (myflaskenv) E:\CookieArmy\authorization_microservice>setprojectdir .
* Next time when you will activate the environment you will automatically move at this path.
* After closing the cmd you can reactivate the environment by the command: workon [environment name]
* E.g. workon myflaskenv

 6: Run Flask APP inside your environment 
* i.e. From inside (myflaskenv)E:\CookieArmy\authorization_microservice>
* export FLASK_APP=run.py
* set FLASK_APP=run.py
* flask run --port=7998

 API CALLS:

POST : https://127.0.0.1:7998/registration

{     
“email”: “email of the user”,
“name”: “name of the user”,
“password”: “password of the user”
}


POST: https://127.0.0.1:7998/login

{     
“email”: “email of the user”,
“password”: “password of the user”
}




### Step 3:**Please run the below Queries on MySQL Database.**
1)    CREATE SCHEMA offering ;
2)    use offering;
3)    CREATE TABLE offering.offering_a_ride ( ID INT NOT NULL AUTO_INCREMENT, DATE VARCHAR(45) NOT NULL, Name VARCHAR(45) 
      NOT NULL, source VARCHAR(45) NOT NULL, destination VARCHAR(45) NOT NULL, time VARCHAR(45) NOT NULL, amount 
      VARCHAR(45) NOT NULL, Passenger1 VARCHAR(45) NULL DEFAULT 'Available', Passenger2 VARCHAR(45) NULL DEFAULT 
      'Available', Passenger3 VARCHAR(45) NULL DEFAULT 'Available', Contact_Details VARCHAR(45) NOT NULL, PRIMARY KEY 
      (ID));
4)    USE offering; CREATE OR REPLACE VIEW offer_ride_view AS select Date,ID,name,source,destination,time,amount from 
      offering_a_ride order by Date ASC;
5)    INSERT INTO offering.offering_a_ride (DATE, Name, Source, Destination, time, amount, Contact_Details) VALUES ('Feb 
      09 2019', 'Gattu', 'Bloomington', 'Chicago', '11:30', '25', 'ramgattu@iu.edu');
      INSERT INTO offering.offering_a_ride (DATE, Name, Source, Destination, time, amount, Contact_Details) VALUES ('Feb 
      10 2019', 'Ishneet', 'Chicago', 'Bloomington', '17:30', '45', 'iarora@iu.edu'); 
      INSERT INTO offering.offering_a_ride (DATE, Name, Source, Destination, time, amount, Contact_Details) VALUES ('Feb 
      10 2019', 'Jainendra', 'Indianapolis', 'Bloomington', '21:30', '15', 'jainendrakumar10@gmail.com');



### Step 4: For SGA-mysql-Final application
 1: The Folder name for this Service is -SGA-mysql-FINAL

 2:After opening the folder in one of the above Eclipse or Spring Tool Suite, you need to make a small change in application.properties file which is  in /src/main/resources 

 3:spring.datasource.username=username and  spring.datasource.password=password
   This is going to be your mysql username and password which is required for setting up the connection.

 4:We need to run the application as spring boot application.

### For Email service 
Folder name is -'EMAIL SERVICE'
Go to the path of  email service in cmd/terminal
*  npm install
*  node app.js

### **For UI**
Folder name is - 'Hybrid Mobile App'
We require ionic and Node JS.
go to the path of UI in cmd

*  npm install
*  npm install -g cordova ionic
*  ionic serve


It runs on localhost:8100. Currently this application has been designed for 5 inch Screens. After inspect in chrome, use toggle device toolbar select the device.

