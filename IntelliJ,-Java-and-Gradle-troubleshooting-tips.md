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


