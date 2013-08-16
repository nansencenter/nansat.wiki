![github structure](http://www.nersc.no/~antonk/github.png)

# Several scenarios of merging are available:

1. Simplest: work directly with nansencenter/nansat:master
<pre><code>
git clone https://github.com:nansencenter/nansat.git nansat # make local repo
# edit the code 
git commit -am 'some message'
git pull # merge remote repo into local repo
git push # update remote repo
</code></pre>

2. More sophisticated: work with nansencenter/nansat and branches
<pre><code>
git clone https://github.com:nansencenter/nansat.git nansat # make local repo
git checkout -b issue22 # make a branch for curent issue
# edit the code 
git commit -am 'some message'
git checkout master # switch back to master branch
git pull # update local master branch
git merge issue22 --no-ff # merge issue specific branch into master branch (keep history about branching)
git push # update remote repo
</code></pre>

3. Even more sophisticated: work with forks
<pre><code>
# fork nansencenter/nansat into your own repository e.g. akorosov/nansat
# work with your repository as in example 1 or 2
# submit pull request akorosov/nansat ==> nansencenter/nansat for updating the main repo
# submit and accept pull request nansencenter/nansat ==> akorosov/nansat for updating your own repo
</code></pre>

# Several scenarios of branching are available:

1. SVN-like
 * master - 'trunk' main working area
 * release - 'branches' stable releases

2. GIT-like
 * master - stable releases (rare merging from develop), long living
 * develop - version under development (frequent merging from issue specific branches), shared, long living
 * topic branches - multiple issue specific branches, main working area, usually not shared, short living