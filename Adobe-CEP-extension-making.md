### Debugging Unsigned Extensions

For dev, run:

```bash
defaults write com.adobe.CSXS.6 PlayerDebugMode 1
```

Logs:

```bash
/Users/USERNAME/Library/Logs/CSXS
```

To make sure you’re logging everything, do:

```bash
defaults write com.adobe.CSXS.6 LogLevel 6
```

Put extensions here:

```bash
/Library/Application Support/Adobe/CEP/extensions
# Per-user extension folder:
~/Library/Application Support/Adobe/CEP/extensions
```

Start Illustrator and load the extension via the <kbd>Window</kbd> `>` <kbd>Extensions</kbd> menu.

Once the extension has been successfully loaded, and you have a `.debug` file setup, go here:

* <http://localhost:8010/>

