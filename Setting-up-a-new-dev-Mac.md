### xCode

Make sure [xCode](https://developer.apple.com/xcode/) is installed; if not, install it.

Once installed, open xCode's prefs and install anything seen here:

![xcode-prefs](https://cloud.githubusercontent.com/assets/218624/5909131/87c164be-a562-11e4-87f6-b3c3bdf49b3e.png)

It can't hurt to check the "Check for and install updates automatically" checkbox. :+1:

### Dot files …

Now's a good time to setup your command line bits. [Here's mine](https://github.com/mhulse/dotfizzles). Installing now …

### IDE

I currently prefer ST3. Installing now!

Here's my personal [ST3 installation and setup instructions](https://github.com/mhulse/mhulse.github.io/wiki/ST3:-Setup).

### Homebrew

Install Homebrew like so:

```bash
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Most up-to-date instructions can be found on the Homebrew landing page.

Once installed, immediately run:

```bash
$ brew update
$ brew upgrade
$ brew doctor
```

Fix any issue that may arise. Follow the on-screen instructions.

### Restart and agreements

At this point, now that xCode and Homebrew are installed, restart your machines and open xCode; agree to anything it asks.

Run `$ brew doctor` again.