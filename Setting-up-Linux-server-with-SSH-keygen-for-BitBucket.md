## Create/setup the key on your server:

1. Login to server using SSH/terminal.
1. Depending on your setup, you may need to `$ su -` and enter the root user’s password (depending on the steps you take below, this will create files in that user’s home directory with root permissions).
1. List the contents of `.ssh` directory: `$ ls -a ~/.ssh` and check for an existing `id_rsa.pub`; use that default identity in BitBucket (skip to next heading) or …
1. At the command prompt, type: `$ ssh-keygen`.
1. Follow the on-screen instructions (on a production machine, a password should be entered for security purposes).
1. For comparison’s sake, list the contents of `.ssh` directory: `$ ls -a ~/.ssh`.
1. Check to see if `ssh-agent` is running: `$ ps -e  | grep [s]sh-agent`.
1. If not (above command returns nothing) then run: `ssh-agent /bin/bash`.
1. Add newly-created key to the `ssh-agent`: `$ ssh-add ~/.ssh/id_rsa`.
1. View list of keys the `ssh-agent` is managing: `$ ssh-add -l`.
1. Run `$ cat ~/.ssh/id_rsa.pub` and copy the output to your clipboard.

Reversing the above process is easy:

```bash
$ rm ~/.ssh/id_rsa*
# Remove a specific identity:
$ ssh-add -d ~/.ssh/id_rsa
# Remove all identities:
$ ssh-add -D
```

## Add key to BitBucket

1. On BitBucket, choose `avatar` > `Manage Account`.
1. Switch to the account you want to manage and click `SSH keys`; add a new key which should be named to match the server name (e.g., `dev.foodomain.com`).
1. Paste the key into the `Key` field and click `Add key`.

## Clone BitBucket repo

1. Go to your repo in BitBucket and copy the `SSH` URI (e.g., `git@bitbucket.org:user-name/repo-name.git`).
1. SSH to your server and navigate to the location you want to clone the repo to.
1. From the command line, run: `$ git clone git@bitbucket.org:user-name/repo-name.git`. **Note:** If you want to specify the folder name that the repo clones into, add that to the end of the command (e.g., `git clone git@bitbucket.org:user-name/repo-name.git target-folder-name`).

Done!

## Pulling updates

1. SSH to your server.
1. Navigate to your repo: `$ cd target-folder-name/`.
1. Run `$ git remote update && git status`.
1. If there are changes to pull, then run `$ git pull`.
1. Optionally re-run `$ git remote update && git status` to see if everything is clean.

### Links

* [Set up SSH for Git and Mercurial on Mac OSX/Linux](https://confluence.atlassian.com/pages/viewpage.action?pageId=270827678)

## Workflow notes

### Pushing and pulling

While not mandatory, it’s always best to think of version control as a one-way street. That is to say, make edits on your local machine, push to your DVCS server, and then pull to your dev/production machines.

While you can edit the dev or production machine’s repository, and push those changes back to your DVCS server, it more likely you’ll run into conflicts based on the experience of your team (and the number of people working on the project).

So, while it’s not breaking any rules, I always try to edit my project on my local development machine and go through the process of pushing to dev/production. It may take longer, but it will save you a bunch of potential headaches down the line.

### Branches

When making changes to your code, remember that it can’t hurt to create a `develop` (for example) branch. This would allow you to make changes without wiping the `master` branch. When you are ready, you can merge `develop` into `master`; this workflow is useful in that you are not disturbing a working `master` branch during your development process and it makes it easier to fix things if you need to revert.

Some workflows consider the `master` branch to be the release branch. From there, you work on development/feature branches and can merge when tests on development branches pass and the master code reviewer has approved the new changes.

For smaller projects, depending on the needs of the project, I typically just work on my main branch.

For large open source projects, branches are used to apply patches; it’s considered bad form to apply your patch to the designated `master`.

Merging and switching branches can be done easily via GitHub for Mac (my preference).

Creating and changing a branch via the command line:

```bash
$ git checkout -b iss53
```

More [info here](http://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging).