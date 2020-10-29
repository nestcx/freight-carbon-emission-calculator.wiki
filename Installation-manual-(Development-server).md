# Installing Flask, the virtual environment and other libraries

To set up the development environment, follow the steps below:

1. Clone the Github repo using Git: 

[https://github.com/nestcx/freight-carbon-emission-calculator.git](https://github.com/nestcx/freight-carbon-emission-calculator.git)

**Or**

Download the zip file from Github and unzip it:

[https://github.com/nestcx/freight-carbon-emission-calculator.zip](https://github.com/nestcx/freight-carbon-emission-calculator.zip)

2. Go to the repo root directory, which is the afcc_web_app, via the command line.

3. If you have Python 3 installed and are on a Windows machine, create the virtual environment by typing: 

`py -3 -m venv venv` 

4. Activate the virtual environment by typing: 

`venv\Scripts\activate`

5. To install all the required libraries, type: 

`pip install -r requirements.txt`

# Running the Flask web server

To run the Flask web server, first ensure that you're at the Repo's root directory, which in our case is 'afcc_web_app'.
Then type: 

`set FLASK_APP=afcc`

`set FLASK_ENV=development`

`flask run`

The server should now be online and you should be able to enter these URLs in your browser: 

[http://localhost:5000](http://localhost:5000)

# Unit testing with Pytest

Assuming that all libraries have been installed correctly, unit testing should be very simple. Using the command line, make sure that you're at the Repo root directory, which is afc_web_app and type:

`python -m pytest`
