# Contributing to shepherd

## Wiki

It's a little tricky to fork shepherd.wiki.git. Here's one way to do it.

1. Fork shepherd.git (as FREPO/shepherd.git)

1. In the github web interface, add a wiki page.
   Best if it's empty.

1. You will now be able to clone FREPO/shepherd.wiki.git, so do that.
   If the wiki page you added is not empty, delete all the contents now.
   This avoids merge conflicts (see below)

1. Add upstream as a remote
```
git add remote upstream https://github.com/ShephedProject/shepherd.wiki.git
git fetch upstream
```

1. Now, replace your master branch with upstream's. This is only needs to be
done once. It also changes your published history, which may mess things up
for anyone silly enough to have forked your fork.

```
git checkout origin/master
# bring upstream's history into your branch
git merge upstream/master
# create a new branch based on the last upstream commit
git reset --hard <last upstream commit>
git checkout -b fork
# replace your master with the new branch
git branch -D master
git push --delete origin master
git branch -m fork master
git push -u origin master
```

1. Later changes - you should be able to follow the normal github flow.


