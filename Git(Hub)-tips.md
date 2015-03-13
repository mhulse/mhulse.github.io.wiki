### Catching up

```bash
$ git status
$ git fetch upstream
$ git co master
# If you have local uncommited changes that you don’t care about:
$ git co . # Nukes everything.
$ git co master
$ git rebase upstream/master
$ git push origin master
$ git lg # View log
```

### Working with origin/master upstream repo

Clone repo locally.

Fork repo on GitHub or BitBucket.

Next, edit the locally-cloned repo’s config:

```text
[remote "origin"]
	url = git@bitbucket.org:mhulse/REPO.git
```

Or just fork, then clone your fork and skip the above step.

```bash
$ git remote add upstream git@bitbucket.org:USER/REPO.git

$ git remote show

$ git fetch upstream

$ git checkout -b NEW-BRANCH-NAME

$ git add .

$ git commit -am 'COMMIT MESSAGE HERE'

$ git checkout master

$ git rebase upstream/master

$ git merge NEW-BRANCH-NAME

$ git push origin master
```

Once fork has been merged:

```bash
$ git fetch --all

$ git rebase upstream/master

$ git push origin master

$ git remote update && git status
```

### Update local fork with upstream/original

```bash
$ cd repo/
# Verify:
$ git remote -v
# Add upstream:
$ git remote add upstream
# Verify:
$ git remote -v
# Fetch:
$ git fetch upstream
# If not already, switch to master:
$ git checkout master
# Merge:
$ git merge upstream/master
# Check status:
$ git remote update && git status
```

At this point, you’ll want to commit/sync any changes you just pulled from upstream.

* [Configuring a remote for a fork](https://help.github.com/articles/configuring-a-remote-for-a-fork/)
* [Syncing a fork](https://help.github.com/articles/syncing-a-fork/)