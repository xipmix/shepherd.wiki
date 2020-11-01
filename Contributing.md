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

1. What about later changes? Unfortunately the github web ui does not support
   the normal fork/branch/pull-request flow, though this has been requested
   (e.g. https://github.community/t/how-to-fork-a-wiki-and-send-a-pr/2006).
   Instead you will have to ask for PRs to be pulled from the command line
   by the shepherd maintainers. That would go something like:
```
cd shepherd.wiki
git checkout master
git remote add https://github.com/<Contributor>/shepherd.wiki.git pr991
git fetch pr991
git merge --squash pr991/<topicbranchname>
git commit -m"Wiki update from <Contributor> - <description>"
git remote remove pr991
git push origin master
```

