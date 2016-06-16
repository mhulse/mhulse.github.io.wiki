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

> The `manifest.xml` file is required for every extension

Size is mandatory; max size and min size are optional.

