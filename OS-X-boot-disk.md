### Making boot disk:

1. Visit and follow: http://www.macworld.com/article/2055589/how-to-format-a-startup-drive-for-a-mac.html (apply steps to at least 8GB thumb drive).
1. Follow steps here: http://www.macworld.com/article/2056561/how-to-make-a-bootable-mavericks-install-drive.html (basically, have "Untitled" drive mounted and run: `sudo /Applications/Install\ OS\ X\ Mavericks.app/Contents/Resources/createinstallmedia --volume /Volumes/Untitled --applicationpath /Applications/Install\ OS\ X\ Mavericks.app --nointeraction`

### Fresh install:

While the boot disk would work for a fresh install, it's probably best to:

1. Make a backup of OS using something like Carbon Copy Cloner or SuperDuper.
1. Make sure you have the latest OS version installed; I've read it's best to do a dirty install of the latest OS (say, Mavericks) … Download that directly from app store and re-install. The goal would be to make sure the recovery partition has the latest OS bits needed for a clean fresh install of the OS.
1. Next, boot into recovery mode (hold down option key during restart).
1. Go to Disk Utility and wipe main drive (Extended/Journaled).
1. Go back to recovery mode main screen and install OSX fresh.
1. Done.