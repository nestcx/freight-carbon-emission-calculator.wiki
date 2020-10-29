# Installing Flask, the virtual environment and other libraries

## Requirements before starting

* Python 3 needs to be installed, as the web app is developed in Flask, a Python framework
* PostGreSQL version 13 needs to be installed
* PGAdmin, which is a dashboard tool for PostGres databases: [https://www.pgadmin.org/download/](https://www.pgadmin.org/download/)
* The requirements.txt file, which contains a list of the libraries that need to be installed
* The configs.json file, which contains configurations for the web app to read from


To set up the development environment, follow the steps below:

1. Clone the Github repo using Git: 

[https://github.com/nestcx/freight-carbon-emission-calculator.git](https://github.com/nestcx/freight-carbon-emission-calculator.git)

**Or**

Download the zip file from Github and unzip it:

[https://github.com/nestcx/freight-carbon-emission-calculator.zip](https://github.com/nestcx/freight-carbon-emission-calculator.zip)

2. Go to the repo root directory, which is the afcc_web_app, via the command line.
3. If you have Python 3 installed, create the virtual environment by typing: 

Windows:  `py -3 -m venv venv`

Mac/Linux:  `python3 -m venv venv` 

4. Activate the virtual environment by typing: 

Windows: `venv\Scripts\activate`

Mac/Linux: `. venv/bin/activate`

5. To install all the required libraries, type: 

Windows: `pip install -r requirements.txt`

Max/Linux `python3 -m pip install -r requirements.txt`



# 1. Setting up the database with PGAdmin

We have included a dump of the database which contains all the database tables required for the app to function, as well as records containing geospatial data, which is used as part of the algorithm. To install

## 1.1 Creating the database

11.1. Enter a name for the server

1.1.2. Enter a hostname/address for the server. Enter `localhost` if server is to be hosted locally

1.1.3. Enter a password

1.1.4. Create a new database table:

1.1.5. Right click on the newly created server in the explorer

1.1.6. Select Create > Database from the dropdown menu

1.1.7. Enter a name for the db

1.1.8. Click save


### 1.2 Restore the backup file

1.2.1 Right click on the newly created database in the explorer

1.2.2 Select Restore from the dropdown menu

1.2.3 Navigate to the folder with the 'afcc_database_dump' file (The file that we have delivered), then select the file (Make sure to choose 'All files' for the format select option)

1.2.4 Click restore




## 2. Modify the Configurations

On startup, the web server reads the configs.json file to setup app.configs. These need to be configured beforehand


This application uses [https://openrouteservice.org/](https://openrouteservice.org/) for retrieving data about routes. For testing purposes, we have already created an account and added the token to the configs file, however this is temporary. You must create a new account with them and generate a new key.

To configure the token key that's used to communicate to the map and route API service:

`"token_key": "<Token key>"`


Next, you need to configure the db connection string to the point the server and database: 

`"db_string": "postgres://<username>:<password>@<server>/<db>"`

You also need to configure the mail server settings for sending emails.

`"default_sender_email": "<email address>",`

`"email_sender_app_password": "<email address password>",`

`"mail_server": "<mail server>",`

`"mail_server_port": <port>,`

`"mail_use_tls": <true or false - depends on the mail server - this information should be easily accessible>,`

`"mail_use_ssl": <true or false - depends on the mail server - this information should be easily accessible>`





# 3. Running the Flask web server

To run the Flask web server, first ensure that you're at the Repo's root directory, which in our case is 'afcc_web_app'.
Then type: 

Windows:

`set FLASK_APP=afcc`

`set FLASK_ENV=development`

`flask run`



Mac/Linux:

`export FLASK_APP=afcc`

`export FLASK_ENV=development`

`flask run`



The server should now be online and you should be able to enter these URLs in your browser: 

[http://localhost:5000](http://localhost:5000)



# 9. Unit testing with Pytest

Assuming that all libraries have been installed correctly, unit testing should be very simple. Using the command line, make sure that you're at the Repo root directory, which is afc_web_app and type:

`python -m pytest`