If you are already an OpenIRIS developer, you might be surprised by the pace that we announce the new releases. This is partly because of our development strategy, in which we try to release more often with more new features and bug fixes. 

Thus, to guide OpenIRIS developers to easily migrate their ongoing development projects to the newer releases of OpenIRIS. We strongly encourage you to use `git` to facilitate the overall migration process. 

### Migrate your fully-tested commits onto the newer version of OpenIRIS

If you have cloned our repository using `git`, probably you have created a new branch for your ongoing development project. 
```
git checkout -b your_branch_name
```

In your branch, maybe you have several commits already, or you may have several updated or new files which are not yet committed. I recommend you to make all the staged updates into a new commit before the migration. Of course, to make commit, you should move the unstaged files into the staged area first. 
```
git add path/to/the/file/to/stage.java
```

Then, you can do the commit. 
```
git commit -m 'this is your commit message.'
```

After that, you must return to the master branch, and pull the new version of OpenIRIS.
```
git checkout master
git pull
```

Now, you have the new version of OpenIRIS. To migrate your existing project onto the new OpenIRIS, you should first create a new branch.
```
git checkout -b your_new_branch_name
```

Now you are ready to do the migration. Let's merge the existing branch `your_branch_name` into the new branch `your_new_branch_name`. 
```
git merge your_branch_name
```

OK. Then you might see the message that the merge is successfully done, or there are some conflicts that you should resolve manually. If the merge is successful, then there's nothing more you should do. But if there are some conflicts, you should `vi` the files (or `emacs`, or whatever your favorite text editor, even Eclipse) to resolve them. After resolving them, you should manually add the files into the staged area.
```
git add path/to/the/resolved/file.java
```

All you have to do now is to check if your project is OK by testing them. 

### Migrate your not-yet-fully-tested ongoing project onto the new OpenIRIS

All the basic process is the same, except that you have not made any commit to your branch. If you do not want to make any commits before testing the project, just stash the all updated or newly created files into the stash area.
```
git stash
```

Then, go back to the master to pull the new version.
```
git checkout master
git pull
```

Then, fork a new branch.
```
git checkout -b your_new_branch_name
```

And finish your migration by applying the stashed files onto your branch.
```
git stash apply --index
```

Of course there might be some conflicts. If any, the resolution process is the same with the one given above. 
