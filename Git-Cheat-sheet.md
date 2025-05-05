
After installing git, set the global variables

```
git config --global user.email "james.comiskey@ibm.com"
git config --global user.name "James Comiskey"
```

Global config settings are saved under the local profile `~/.gitconfig`


Copy a github repo to local machine
```
git clone https://github.com/vonjim/Ansible-Cisco-Configuration.git
```

New or worked on files need to be added to in git.
```
git add hello_world.py
```

To commit the files being worked to the local git repo. Included is a message
```
git commit -m "Adding hello_world.py to repo"
```

Looking under the hood, the commit adds the new changes as objects in the `.git/objects` directory

Using git log will keep track of all changes made to the local git repo.
```
git log
```

To see if there are any files that have been changed but not commited
```
git status 
```

Git makes an alias for the remote repo cloned from github. By default the alias is called origin
```
git remote -v
 - origin  https://github.com/vonjim/Ansible-Cisco-Configuration.git (fetch)
 - origin  https://github.com/vonjim/Ansible-Cisco-Configuration.git (push)
```
 
When copying the changes back to the github repo, use git push <destination repo> <local repo>
```
git push origin master
```

To check the name of the local repo used above, use git branch
```
git branch
```

If you want to work on the code but not have it merge with the master branch yet, you can create a new branch
```
git branch dev
```

To switch between branches
```
git checkout dev
```

Any new files or changes made in a branch will not appear in the master branch.
To merge the files from one branch in to another, go in to the master branch and use git merge
```
git merge dev
```

To pull changes from the github repo and update local repo, use:
```
git fetch githubrepo
git merge githubrepo
```

ssh-keygen -t ed25519 -C "james-comiskey@ibm.github.com"