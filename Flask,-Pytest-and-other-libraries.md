# Installing Flask, the virtual environment and other libraries

To install all Flask, the libraries and the virtual environment, follow the steps below:

1. Go to the repo root directory, which is the afcc_web_app, via the command line.

2. If you have Python 3 installed and are on a Windows machine, create the virtual environment by typing: 

`py -3 -m venv venv` 

3. Activate the virtual environment by typing: 

`venv\Scripts\activate`

4. To install all the required libraries, type: 

`pip install -r requirements.txt`

# Running the Flask web server

To run the Flask web server, first ensure that you're at the Repo's root directory, which in our case is 'afcc_web_app'.
Then type: 

`set FLASK_APP=afcc`

`set FLASK_ENV=development`

`flask run`

The server should now be online and you should be able to enter these URLs in your browser: 

[http://localhost:5000](http://localhost:5000)

[http://localhost:5000/maproutes/search/address?input=123124124102948012948012984012948019284012984012948](http://localhost:5000/maproutes/search/address?input=123124124102948012948012984012948019284012984012948)

[http://localhost:5000/maproutes/route?startCoords=144.910115,-37.593950&endCoords=122.241955,-17.921737](http://localhost:5000/maproutes/route?startCoords=144.910115,-37.593950&endCoords=122.241955,-17.921737)

# Unit testing with Pytest

Assuming that all libraries have been installed correctly, unit testing should be very simple. Using the command line, make sure that you're at the Repo root directory, which is afc_web_app and type:

`python -m pytest`

## Creating unit tests

Pytest has some conventions that you must follow in order for it work properly.

First off, all files with unit tests inside them should be named as test_{filename}.py. For example: test_data_conversion.py

Second, all unit test functions must be named test_{name_of_test}

For more information about conventions, look here: [https://docs.pytest.org/en/stable/goodpractices.html#conventions-for-python-test-discovery](https://docs.pytest.org/en/stable/goodpractices.html#conventions-for-python-test-discovery)

# Extra documentation

The documentation here is just a basic step-by-step guide to get started on the project, for more reading about Flask, check out these links:

[https://flask.palletsprojects.com/en/1.1.x/installation/#](https://flask.palletsprojects.com/en/1.1.x/installation/#)

[https://flask.palletsprojects.com/en/1.1.x/tutorial/factory/#run-the-application](https://flask.palletsprojects.com/en/1.1.x/tutorial/factory/#run-the-application)