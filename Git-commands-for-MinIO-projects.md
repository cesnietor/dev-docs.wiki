## Git Commands:

When adding a new repository repository to local dev,
rename the minio/<project> to upstream.
```
git remote rename origin upstream 
```

List remote repositories like:
```
git remote -v
```
Add new remote repository like:
```
git add <nameof_repo> <url_path>
```

Set forked branch to origin
```
git remote add origin https://github.com/cesnietor/operator
```

To rebase to upstream e.g. minio/minio 
```
git reset --hard upstream/master
```
To revert to previous commit
```
git reset HEAD~
```