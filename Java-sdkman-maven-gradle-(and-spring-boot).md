This works in a macOS environment:

```bash
$ curl -s "https://get.sdkman.io" | bash
$ source ~/.sdkman/bin/sdkman-init.sh
# Check available java versions:
$ sdk list java
$ sdk install java 8.0.181-oracle
$ sdk install gradle
$ sdk install maven
```

You may need to add this to your profile:

```bash
# Java
# You may need to run:
# $ java --request
# and click “More Info…” to visit the Java Developer Kit download website.
export JRE_HOME=$(/usr/libexec/java_home)
export JAVA_HOME=$(/usr/libexec/java_home)
```

Optional, if you want to use spring-boot framework:

```
$ sdk install springboot
$ git clone git@bitbucket.org:ieq/some-spring-project.git
$ cd some-spring-project
$ mvn spring-boot:run
```

Some commands/tips:

```bash
# Display project deps:
$ mvn dependency:tree
# Create built package:
$ mv package
# Remove files generated at build-time in a project’s directory:
$ mvn clean package
# Versions:
$ java -version
$ gradle -v
$ mvn --version
$ spring --version
```

If you use Homebrew, you might want to run:

```bash
$ brew doctor && brew update && brew upgrade && brew cleanup && brew prune && brew doctor
```

If you use casks:

```bash
$ brew cask outdated | xargs brew cask reinstall
```