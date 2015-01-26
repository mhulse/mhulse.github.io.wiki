### Clone repo locally ...

... and recurse submodules:

 ```bash
 # A development location on your local drive:
 $ git clone --recursive git://github.com/registerguard/marketplace.git
 $ cd marketplace
 ```

* [How to `git clone` including submodules?](http://stackoverflow.com/a/4438292/922323)

### Update Git sub-module in parent repo and push everything back up to GitHub.

Make sure you're working on the right branch.

**Technique #1:**

[`$ git submodule update --remote`](http://stackoverflow.com/questions/8642668/how-to-make-submodule-with-detached-head-to-be-attached-to-actual-head)

**Technique #2:**

First, `cd` to the directory that contains the sub-module. For example:

```bash
$ cd ~/github/registerguard/django-ad-manager/ad_manager/static/ad_manager
```

Next, run:

```bash
$ git pull
```

If you get an error like:

> Not currently on any branch.

... then run:

```bash
$ git checkout master
```

Alternatively, you could run:

```bash
$ git status
```

... to see if you're on "a branch", then run:

```bash
$ git pull
```

Finally, open GitHub for Mac/Windows app and you should see that there's a change to commit (the hash for the sub-module will be different and needing to be committed). Commit and sync your changes. Alternatively, if you prefer command line, `cd` to the parent repository and run:

```bash
$ git commit -am 'Set sub-module version to x.x.x'
```

For related information on how to setup a sub-module, see here:

* [Q: I want to reference another repo from my repo ... How can I version control code inside of another repo?](https://github.com/registerguard/registerguard.github.com/wiki/Github-workflow-tips#q-i-want-to-reference-another-repo-from-my-repo--how-can-i-version-control-code-inside-of-another-repo)

### Update repo on live server (including sub-modules).

`ssh` to production/live/test server (whatever), `cd` to folder that houses your GitHub repository.

```bash
$ git pull --recurse-submodules && git submodule update
```

> `--[no-]recurse-submodules[=yes|on-demand|no]`
> This option controls if new commits of all populated submodules should be fetched too (see git-config(1) and gitmodules(5)). That might be necessary to get the data needed for merging submodule commits, a feature git learned in 1.7.3. **Notice that the result of a merge will not be checked out in the submodule, "git submodule update" has to be called afterwards to bring the work tree up to date with the merge result.**

* [Easy way to pull latest of all submodules](http://stackoverflow.com/questions/1030169/easy-way-pull-latest-of-all-submodules#answer-8084186)
* [Q: More useful commands?](https://github.com/registerguard/registerguard.github.com/wiki/Github-workflow-tips#q-more-useful-commands)


### Because this example is a Django app, we'll need to `collect static` and clean up leftover files.

`cd` to your Djanog project's root and run:

```bash
$ python manage.py collectstatic --dry-run

You have requested to collect static files at the destination
location as specified in your settings file.

This will overwrite existing files.
Are you sure you want to do this?

Type 'yes' to continue, or 'no' to cancel: yes
Pretending to copy '/foo/ad_manager/static/ad_manager/benjamins/js/ad_manager.js'
Pretending to copy '/foo/ad_manager/static/ad_manager/benjamins/js/onmediaquery.js'
Pretending to copy '/foo/ad_manager/static/ad_manager/benjamins/demo/demo.css'
Pretending to copy '/foo/ad_manager/static/ad_manager/benjamins/demo/index.html'
Pretending to copy '/foo/ad_manager/static/ad_manager/benjamins/demo/plugins/js/respond.src.js'
Pretending to copy '/foo/ad_manager/static/ad_manager/benjamins/demo/plugins/js/jquery.jsonp.js'
Pretending to copy '/foo/ad_manager/static/ad_manager/benjamins/demo/plugins/js/onmediaquery.js'
Pretending to copy '/foo/ad_manager/static/ad_manager/benjamins/demo/plugins/css/wiffle.css'
Pretending to copy '/foo/ad_manager/static/ad_manager/benjamins/demo/plugins/css/normalize.css'
Pretending to copy '/foo/ad_manager/static/ad_manager/benjamins/demo/plugins/css/onoff.css'
Pretending to copy '/foo/ad_manager/static/ad_manager/benjamins/css/ad_manager.css'
Pretending to copy '/foo/ad_manager/static/ad_manager/benjamins/css/onmediaquery.css'

12 static files copied to '/baz/static/' (81 unmodified).
```

Using `--dry-run` option will test the command without actually moving any files.

If everything looks good, go ahead and run the command without the `--dry-run` option.

That's it!