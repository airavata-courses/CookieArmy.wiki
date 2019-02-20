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