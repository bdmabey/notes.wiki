TMUX Basics:

* TMUX operates with a series of keybindings. To access most the "prefix" combo is first inputted. The combo by default is: `Ctrl+b`.
* Commands can be abbreviated. For example, `attach` can become `a`.
* TMUX can be configured permanently by editing `$HOME/.tmux.conf`
* 

TMUX Keybinds (Assumes prefix pressed.):

* `d` - Detaches from the current session.
* `%` - Split horizontally
* `"` - Split Vertically
* `<Arrow Keys>` - Moves between panes
* `X` - Closes pane.
* `c` - create a new window.
* `N | P` - Moves to next|previous window.
* `0...9` - switches to window number.
* `:` - Enter tmux command line.
* `?` - view keybinginds.
* `W` - Open a panel to navigate windows across multiple sessions.

TMUX commands:

* `ls` - lists current sessions
* `attach -t <target>` - Attaches to the target session. 