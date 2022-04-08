**See also:** [[macOS Java Android dev setup (Android Studio, Intellij Community Edition, etc.)]]

## Method Separators

> In Preferences > Editor > General > Appearance, check the Show method separators box.
>
> Change the separator color: See Preferences > Editor > Color Scheme > General > Code > Method separator color > Foreground
>
> – [Draw lines between methods in code editor of IntelliJ](https://stackoverflow.com/a/52013182/922323)

## File Colors

**Auto-generated files:**

![](https://user-images.githubusercontent.com/218624/78819067-7b577b80-798a-11ea-9363-1ed394a5c031.png)

<kbd>Preferences</kbd> > <kbd>Appearance & Behavior</kbd> > <kbd>File Colors</kbd>

**Ignored by VCS (e.g. `.gitignore` excluded files):**

![](https://user-images.githubusercontent.com/218624/78814980-6d066100-7984-11ea-85b3-a8b8651b065e.png)

**Test directory and files:**

![](https://user-images.githubusercontent.com/218624/78816875-2bc38080-7987-11ea-972d-85a3f3dceb2d.png)

## JetBrains Toolbox App

I recommend using the [JetBrians Toolbox App](https://www.jetbrains.com/toolbox-app/) to manage your JetBrains apps (like IntelliJ IDEA).

If not already using, you have to uninstall your existing version, and then install the toolbox. From there, you can choose JetBrains apps to install.

There’s also a project management tab, which makes it easy to open and switch between projects.

## Tips

F4 contextual über jump to source (found under View menu)

CTRL + H for class hierarchy

COMMAND + SHIFT + A (search for hierarchy)

COMMAND + OPTION + arrow keys (square brackets may work too) to jump back and forth

Hold OPTION to insert cursor in multiple spots

When auto completing, hit TAB rather than ENTER (tab will replace rather than add)

OPTION + ENTER for contextual options based selected context

### Visual guides

<kbd>Preferences</kbd> + <kbd>Code Style</kbd> + <kbd>General</kbd> > <kbd>Visual Guides</kbd>

I use the value `36,72,144`, which is based on Python’s PEP 8 style guide’s “[Maximum Line Length](https://www.python.org/dev/peps/pep-0008/#maximum-line-length)”

### Recent Files

<kbd>CMD</kbd> + <kbd>E</kbd>

### Move forwards or backwards through caret history

<kbd>CMD</kbd> + <kbd>OPTION</kbd> + <kbd>LEFT</kbd> or <kbd>RIGHT</kbd>

### Move caret to top or bottom of open file

You’ll have to remove the default <kbd>CMD</kbd> + <kbd>UP</kbd> and <kbd>CMD</kbd> + <kbd>DOWN</kbd> shortcuts.

**See:** [Odd command + up arrow hotkey change](https://intellij-support.jetbrains.com/hc/en-us/community/posts/206608139-Odd-command-up-arrow-hotkey-change)

### Wrap selection in tag

![](https://user-images.githubusercontent.com/218624/105030427-a0dcdf80-5a08-11eb-994e-a95c8eda7c54.png)

Note that by changing this mapped key, it will remove the existing (annoying) map of minimizing window to dock.

Make your selection and then: <kbd>CMD</kbd> + <kbd>M</kbd>

### Searching for things

**Specifically, files:**

<kbd>SHIFT</kbd> + <kbd>CMD</kbd> + <kbd>O</kbd>

**Files and folders:**

Hit <kbd>SHIFT</kbd> twice and search for file or folder by typing its name.

### Find and replace

**Find:**

<kbd>SHIFT</kbd> + <kbd>CMD</kbd> + <kbd>F</kbd>

**Find and replace:**

<kbd>SHIFT</kbd> + <kbd>CMD</kbd> + <kbd>R</kbd>

### Navigating to Action menu

This is like Atom or VS Code’s “Command Palette”:

<kbd>CMD</kbd> + <kbd>SHIFT</kbd> + <kbd>A</kbd>

**Bonus!** If you’re on a Mac, disable these system shortcuts:

![](https://user-images.githubusercontent.com/218624/73020634-e4dbdb00-3dda-11ea-9b76-725d09cac01c.png)

### Killing test server process

If your Jetty/other server doesn’t shut down properly, and you run into conflicting ports, then run `lsof -i:<port number>`; once process is found, use `kill -9 <process id>`

### Contextual options

Option + Enter for contextual options based selected context

### Multi-select (like Atom/Sublime)

<kbd>CTRL</kbd> + <kbd>G</kbd> or <kbd>CTRL</kbd> + <kbd>CMD</kbd> + <kbd>G</kbd> to multi-select

### Jump to definition

Hold down <kbd>COMMAND</kbd> to make whatever you’re hovering over clickable (if it’s a class, you can click to jump to that definition).

### Copy smart

Copy class smartly using contextual menu and it will refactor the copied code contextually

### Quickly navigate forwards and backwards

<kbd>OPTION</kbd> + <kbd>COMMAND</kbd> + <kbd>LEFT ARROW</kbd> OR <kbd>RIGHT ARROW</kbd>

## General UI setup

### zsh shell

![](https://user-images.githubusercontent.com/218624/69764483-4823f680-1125-11ea-8265-d9d61b8d760c.png)

If zsh has been installed via Homebrew: `/usr/local/bin/zsh`

### Whitespace

If you don’t have an `.editorconfig` setup (see below) you might want to adjust these whitespace display/settings:

![](https://user-images.githubusercontent.com/218624/68432587-9454ca00-0169-11ea-9d44-b62ff2aa9968.png)

![](https://user-images.githubusercontent.com/218624/68432690-cc5c0d00-0169-11ea-9244-baf7f0dcef65.png)

### Autoscroll from source

When you open a file, reveal it in the sidebar too.

![](https://user-images.githubusercontent.com/218624/68422602-5ea5e600-0155-11ea-85d1-bd4823cac835.png)

Alternatively, you can use: <kbd>Navigate</kbd> `>` <kbd>Select in...</kbd> `>` <kbd>Project View</kbd>

### Sync settings to your JetBrains account

Enable this option via the <kbd>File</kbd> menu; login using your JetBrains account.

![](https://user-images.githubusercontent.com/218624/68421603-6ebcc600-0153-11ea-8b1d-1dcd36a14b75.png)

Note that you will have to select this option to login, and then select it again to enable it.

### Better/larger editor font

Install [Fira Code](https://github.com/tonsky/FiraCode) on your system.

- <kbd>IDE Settings</kbd> `>` <kbd>Editor</kbd> `>` <kbd>Font</kbd>

![](https://user-images.githubusercontent.com/218624/68420986-4da7a580-0152-11ea-9edb-a33f681a03aa.png)

### Wrap selection in parens/curly braces/etc.

- <kbd>IDE Settings</kbd> `>` <kbd>Editor</kbd> `>` <kbd>General</kbd> `>` <kbd>Smart Keys</kbd> `>` <kbd>Surround selection on typing quote or brace</kbd>

![](https://user-images.githubusercontent.com/218624/53663573-f2b0cc80-3c1a-11e9-9736-f466778375f8.png)

### Gradle tool window

<kbd>View</kbd> -> <kbd>Tool Windows</kbd> -> <kbd>Gradle</kbd>

![](https://user-images.githubusercontent.com/218624/50188578-f0ef9200-02d6-11e9-80ef-ce3f48ca3b59.png)

**Note:** Click the refresh icon in this tool window if you get a message like:

> Warning: Unable to make the module: ap-site.main, related gradle configuration was not found. Please, re-import the Gradle project and try again.

### [EditorConfig](http://editorconfig.org/)

This should be enabled by default:

![](https://user-images.githubusercontent.com/218624/47929212-99f83f80-de85-11e8-87cf-a1a1bfefa9f4.png)

Put a file named `.editorconfig` at the root of your project:

```
# This file is for unifying the coding style for different editors and IDEs.
# EditorConfig is AweSome: http://editorconfig.org/

root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_size = 4
indent_style = space
```

Here’s a more complex example: [@mhulse / gh-boiler / `.editorconfig`](https://github.com/mhulse/gh-boiler/blob/e16d3e0b2c65a20fc8e102b9519e28949ddc18a9/.editorconfig)

### Comments that obey indentation

<kbd>File</kbd> > <kbd>Settings</kbd> > <kbd>Editor</kbd> > <kbd>Code Style</kbd> > <kbd>Java</kbd> > <kbd>Code Generation</kbd>

![](https://user-images.githubusercontent.com/218624/47929546-95805680-de86-11e8-80db-b192609b6dd1.png)

### Show Toolbar

If not done so already, go to `View` menu and choose `Toolbar`

## Example Gradle “Import Project”

### “Import Project” vs. “Open”

> When you use “Import Project”, you are presented with a series of dialogs to set various options (for both Gradle and the project). Using “Open”, you do not get those dialogs as IDEA will use defaults (of which, you can manually change later).

**I now prefer using an `Application` configuration vs. `Gradle` as it’s way faster! See [“Application” vs. “Gradle” configurations](#application-vs-gradle-configurations) for more info.**

1. From the *Welcome* window, choose “Import Project”.
1. In the Finder window, navigate to your project’s root and click “Open”.
1. From the “Import Project” window, choose “Import project from external model” and choose *Gradle* ([see docs](https://www.jetbrains.com/help/idea/import-from-gradle-page-1.html)).

    ![](https://user-images.githubusercontent.com/218624/45113328-f0a00200-b0fe-11e8-9f3c-b7ce64f22166.png)

1. Choose “Use gradle 'wrapper' task configuration”

    ![](https://user-images.githubusercontent.com/218624/45113362-06152c00-b0ff-11e8-8019-ce34d252f149.png)

    > You can also specify how to group modules in your project. For example, if you want to sort out your modules and group them by their qualified names, use the using qualified names option. In this case when module groups are generated using Gradle group, the prefixes in module names are also accounted for.  
    > (See: [Creating a new Gradle project](https://www.jetbrains.com/help/idea/gradle.html#project_create_gradle))
    >
    > IntelliJ IDEA allows you to logically group modules. If you have a large project with multiple modules, grouping will make it easier to navigate through your project.  
    > (See: [Group modules](https://www.jetbrains.com/help/idea/creating-and-managing-modules.html#grouping-modules))

Next, IDEA will process your new project and open the IDE window.

## Setting up configurations

### “Application” vs. “Gradle” configurations

> **Q:** [What’s the difference between IntelliJ IDEA “Application” or “Gradle” configurations?](https://intellij-support.jetbrains.com/hc/en-us/community/posts/360000816420-Java-Spark-project-Configuration-Application-or-Gradle-)
> 
> **A:** IntelliJ IDEA can either build and run the project itself or delegate these actions to Gradle. In some cases the project will build and run properly only with the delegation (in case of some complex configuration of your build scripts that IntelliJ IDEA doesn't understand and cannot convert to its internal build and run actions). So, it's up to you which way to use.
> 
> [Gradle Goodness: Delegate Build And Run Actions To Gradle In IntelliJ IDEA](http://mrhaki.blogspot.com/2016/11/gradle-goodness-delegate-build-and-run.html)

### Setting up a configuration

1. Click “Add Configuration”

    ![](https://user-images.githubusercontent.com/218624/45113479-51c7d580-b0ff-11e8-8ebe-c6e7299ca924.png)

#### “Application” configuration (preferred … It’s faster!)

1. From the “Run/Debug Configurations” window, click the “Add New Configuration” plus icon in the top left of window; choose “Application”:

    ![](https://user-images.githubusercontent.com/218624/47928784-6f59b700-de84-11e8-8f26-40b36ddd8ef6.png)

1. Fill out the configuration like so:

    ![](https://user-images.githubusercontent.com/218624/49404772-450a4c00-f705-11e8-8ed1-824c9e877c45.png)

    **Note:** Make sure your Gradle `clean` task is ran before the `build`!

    **In older versions of IntelliJ,** Make sure to [click “Single instance only”](https://stackoverflow.com/a/34342178/922323) (looks like this is now the default in newer versions of IntelliJ):

    ![](https://user-images.githubusercontent.com/218624/45119856-66ad6480-b111-11e8-8c82-f96ca80a78c8.png)

    Click “Share” too, if you want to include this config via git:

    ![](https://user-images.githubusercontent.com/218624/48578832-8f02cd80-e8cf-11e8-8303-dfcdbda23ed0.png)

    > The best way to share IntelliJ Run/Debug configurations between projects is to use the “Share” checkmark. The share check-mark pulls the setting out of your `workspace.xml` and instead puts it in the directory `.idea\runConfigurations`. This is designed so you can share the setting with others. You could copy this file and put it in the same location in all your idea projects.

1. Click “Apply” and “OK”.

1. Now you can run the project using the green “debug” or “run” icons:

    ![](https://user-images.githubusercontent.com/218624/47928959-f313a380-de84-11e8-85e0-58855fcf930c.png)

#### “Gradle” configuration

1. From the “Run/Debug Configurations” window, click the “Add New Configuration” plus icon in the top left of window; choose “Gradle”:

    ![](https://user-images.githubusercontent.com/218624/45113556-8f2c6300-b0ff-11e8-8902-13f91597a246.png)

1. Fill out the configuration like so:

    ![](https://user-images.githubusercontent.com/218624/45113668-d3b7fe80-b0ff-11e8-9005-e11ebc19bcea.png)

    Make sure to [click “Single instance only”](https://stackoverflow.com/a/34342178/922323):

    ![](https://user-images.githubusercontent.com/218624/45119856-66ad6480-b111-11e8-8c82-f96ca80a78c8.png)

    Click “Share” too, if you want to include this config via git:

    ![](https://user-images.githubusercontent.com/218624/48578832-8f02cd80-e8cf-11e8-8303-dfcdbda23ed0.png)

1. Click “Apply” and “OK”.

1. Now you can run the project using the green “debug” or “run” icons:

    ![](https://user-images.githubusercontent.com/218624/45113784-22fe2f00-b100-11e8-8337-f47a2deb40a3.png)
