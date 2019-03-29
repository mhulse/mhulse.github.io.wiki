## Install the toolbox!

- [Toolbox App: A control panel for your tools and projects](https://www.jetbrains.com/toolbox/app/)

Use this to install any JetBrains app; have it uninstall your old/manually-installed JetBrain apps.

You can use this to launch projects and set some prefs, like:

![](https://user-images.githubusercontent.com/218624/55262087-f8093300-5229-11e9-8965-32173a750aa5.png)

## Syncing settings

There are a couple of ways to do this:

1. [IDE Settings Sync](https://www.jetbrains.com/help/webstorm/sharing-your-ide-settings.html#IDE_settings_sync) (my choice, as this syncs more than the following …)
1. [Settings Repository](https://www.jetbrains.com/help/webstorm/sharing-your-ide-settings.html#settings-repository)

## Theme

- [MATERIAL THEME UI PLUGIN](https://www.material-theme.com/)

Material Oceanic, with contrast mode enabled.

This theme uses [FiraCode font](https://github.com/tonsky/FiraCode) … Be sure to [enable ligatures](https://github.com/tonsky/FiraCode/wiki/Intellij-products-instructions).

I upped the font size to `18` and line height to `1.2` (<kbd>Preferences</kbd> > <kbd>Editor</kbd> > <kbd>Font</kbd>)

## Optimizations and tweaks

### Speed things up

Navigate to <kbd>Help</kbd> > <kbd>Edit Custom Properties…</kbd> and add: `editor.zero.latency.typing=true`

Navigate to <kbd>Help</kbd> > <kbd>Edit Custom VM Options…</kbd> and modify the `-Xmx` setting to be `3000m` (this bumps the max heap size to 3 gigabytes).

### Show hidden (dot)files

<kbd>Preferences</kbd> > <kbd>Editor</kbd> > <kbd>File Types</kbd>, and change “Ignore files and folders” from:

```text
*.hprof;*.pyc;*.pyo;*.rbc;*.yarb;*~;.DS_Store;.git;.hg;.svn;CVS;__pycache__;_svn;vssver.scc;vssver2.scc;
```

… to:

```text
.DS_Store;
```

## Useful keyboard shortcuts

Print the [key map](https://resources.jetbrains.com/storage/products/webstorm/docs/WebStorm_ReferenceCard.pdf).

### Safe refactorings

To rename a variable or extract a function and see the available refactorings on a symbol: <kbd>Ctrl</kbd> + <kbd>T</kbd>

### Live templates and Emmet

Type an abbreviation, e.g. `iter`  in JavaScript or `img`  in HTML, and hit <kbd>TAB</kbd> to expand it into a code snippet.

### Search Everywhere

Navigate to files, classes, symbols and even settings with: <kbd>Shift</kbd> + <kbd>Shift</kbd>

### Preview the usages of a symbol

<kbd>ALT</kbd> + <kbd>CMD</kbd> + <kbd>F7</kbd>

### Atom-like command palette

<kbd>CMD</kbd> + <kbd>SHIFT</kbd> + <kbd>A</kbd>

### Navigate to definition

<kbd>CTRL</kbd> + <kbd>CLICK</bd>

### Quick fixes

<kbd>OPTION</kbd> + <kbd>ENTER</kbd> to see the available quick-fixes.

## My after-market installed plugins

To get the following list, navigate to <kbd>Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Installed</kbd>, select all using <kbd>CMD</kbd> + <kbd>A</kbd> and copy using <kbd>CMD</kbd> + <kbd>C</kbd>:

```text
BashSupport (1.7.4)
CodeGlance (1.5.4)
Material Theme UI (3.5.0.1)
Nyan Progress Bar (1.12)
PostCSS support (183.3795.1)
QuickJump (4.3)
Rainbow Brackets (5.16)
String Manipulation (6.1.143.000.0)
```

## Links

- [Getting Started with WebStorm](http://go.jetbrains.com/R00OmDRV5M001056QQD6RQ0)
