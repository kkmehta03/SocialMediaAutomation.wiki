# Django tutorial  :
[Django girls](https://tutorial.djangogirls.org/en/django/)

## Create a virtual environment :
``mkdir somefolder``
``cd somefolder``
`` python -m venv virtualEnvironmentName``

### Activate the environment :
``source virtualEnvironmentName\bin\activate``

#### Upgrade pip first :
``python3 -m pip install --upgrade pip``

## Install Django (or anything by throwing it in requirements.txt file) :
``pip install -r requirements.txt``

## Migrate manage.py after making changes (generally in settings.py) :
``python3 manage.py migrate``

## Start webserver : 
``python manage.py runserver``
 
## Create an admin of the website - superuser 
``python manage.py createsuperuser --email something@example.com username admin``

## Create application :
``python manage.py startapp appName``

## Add models in database :
``python manage.py makemigrations modelName``
