Default Bash on OS X is:

```bash
$ which bash
/bin/bash
```

Good to know, in case you need to revert.

```bash
# Install Bash 4 using homebrew:
$ brew install bash

# Add the new shell to the list of legit shells:
$ sudo bash -c "echo /usr/local/bin/bash >> /private/etc/shells"

# Alternatively, open /etc/shells and add it manually:
#$ atom /etc/shells
#$ subl /etc/shells

# Change the shell for the user:
$ chsh -s /usr/local/bin/bash

# Restart your terminal (new window works too), or just restart your computer.

# Check for Bash 4 and /usr/local/bin/bash...
$ echo $BASH && echo $BASH_VERSION
```

Next steps:

```bash
# Now that you’re setup, put this somewhere in your dotfiles to turn on recursive globbing:
shopt -s globstar

# … and, source your dotfiles...
$ source path/to/dotfiles
```

Now you can double glob your way into distant directories:

```bash
cd some/uportal/project/root
cd **/skins
```

### Links:

* [Install Bash version 4 on MacOS X](https://gist.github.com/samnang/1759336)
* [Bash 4 - a rough overview](http://wiki.bash-hackers.org/bash4)
* [Bash changes](http://wiki.bash-hackers.org/scripting/bashchanges)