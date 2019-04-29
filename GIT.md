### [Renaming a branch locally and remotely](https://gist.github.com/lttlrck/9628955)

````
git branch -m old_branch new_branch         # Rename branch locally    
git push origin :old_branch                 # Delete the old branch    
git push --set-upstream origin new_branch   # Push the new branch, set local branch to track the new remote
````

### [Remove a file from git control (remove from index)](https://stackoverflow.com/questions/2223308/how-to-remove-a-file-from-the-index-in-git)

````
git rm --cached [file]
````

### Creating patch and diff files from a PR

Append .diff or .patch to the PR url

```
https://www.github.com/raw/pogilvie/aproject/pull/102.diff
```