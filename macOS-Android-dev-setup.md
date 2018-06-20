## Java bits:

- [[Java-sdkman-maven-gradle-(and-spring-boot)]]

## Use Homebrew to install Android dev tools:

```bash
$ brew cask install android-sdk
$ brew cask install android-ndk
```

Update your environment variables:

```bash
export ANDROID_NDK_HOME=/usr/local/share/android-ndk
export ANDROID_SDK_ROOT=/usr/local/share/android-sdk
```

Install all of the Android SDK components:

```bash
$ sdkmanager --update
Warning: File /Users/mhulse/.android/repositories.cfg could not be loaded.
[=======================================] 100% Computing updates...
```

**Note:** I think you can ignore the warning.

Occasionally run:

```bash
$ brew update
$ sdkmanager --update
```

Lastly, install Eclipse, IntelliJ, Android Studio, or your other favorite IDE.

## Links

- [Easily setup an Android development environment on a Mac](https://gist.github.com/patrickhammond/4ddbe49a67e5eb1b9c03)


