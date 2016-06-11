Hello everybody and thank you for helping out with this repository!

The general process of working on a file (using the command line) in this repository in the following:

- Pick or create a issue on GitHub about the file you'll be working on and assign it to yourself.
- After having the repository cloned (once)     
    `git clone https://github.com/OpenGreekAndLatin/First1KGreek.git`  
or your master branch updated to the latest version,     
    `git checkout master`  
    `git pull origin master`  
create a branch and switch to it.  
    `git branch <branch name>` (e.g. `git branch annette-issue155`)    
    `git checkout <branch name>`  
- Now you can work on the file of the issue you assigned yourself to.  
- Then commit your changes, use a descriptice message including the issue number and push them to GitHub.  
    `git add -A`  
    `git commit -m “#155 Added @n=’pr’ attributes to several files”`  
    `git push origin <branch name>`    
- Now you can make a pull request on GitHub to origin and wait for one of the persons in charge to check and merge it.