# Command

### init git repository

```
git init
```

### clone local repository

```
git clone /path/to/repository
```

### clone remote repository

```
git clone username@host:/path/to/repository
```

### add changes to index

```
git add -A //add changes from all tracked and untracked files for current git project
git add . //changes from all tracked and untracked files for current directory
git add --ignore-removal . //changes from all tracked and untracked files for current directory except removal files
git add -u //update tracked files (modified and deleted) except new
```

### git undo add changes
```
git reset .
git reset <filename>
```

### commit changes to HEAD

```
git commit -m "commit message"
```

### push changes to nonexistent repository/server??

```
git remote add origin [server]
```

### push changes to remote repository

```
git push origin master
```

### branch

```
git branch -a
git checkout -b roland //new branch "roland" and checkout
git checkout master //checkout to "master" branch
git branch -d roland //delete branch "roland" 
git push origin roland //push branch "roland" to remote

```

### pull

```
git pull
```

### merge

```
git diff <source_branch> <target_branch>
git merge "roland" //merge branch "roland" to current branch
```

### tag

```
git log
git tag 1.0.0 1b2e1d63ff
```

### restore changes

```
git checkout -- [filename] //restore one file's change

git fetch origin
git reset --hard origin/master //restore all changes
```

### rebase

```
git rebase -i [startpoint] [endpoint]

git rebase [startpoint] [endpoint] --onto [branch]
git checkout master
git reset --hard  0c72e64
```

### stash

```
git stash
git stash list
git stash apply
git stash drop
```

