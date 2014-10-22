Github/Bitbucket
----------------

**Create a repository**

    1.Name the repository 
    2.Create a .gitignore
    3.Create a README.md 

Project Versioning
------------------

Back in your project root, initialize the git repository

    (repo-name)$ cd /project-name
    (repo-name)$ git init

Add the remote repository add .gitignore (to block non-version controlled items)

    (repo-name)$ git remote add origin https://github.com/charlon/your-repository-name.git
    (repo-name)$ git add .gitignore
    (repo-name)$ git commit -m "Adding the Git ignore file."
    (repo-name)$ git push -u origin master

Add the current project's contents

    (repo-name)$ git add .

Commit and push back to the remote Github repository

    (repo-name)$ git commit -m "Initial Django project commit."
    (repo-name)$ git push