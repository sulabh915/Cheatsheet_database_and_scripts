
git commands :

```bash
git init    #for initilize git to current directory 
git status  #for checking the status of git to current directory , show red files means untraced files 
git add <file name> or . #for current direcotry # now this move to stage showing green
git rm <file> #moveout from the stage again showing red
git rm --cache <file>
git commit -m "your message" #now the file is tracked.

git restore #delete the file and restore with this commands

# config for user author
git config --global user.email "test@test.com"
git config --global user.name "Test"

#push an existing repository from the command line to gitub
git remote add origin https://github.com/sulabh916/repo_name.git
git remote -v  #check the origin 

#if facing error asking for authentication follow the steps
#generate the PAT (personal access token) from github
#add the repo url like this 
git remote set-url origin https://<PAT>@github.com/repo_name.git
git remote -v 

git branch -M master #when repository create in local, branch name is master if it is created in remote it is called main branch.

git push -u origin master
```
