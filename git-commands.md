
# git commands
### general commands
* git init >> to create git repo in the current directory
* git status >> to show the status of the repo
* git add (fileName) OR (.) >> to start track one files or . for entire directory
* git diff >> to show the exact changes that have been done in the file
* git log >> to see all commits and who made changes 
* git reset --hard (CommitID) >> to rollback to specific commit
* git remote -v >> to show you which repo you are using now and make changes to
* git checkout -b (branchName) >> to logout from the current branch and create new branch
* git switch (branchName) >> to switch from one branch to another

### git branching
* git branch (AnyName) >> will create new branch
* git switch (branchName) >> to switch from one branch to another

### git push life sycle
1. git add (fileName) OR (.) >> to start track one files or . for entire directory , this first command when do any changes before the commit
2. git commit -m "comment" >> to commit the changes that you done , -m to add a comment for this commit