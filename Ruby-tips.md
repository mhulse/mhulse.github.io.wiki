Below are notes from the perspective of a Ruby noobie; I can't guarantee anything below will work for you and/or your system.

---

### TL;DR:

Assuming everything Ruby is installed:

```bash
# Update rvm:
$ rvm get stable
# Update rvm Ruby:
$ rvm install ruby --latest && rvm use current
# Upgrade RubyGems:
$ gem update --system
# Update rvm gems:
$ gem update
```

---

Before doing anything, make sure XCODE is installed (download from App Store).

Next, run:

```bash
$ xcode-select --install
```

… this installs the XCODE "command line developer tools".

---

Check ruby version:

```bash
$ ruby -v
```

On OS X, use [Ruby Version Manager (RVM)](http://rvm.io/) to manage ruby gems.

> RVM is a command-line tool which allows you to easily install, manage, and work with multiple ruby environments from interpreters to sets of gems.

Installation instructions can be found [on it's site](https://rvm.io/), but here's a quick glimpse:

```bash
$ \curl -L https://get.rvm.io | bash -s stable --ignore-dotfiles
# --ignore-dotfiles = don't add anything to '*rc' / '*profile'.
# If you also need a fresh version of Ruby seperate from the 
# system version you can append --ruby 
# on to the end of this command.
```

Upgrade RVM:

```bash
$ rvm get stable
```

If you want the latest version of RVM (may not be stable):

```bash
$ rvm get master
```

Added the below to my `.bash_profile`:

```bash
# Add RVM to PATH for scripting:
export PATH=${PATH}:$HOME/.rvm/bin

if [[ -s $HOME/.rvm/scripts/rvm ]]; then
  source $HOME/.rvm/scripts/rvm;
fi
```

Test if everything is working:

```bash
type rvm | head -1
rvm is a function # This is what you want to see.
```

Install a fresh version of Ruby if RVM is installed but it uses your system Ruby

```
$ rvm install 2.1.2 #Insert the most recent version of Ruby (https://www.ruby-lang.org/en/downloads/)
```


Update to latest version of Ruby:

```bash
$ rvm install current && rvm use current
```

... this could also work:

```bash
$ # rvm upgrade 2.0.0
$ rvm upgrade 2 # Gets latest v2.
# Choose 'Y' for all the questions.
# If you wish to update your gems to the latest versions, you can do:
$ rvm all do gem update
# At some point after upgrading, you might need to do:
$ rvm alias create default ruby-2.1.1
```

* **Docs:** [Setting the default Ruby ](https://rvm.io/rubies/default)

```bash
# TL;DR:
$ rvm --default use 2.1.1
```

Check which version of Ruby you have installed:

```bash
$ ruby -v
ruby 1.9.3p194 (2012-04-20 revision 35410) [x86_64-darwin12.1.0]
$ rvm all do ruby -v
ruby 2.1.1p76 (2014-02-24 revision 45161) [x86_64-darwin13.0]
```

Upgrade RubyGems:

```bash
$ gem update --system
```

Update gems:

```bash
gem update
```

Brew:

```bash
$ brew update
$ brew doctor
```

Other useful commands:

```bash
$ which ruby
$ rvm list
$ rvm all do gem list
```

If you ever see an error message like:

```bash
Error fetching https://rubygems.org/:
	SSL_connect returned=1 errno=0 state=SSLv3 read server certificate B: certificate verify failed (https://s3.amazonaws.com/production.s3.rubygems.org/specs.4.8.gz)
```

This should help (you'll need to enter your password at prompt):

```bash
$ rvm osx-ssl-certs update all
```

Now that `rvm` has been installed, you can [install `gem`s like normal](http://stackoverflow.com/a/5758519/922323):

```bash
$ gem install rails #, etc ...
```

**Note:** Don't forget to source your `.bashrc` or restart terminal after upgrading.

### Links

* [How do I install Ruby gems when using RVM?](http://stackoverflow.com/questions/5758276/how-do-i-install-ruby-gems-when-using-rvm)
* [Upgrading to Ruby 2.0 on Mountain Lion](http://architects.dzone.com/articles/upgrading-ruby-20-mountain)
* [How to update Ruby to 1.9.x on Mac?](http://stackoverflow.com/a/14182172/922323)
* [Installing Ruby 2.0.0 with RVM and Homebrew on Mac OS X 10.8 Mountain Lion](http://www.interworks.com/blogs/ckaukis/2013/03/05/installing-ruby-200-rvm-and-homebrew-mac-os-x-108-mountain-lion)
* [Homebrew + RVM > Awesome](http://portertech.ca/2010/03/26/homebrew--rvm--awesome/)
* [Upgrading to ruby 1.9.3](http://www.johnvarghese.com/upgrading-to-ruby-1-9-3/)
