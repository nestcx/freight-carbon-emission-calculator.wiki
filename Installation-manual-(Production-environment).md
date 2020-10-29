# Installing the web app package

## Requirements before starting

* Python 3 needs to be installed, as the web app is developed in Flask, a Python framework
* PostGreSQL version 13 needs to be installed
* PGAdmin, which is a dashboard tool for PostGres databases: [https://www.pgadmin.org/download/](https://www.pgadmin.org/download/)
* The requirements.txt files
* The web app package file that has the .whl extension
* The configs.json file

<br />

## 1. Create the virtual environment

Navigate to the folder that you want to store the application in through the terminal, and type:

```
mkdir webapp
cd webapp
python3 -m venv venv
```

(For Windows):

`py -3 -m venv venv`

Download the zip file containing the packaged application here: **[Download](https://github.com/nestcx/freight-carbon-emission-calculator/raw/master/Packaged%20app/Australian%20Freight%20Carbon%20Calculator.zip)**


Then move the afcc-1.0.0-py3-none-any.whl, requirements.txt, and configs.json files to the newly created folder

<br />

## 2. Activate the environment

`. venv/bin/activate`

(For Windows):

`venv\Scripts\activate`

<br />

## 3. Install the package and requirements

Install the web app's package first

`pip install afcc-1.0.0-py3-none-any.whl`

Next, all the dependencies need to be installed. The list of dependencies are list in the provided requirements.txt file

`pip install -r requirements.txt`

<br />


## 4. Create the database using the dump file

### 4.1 Open PGAdmin and create a new server:
 
4.1.1. Enter a name for the server

4.1.2. Enter a hostname/address for the server. Enter `localhost` if server is to be hosted locally

4.1.3. Enter a password

### 4.2 Create a new database table:

4.2.1 Right click on the newly created server in the explorer

4.2.2 Select Create > Database from the dropdown menu

4.2.3 Enter a name for the db

4.2.4 Click save


### 4.3 Restore the backup file

4.3.1 Right click on the newly created database in the explorer

4.3.2 Select Restore from the dropdown menu

4.3.3 Navigate to the folder with the 'afcc_database_dump' file, then select the file (Make sure to choose 'All files' for the format select option)

4.3.4 Click restore


## 5. Modify the Configurations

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




## 6. Run app with a production server

6.1 Install the production WSGI server

`pip install waitress`

6.2 run the app

`waitress-serve --call afcc:create_app`

Then navigate to: [http://localhost:8080](http://localhost:8080)
