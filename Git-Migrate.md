Reference: https://gist.github.com/CESARDELATORRE/388d69047418c17462b3afeba448f378  
https://linuxize.com/post/how-to-rename-local-and-remote-git-branch/  

## Git mirror

## Rename a branch locally and remotely
1. Start by switching to the local branch which you want to rename:  
`git checkout <old_name>`  
2. Rename the local branch by typing:  
`git branch -m <new_name>`  
At this point, you have renamed the local branch.  
If you’ve already pushed the <old_name> branch to the remote repository, perform the next steps to rename the remote branch.  
3. Push the <new_name> local branch and reset the upstream branch:  
`git push origin -u <new_name>`  
4. Delete the <old_name> remote branch:  
`git push origin --delete <old_name>`  
