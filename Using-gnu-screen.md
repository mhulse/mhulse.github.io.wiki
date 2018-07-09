## Quick tutorial

```bash
# Detach -- if inside a screen session, it will leave the session open but return you to your previous terminal window
$ screen -d
# Reattach:
$ screen -r
There are several suitable screens on:
        32272.pts-0.server1      (Detached)
        16363.pts-1.server1      (Detached)
# If multiple, it will list the PID of the session, use that with -r to reattach to that specific session:
$ screen -r 16363
```

## Navigation

- Next screen window:  
<kbd><kbd>control</kbd> + <kbd>a</kbd> + <kbd>n</kbd></kbd>
- Previous screen window:  
<kbd><kbd>control</kbd> + <kbd>a</kbd> + <kbd>p</kbd></kbd>
- Clone (add a new one):  
<kbd><kbd>control</kbd> + <kbd>a</kbd> + <kbd>c</kbd></kbd>
- Detach:  
<kbd><kbd>control</kbd> + <kbd>a</kbd> + <kbd>c</kbd></kbd>
- Close the current window:  
`$ exit` (if in the last remaining window it terminates the screen session)

## Example

Java app running on server:

1. Using commands above, find screen session you want to access  
**Note:** Screens are connected to users, so you might need to `sudo su <username>`
1. If app is running, quit it using <kbd><kbd>control</kbd> + <kbd>C</kbd></kbd>
1. Assuming there’s changes you want from version control: `$ git pull`
1. Restart the app: `$ gradle run`
1. Detach screen (see commands above)
1. `$ exit` (or close your terminal window)

## Links

- [Using Screen on Mac OS X](http://www.kinnetica.com/2011/05/29/using-screen-on-mac-os-x/)