Install Git-Bash (https://git-scm.com/downloads)

Road to Collaboration (https://github.com/abdulmukit98/abdulmukit98.github.io/blob/main/_files/Activity_3.11.pdf)

### Authentication
```
git config --global user.name "Your name"
git config --global user.email "Your emaill"

//to remember password
git config credential.helper store

```

### Create a repository

```
touch README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin git@github.com:alexpchin/<reponame>.git
git push -u origin master
```


### Clone a repository
```
git clone "repository url"
git clone --branch "branchName" "branch url"

ex:
git clone https://github.com/abdulmukit98/abdulmukit98.github.io.git
git clone --branch orderPCB https://github.com/abdulmukit98/techshopJU.git
```

* create branch
```
git checkout -b "new branch name"

to go to a branch
   git checkout "branch name"

list of branch
    git branch -a

Checkout -b will create a new branch, without -b and you switch to an existing branch
```
### Check status
check what change is made
```
git status
git diff

// press q to exit git diff
```

### Git push
push from local repository to remote repository
```
git add --all
git commit -m "what is done"

git push -u origin "branch name"
** git push -u origin main
** git push -u origin orderPCB
```

### Git pull
fetch from remote repository
```
git pull
```


### merge
* To merge a branch, go to that branch
```
git checkout main
```
* then marge "sample branch" with main branch
```
git merge "branch name"
```
* then push main branch to remote repo
```
git push
no need -u (upload) since its already on server
```

### force pull
```
in git repository
    git fetch --all
    git reset --hard origin/master
```

### image resize
```
<a href="url"><img src="http://url.to/image.png" align="left" height="48" width="48" ></a>

<img src="http://url.to/image.png" align="left" height="48" width="48" >
```


