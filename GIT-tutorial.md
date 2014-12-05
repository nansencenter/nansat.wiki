#### Typical workflow:
```
# get the copy of the repository into dir nansat
git clone https://github.com/nansencenter/nansat.git nansat
# a few days later, refresh your local repo (to include any upstream changes now on github)
cd nansat ; git pull
# after getting familiar with the new code, return to the nansat dir
cd nansat
# switch to the develop branch
git checkout develop
# make new branch for your own work on some part of the ticket22
git checkout -b issue22-vrt-bug
# edit the code
git commit -am '1st commit'
# edit the code
git commit -am '2nd commit'
# repeat until the job is done
# switch back to the develop branch
git checkout develop
# get remote edits on your local computer
git fetch
# check what has been done on the server before merging
git diff origin/develop 
# merge remote edits into your develop branch
git merge origin/develop
# merge your edits into the develop branch keeping the history of merging (--no-ff)
git merge issue22-vrt-bug --no-ff
# edit the code for resolving conflicts if necessary
# push the latest version back to server
git push
# but if you wish to create a new branch that does not yet exist (so as not to disturb the current branch), use instead
git push -u origin issue_number
```
![GIT tutorial](http://nansencenter.github.io/nansat/images/git_tutor.png)

#### Release!
```
# go to the master branch
git checkout master
# merge the develop branch into master
git merge develop
# add tags (force  is needed to replace the same tags, move it up)
git tag -a v0.7 -m 'stable version 0.7' --force
git push -f --tags
```

#### Severe bug fix in the master
```
# make a branch from MASTER
git checkout master
git branch issueNNN-severe-bug
git checkout issueNNN-severe-bug
# fix the bug and add a test
# merge the branch into master
git checkout master
git merge issueNNN-severe-bug --no-ff
# update setup.py to point to new release
# add tags
git tag -a v0.7.1 -m 'stable version 0.7.1' --force
git push -f --tags
# don't forget to merge into develop
git checkout develop
git merge master
# don't forget to update setup.py to point to new release 0.8dev
```
#### More about git [here](http://git-scm.com/documentation)