Github/Bitbut
--------------------

Create a repository in your preferred version control system (Git).

**Virtualenv:**

    $ virtualenv [repo-name]
    $ cd [repo-name]
    $ source bin/activate

    (project_env)$ cd ~/Django/adaptive-example


initialize the git repository


    (project_env)$ git init


add the remove github repository, pull .gitignore file

    (project_env)$ git remote add origin  https://github.com/charlon/adaptive-example.git
    (project_env)$ git pull origin master



add the current project

    (project_env)$ git add project_name



commit and push back to the remote github repository

    (project_env)$ git commit -m “Initial Django project and app commit.”
    (project_env)$ git push -u origin mast{er