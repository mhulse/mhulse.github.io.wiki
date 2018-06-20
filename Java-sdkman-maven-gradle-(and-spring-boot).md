This works in a macOS environment:

```bash
$ curl -s "https://get.sdkman.io" | bash
$ source ~/.sdkman/bin/sdkman-init.sh
$ sdk install java 8.0.171-oracle
$ sdk install gradle
$ sdk install maven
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