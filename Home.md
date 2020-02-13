Welcome to the git-conflict wiki!

Central Workflow
1. Create two repo(folders) in your local machine
2. Git bash in each folder and initialise the repo ( git init )
3. git remote add origin (URL of your central repo)
4. pull files of the central repo for both repos by using : git pull origin master
For folder 1:
5. open a file, makes changes and save it
6. git status (whether a file has been added to index or not)
7. git add .
8. git status (Green) added to index
9. git commit -m "Message"
10. git push origin master
For folder 2:
5. open a file, makes changes and save it
6. git status (whether a file has been added to index or not)
7. git add .
8. git status (Green) added to index
9. git commit -m "Message"
10. git push origin master
                               Conflict occurs

git pull --rebase origin master to locate where the conflict is or use 
git status to locate the conflict
To resolve the conflict: use git mergetool and select the lines of code you want to keep
Save and exit using Esc to exit the editor and :wq to save and exit
git rebase --continue
git push origin master
                              Conflict resolved


Feature Branch Workflow
git branch feature1
git checkout feature1
vim addition1.txt -> make some changes -> Esc :wq 
git add . 
git commit -m "adding feature"
git push origin feature1 (creates a remote tracking branch and pushes into it)
if one user wants others to know who is working on the same feature about what he has changed GOTO:
pull requests in github -> compare changes-> base=master, compare=feature1
create a new pull requests


