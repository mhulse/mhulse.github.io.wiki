## General wonkiness

If something feels wonky in IntelliJ, do this:

1. Navigate to <kbd>File</kbd> > <kbd>Invalidate Caches / Restart…</kbd>
1. If this is a Gradle project, wait for the above to complete, then open the Gradle tab and click the “Reimport All Gradle Projects” button: ![image](https://user-images.githubusercontent.com/218624/78394743-0c041500-75a1-11ea-9303-e6829a6f1dc0.png)

## Unsupported class file major version XX

If you see:

> Unsupported class file major version 57

… or:

> BUG! exception in phase ‘semantic analysis’ in source unit ‘_BuildScript_’ Unsupported class file major version 57

1. Follow instructions above “[General Wonkiness](#general-wonkiness)”
1. Delete the `~/.gradle/caches` directory
1. Run `gradle clean` in your project
1. Open IntelliJ and start up your project

## Downgrading Java

If you see:

```
$ gradle clean
Starting a Gradle Daemon (subsequent builds will be faster)
e: /Users/mhulse/…/settings.gradle.kts:3:18: Unresolved reference: BuildConfig
FAILURE: Build failed with an exception.
* Where:
Settings file '/Users/mhulse/…/settings.gradle.kts' line: 3
* What went wrong:
Script compilation error:
  Line 3:               maven { setUrl(BuildConfig.badgrMavenRepoUrl) }
                           ^ Unresolved reference: BuildConfig
1 error
* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output. Run with --scan to get full insights.
* Get more help at https://help.gradle.org
```

Try downgrading to a lesser Java version:

1. Install a Java version manager, like sdkman: [[Java sdkman maven gradle (and spring boot)]]
1. Check your current Java version: `$ java -version`
1. Run `$ sdk list java` and then `$ sdk install java 12.0.2-open`
1. Open IntelliJ project and set SDK path: <kbd>File</kbd> > <kbd>Project Structure…</kbd> and remove existing SDK versions; add a new one by click the `+` button (`/Users/mhulse/.sdkman/candidates/java/12.0.2-open` is the path I used in this example):
 ![](https://user-images.githubusercontent.com/218624/78409952-f0f4cd80-75bf-11ea-9327-f525213c9dc1.png)
1. In the same window as the previous step, click on the <kbd>project</kbd> tab and “Project SDK” to `12`:
 ![](https://user-images.githubusercontent.com/218624/78410918-c6f0da80-75c2-11ea-887d-29c39851b1ea.png)

