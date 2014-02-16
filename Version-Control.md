Github/Bitbut
--------------------

Create a repository in your preferred version control system (Git).

**Virtualenv:**

    $ virtualenv [repo-name]
    $ cd [repo-name]
    $ source bin/activate

    (repo-name)$ cd ~/Django/adaptive-example


initialize the git repository


    (repo-name)$ git init


add the remove github repository, pull .gitignore file

    (repo-name)$ git remote add origin  https://github.com/charlon/adaptive-example.git
    (repo-name)$ git pull origin master



add the current project

    (repo-name)$ git add project_name



commit and push back to the remote github repository

    (repo-name)$ git commit -m “Initial Django project and app commit.”
    (repo-name)$ git push -u origin mast{er