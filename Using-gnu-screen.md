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
- Close the current window:  
`$ exit` (if in the last remaining window it terminates the screen session)

## Links

- [Using Screen on Mac OS X](http://www.kinnetica.com/2011/05/29/using-screen-on-mac-os-x/)