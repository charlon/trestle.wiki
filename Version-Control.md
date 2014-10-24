Github/Bitbucket
----------------

**Create an empty repository**

    1. Name the repository the same as your Django project 

Project Versioning
------------------

Back in your project root, initialize the git repository

    (projectenv)$ cd /project_name
    (projectenv)$ git init

First, add the .gitignore file to the  remote repository (to block non-version controlled items)

    (projectenv)$ git remote add origin https://github.com/charlon/your-repository-name.git
    (projectenv)$ git add .gitignore
    (projectenv)$ git commit -m "Adding the Git ignore file."
    (projectenv)$ git push -u origin master

Second, add the rest of the project's contents

    (projectenv)$ git add .

Commit and push back to the remote Github repository

    (projectenv)$ git commit -m "Initial Django project commit."
    (projectenv)$ git push