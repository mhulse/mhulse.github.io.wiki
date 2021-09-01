## Conf

The tips in this document revolve around the mods made to tmux via the `.tmux.conf` found here:

https://github.com/nqthqn/dotfiles

## Commands

[![](https://user-images.githubusercontent.com/218624/82140670-4e964f80-97e5-11ea-8adb-1f0165651945.jpg)](https://user-images.githubusercontent.com/218624/82140670-4e964f80-97e5-11ea-8adb-1f0165651945.jpg)

```
tmux ls — list sessions
tmux a -t <name-or-id-target-session> — attach to a running session
mod : kill-session -t <name-or-id-target-session> - deletes session
mod d - exit/detach from current tmux session (tmux detach also works)
mod T - rename session
mod ( - previous session
mod ) - next session
mod c - new window
mod > - switch to next window
mod < - switch to previous window
mod w - list windows
mod f - find window
mod t - rename window
mod v — split vertial (new pane)
mod h - split horiz. (new pane)
mod x - kill pane
mod z - zoom in/out pane
mod q - show pane numbers
mod ? - list shortcuts
mod r - reload config
```

## Split window into 3 stacked panes left, and one large on right

```
prefix + Ctrl-(dash)
prefix + Ctrl-(dash)
prefix + Ctrl-(dash)
tmux select-layout even-vertical 
prefix + Shift-(colon) splitw -fh
```

See: [Super Guide to the split-window tmux Subcommand (and Beyond)](https://gist.github.com/sdondley/b01cc5bb1169c8c83401e438a652b84e#creating-a-new-pane-on-the-left-right-top-or-bottom-of-a-window-with--f--b-and--h-options)

## Resurrect

https://github.com/tmux-plugins/tpm
https://github.com/tmux-plugins/tmux-resurrect

```
prefix + Ctrl-s - save
prefix + Ctrl-r - restore
```

More coming ...

## iTerm + tmux tips

- [With tmux on OSX, how can I make command+k clear more gracefully?](https://superuser.com/a/1036168/201992)

## Links

- https://gist.github.com/MohamedAlaa/2961058