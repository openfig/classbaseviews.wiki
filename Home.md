Welcome to the classbaseviews wiki!

setps :
python3 -m venv venv
active virual enviroment
pip install Django==3.2.6
pip freeze > requirements.txt
django-admin startproject config .
django-admin startapp classbaseviews


create github repositori:
    git init
    git add .

    # Adds the file to your local repository and 
        stages it for commit. To unstage a file, use 'git reset HEAD YOUR-FILE'.

    git commit -m "Add existing file"

    # Commits the tracked changes and prepares them to be pushed to a remote repository. To remove this 
        commit and modify the file, use 'git reset --soft HEAD~1' and commit and add the file again.

    git push origin main
    # Pushes the changes in your local repository up to the remote repository you specified
         as the origin
