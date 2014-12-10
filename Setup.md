* Virtual environments
* Project scaffold
* Version control

Virtual environments
--------------------

Make sure that virtualenv is installed. You may need to install nodeenv for running Node applications in a virtual container. For this project template, LessCSS is used and compiled server-side using Node. Install nodeenv if you don't want to install the LessCSS compiler globally.

**Virtualenv:**

    $ virtualenv [projectenv]
    $ cd [projectenv]
    $ source bin/activate

Note: I typically name my virtualenv by taking the project name and adding "env" to it.

**Nodeenv:**

    $ pip install nodeenv
    $ nodeenv -p
    $ npm install less

Project scaffold
----------------

You may want to read about all the concepts that Scaffold incorporates into the architecture (read [Design Concepts](https://github.com/charlon/trestle/wiki/Home)).

**Install Django:**

    $ (projectenv) pip install django

**Start project using template**

    $ (projectenv) django-admin.py startproject --template=https://github.com/charlon/trestle/archive/master.zip --extension=py,in,html [project_name]

**Install dependencies:**

    $ (projectenv) cd [project_name]
    $ (projectenv) pip install -r requirements.txt

**Create local_settings.py**
    
    $ (projectenv) cp projectname/local_example.py projectname/local_settings.py

**Update local_settings.py settings**

Generate a secret key for your project using the URL provided

    SECRET_KEY = ''

**Run server:**

    $ (projectenv) python manage.py runserver 0.0.0.0:8000

At this point, you may want to start version controlling your project (read [Version Control](https://github.com/charlon/trestle/wiki/Version-Control)).

**Install apps**

    $ (projectenv) python manage.py startapp [app_name]


