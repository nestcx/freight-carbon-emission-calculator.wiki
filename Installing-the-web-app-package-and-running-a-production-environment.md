# Installing the web app package

## Requirements before starting

* Python 3 needs to be installed, as the web app is developed in Flask, a Python framework
* The requirements.txt files
* The web app package file that has the .whl extension
* The configs.json file

<br />

## 1. Create the virtual environment

```
mkdir webapp
cd webapp
python3 -m venv venv
```

(For Windows):

`py -3 -m venv venv`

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

## 4. Run app with a production server

4.1 Install the production WSGI server

`pip install waitress`

4.2 run the app

`waitress-serve --call afcc:create_app`
