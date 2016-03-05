##Contributing
! NOTE: When in doubt call @rkrishnasanka / @vprashant1

!! NOTE: Make sure you understand what is happening in all the steps before doing any of this

!!! NOTE: Have extra caution when using rebase because it changes the history of the commits. It can seriously screw things up. Best bet is to do all this on a backup and not push until 1000% sure.

###Updating dev to the latest
Please create a new branch from dev and make all updates to it. This is typically the workflow on command line to create the new branch:

```
git pull origin dev
git checkout dev
git checkout -b branchwithfeaturename
```
###Commiting
Please make sure that you commit all changes to dev

###Updating dev
Rebase all your changes on top of the latest dev branch state. The rebase -i command replays all the code modifications you made on top of the latest version of dev opens an interactive session where you can compress/edit all the commit messages you made on the branch.

```
git pull origin dev
git checkout branchwithfeaturename
git rebase -i dev
```
Typically once this is done you will no longer have any merge errors because it will at every state ask you to fix the merge errors.
```
git checkout dev
git merge branchwithfeaturename
git push origin dev
```

And finally the a more detailed version of this tutorial is available here: http://www.joslynesser.com/blog/archives/2010/09/06/git-workflow-for-small-teams/
