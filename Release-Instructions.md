### **Before Starting anything please run the below Queries in MySQL.**
1)	CREATE SCHEMA `offering` ;
2)	use offering;
3)	CREATE TABLE `offering`.`offering_a_ride` (
`ID` INT NOT NULL AUTO_INCREMENT,
`DATE` VARCHAR(45) NOT NULL,
`Name` VARCHAR(45) NOT NULL,
`source` VARCHAR(45) NOT NULL,
`destination` VARCHAR(45) NOT NULL,
`time` VARCHAR(45) NOT NULL,
`amount` VARCHAR(45) NOT NULL,
`Passenger1` VARCHAR(45) NULL DEFAULT 'Available',
`Passenger2` VARCHAR(45) NULL DEFAULT 'Available',
`Passenger3` VARCHAR(45) NULL DEFAULT 'Available',
`Contact Details` VARCHAR(45) NOT NULL,
PRIMARY KEY (`ID`));
4)	USE `offering1`;
CREATE  OR REPLACE VIEW `offer_ride_view` AS 
select Date,ID,name,source,destination,time,amount from offering_a_ride
order by Date ASC;
5)	INSERT INTO `offering`.`offering_a_ride` (`DATE`, `Name`, `Source`, `Destination`, `time`, `amount`, `Contact Details`) VALUES ('Feb 09 2019', 'Gattu', 'Bloomington', 'Chicago', '11:30', '25', 'ramgattu@iu.edu');
INSERT INTO `offering`.`offering_a_ride` (`DATE`, `Name`, `Source`, `Destination`, `time`, `amount`, `Contact Details`) VALUES ('Feb 10 2019', 'Ishneet', 'Chicago', 'Bloomington', '17:30', '45', 'iarora@iu.edu');
INSERT INTO `offering`.`offering_a_ride` (`DATE`, `Name`, `Source`, `Destination`, `time`, `amount`, `Contact Details`) VALUES ('Feb 10 2019', 'Jainendra', 'Indianapolis', 'Bloomington', '21:30', '15', 'jainendrakumar10@gmail.com');

### For Email service 
First please download NodeJS .
go to the path of  email service in cmd
1)npm install
2)node app.js
 For SGA-mysql-Final application
Download Spring Tool Suite or from Eclipse Market place download Spring tools
After opening the folder in one of the above Applications In /src/main/resources path change the  username and password in application.properties to the login credentials according your mysql credetntials.
We need to run the application as spring boot application.

Before Starting anything please run the below Queries in MySQL.
*	CREATE SCHEMA `offering` ;
*	use offering;
*	CREATE TABLE `offering`.`offering_a_ride` (
`ID` INT NOT NULL AUTO_INCREMENT,
`DATE` VARCHAR(45) NOT NULL,
`Name` VARCHAR(45) NOT NULL,
`source` VARCHAR(45) NOT NULL,
`destination` VARCHAR(45) NOT NULL,
`time` VARCHAR(45) NOT NULL,
`amount` VARCHAR(45) NOT NULL,
`Passenger1` VARCHAR(45) NULL DEFAULT 'Available',
`Passenger2` VARCHAR(45) NULL DEFAULT 'Available',
`Passenger3` VARCHAR(45) NULL DEFAULT 'Available',
`Contact Details` VARCHAR(45) NOT NULL,
PRIMARY KEY (`ID`));
*	USE `offering1`;
CREATE  OR REPLACE VIEW `offer_ride_view` AS 
select Date,ID,name,source,destination,time,amount from offering_a_ride
order by Date ASC;
*	INSERT INTO `offering`.`offering_a_ride` (`DATE`, `Name`, `Source`, `Destination`, `time`, `amount`, `Contact Details`) VALUES ('Feb 09 2019', 'Gattu', 'Bloomington', 'Chicago', '11:30', '25', 'ramgattu@iu.edu');
INSERT INTO `offering`.`offering_a_ride` (`DATE`, `Name`, `Source`, `Destination`, `time`, `amount`, `Contact Details`) VALUES ('Feb 10 2019', 'Ishneet', 'Chicago', 'Bloomington', '17:30', '45', 'iarora@iu.edu');
INSERT INTO `offering`.`offering_a_ride` (`DATE`, `Name`, `Source`, `Destination`, `time`, `amount`, `Contact Details`) VALUES ('Feb 10 2019', 'Jainendra', 'Indianapolis', 'Bloomington', '21:30', '15', 'jainendrakumar10@gmail.com');




### For Email service 
First please download NodeJS .
go to the path of  email service in cmd
*  npm install
*  node app.js
 For SGA-mysql-Final application
Download Spring Tool Suite or from Eclipse Market place download Spring tools
After opening the folder in one of the above Applications In /src/main/resources path change the  username and password in application.properties to the login credentials according your mysql credetntials.
We need to run the application as spring boot application.

### **For UI**
We require ionic and Node JS.
go to the path of UI in cmd

*  npm install
*  npm install ionic
*  ionic serve
It runs on localhost:8100. Currently this application has been designed for 5 inch Screens. After inspect in chrome, use toggle device toolbar select the device.

