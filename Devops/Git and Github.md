
git commands :

```bash
git init    #for initilize git to current directory 
git status  #for checking the status of git to current directory , show red files means untraced files 
git add <file name> # now this move to stage showing green
git rm <file> #moveout from the stage again showing red
git rm --cache <file>
git commit -m "your message" #now the file is tracked.

git restore #delete the file and restore with this commands

# config for user author
git config --global user.email "test@test.com"
git config --global user.name "Test"

#push an existing repository from the command line
git remote add origin https://github.com/sulabh916/repo_name.git
git branch -M main
git push -u origin main
```
