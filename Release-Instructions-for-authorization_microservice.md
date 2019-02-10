# SETUP PYTHON FLASK MICROSERVICE ENVIRONMENT

## Step 1: Clone the development branch : https://github.com/airavata-courses/CookieArmy.git

## Step 2: Install Python on your computer
* Go to Python downloads site (https://www.python.org/downloads/) download and run the installer. Add python to the PATH  which will allow you call it from command line. Confirm that C:\Python27; and C:\Python27\Scripts; is part of your path.

## Step 3: Install Pip
* Pip is automatically installed with Python version 2.7.9. It is available in the Scripts folder. To test Pip is installed open a command prompt (win+r->’cmd’->Enter) and try ‘pip help’.

## Step 4: Install virtualenv

* Run Command: pip install virtualenv
* virtualenv will make it possible to create individual environments to test the code.

## Step 5: Install virtualenvwrapper-win
* Run Command: pip install virtualenvwrapper-win or pip install virtualenvwrapper for Mac
* This will help you to manage multiple virtual environments.

## Step 6: In the command prompt go inside the cloned directory and make a virtual environment
* Run Command:   mkvirtualenv [virtual environment name]       
* e.g you can run like:  E:\CookieArmy> mkvirtualenv myflaskenv
* This will also activate the virtual environment.
* Successful execution will display like: (myflaskenv) E:\CookieArmy\

## Step 7: Go inside authorization_microservice folder 
* Run Command: pip install -r requirements.txt
* This will install all the required dependencies

## Step 8: Set project directory
* Run Command : setprojectdir .
* e.g. you can run like: (myflaskenv) E:\CookieArmy\authorization_microservice>setprojectdir .
* Next time when you will activate the environment you will automatically move at this path.
* After closing the cmd you can reactivate the environment by the command: workon [environment name]
* E.g. workon myflaskenv

## Step 9: Run Flask APP inside your environment 
* i.e. From inside (myflaskenv)E:\CookieArmy\authorization_microservice>
* set FLASK_APP=run.py
* set FLASK_DEBUG=1
* flask run --port=7998

## API CALLS:

POST: https://127.0.0.1:7998/registration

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