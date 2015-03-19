### Update:

I now prefer to use Tomcat from the source.

### OR, you can skip the below instructions and use …

… [Bitnami Tomcat Installers](https://bitnami.com/stack/tomcat/installer)!

Why? Because once you install Homebrew's version of Tomcat, you have to edit Brew-installed Tomcat files … I don't like the thought of touching Brew's packages directly, so I don't think using Brew to run Tomcat is the best option.

---

Assuming that Homebrew is already installed/setup.

Run daily boilerplate commands:

```bash
$ brew update
$ brew upgrade
$ brew doctor
```

Next, install Tomcat:

```bash
$ brew install tomcat
```

Reload your profile:

```bash
$ source ~/bash_profile
```

Start or stop Tomcat:

```bash
$ catalina start
$ catalina stop
```

If you don't get any error messages, visit <http://localhost:8080> and you should be good to go.

If you see:

> Unable to find any JVMs matching version "(null)".
No Java runtime present, try --request to install.
Neither the JAVA_HOME nor the JRE_HOME environment variable is defined
At least one of these environment variable is needed to run this program

… then run:

```bash
$ java -version
No Java runtime present, requesting install.
```

Don't click anything. Based on [Apple's instructions](http://support.apple.com/en-us/HT204036), they suggest you visit:

<https://www.java.com/en/>

… and download/install Java. I only point this out because the `$ java -version` command takes you to a different URL; I'm sure they are the same, but I'll follow Apple's URLs just because I'll know who to blame if shit hits the fan. :wink:

Add this to your `.bash_profile`:

 ```bash
export JAVA_HOME='/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home'
```

Reload your profile (or, restart computer):

 ```bash
$ source ~/.bash_profile
```

Now, if you reload your shell and run:

```bash
$ java -version
```

… you'll get the same message, but Tomcat should run now:

```bash
$ catalina start
```

View available commands:

```bash
$ catalina -h
```