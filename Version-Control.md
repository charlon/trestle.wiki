Github/Bitbucket
----------------

**Create a repository in your preferred version control system (i.e. Github)**

    1.Name the repository 
    2.Create a .gitignore
    3.Create a README.md 

Project Versioning
------------------

Back in your repository, initialize the git repository

    (repo-name)$ cd /repository_name
    (repo-name)$ git init

Add the remote Github repository, pull .gitignore file

    (repo-name)$ git remote add origin  https://github.com/charlon/your-repository-name.git
    (repo-name)$ git pull origin master

Add the current project

    (repo-name)$ git add project_name

Commit and push back to the remote Github repository

    (repo-name)$ git commit -m “Initial Django project commit.”
    (repo-name)$ git push -u origin master