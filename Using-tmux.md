# Using tmux for terminal window/shell management

`tmux` or the terminal multiplexer is a commandline tool (similar to `screen`) that allows you to manage multiple terminal sessions on your workstation. In essence, you do not have to worry about closing terminal while having a script running in a `tmux` session, as they persist unless you kill the session yourself.

This is very helpful when you need to run scripts on a remote workstation (like ours) with no job scheduling mechanism like SLURM.

## Creating a `tmux` session

You can start a new `tmux` session by running `tmux new -s session_name`

This will open a session (as shown in the image below)

<img width="721" alt="Screenshot 2025-07-08 at 8 55 45 PM" src="https://github.com/user-attachments/assets/14b60831-377a-4bb3-a569-3fc3fef292b1" />

Here, [test] is the name of my session and `bash` is the name of my window within the `tmux` session. The hierarchy of a `tmux` session is shown in the image below. Starting `tmux` opens a session, which can be split into panes of the same session window (for example one window for viewing files and the other running some script). You can open multiple `tmux` sessions -- commands to navigate between them will be in command cheatsheet at the end.

![tmuxnesting](https://github.com/user-attachments/assets/2fe3eca3-d40c-461e-bd61-a3071c508538)

**Sessions**: The entity that gets launched when you start tmux -- I would recommend opening a session for a distinct project/task

**Windows**: Subdivisions within a session that you can cycle through (think of it as different browser windows)

**Panes**: You can split a single window into different panes (think of it as tabs in a single window). For example: opening a window for running a script, and splitting it into two panes, one that runs and tracks the code and the other for general file browsing.

In the image below, `trial` and `trial2` are two separate windows, and you can see that I split the window `trial2` (currently indicated by `*`) vertically where I can run code side by side on the same `tmux` session window.

<img width="963" alt="Screenshot 2025-07-08 at 10 02 55 PM" src="https://github.com/user-attachments/assets/b0afc229-cd2d-4716-809c-c1936477f372" />

## Basic Commands

Here are some of the most important commands:

* `tmux new -s session_name` : create a new `tmux` session
* `tmux a -t session_name` : attaches to an existing session
* `tmux a -t MY_SESSION -d` : attaches to existing session and resizes the window appropriately by detaching other instances of the session
* `exit` : end the `tmux` session when you're in it
* `tmux kill-session -t session_name` : kill any particular `tmux` session
    
While inside a tmux session, you control your environment using the control command `ctrl` + `b`. To send a command to tmux while attached to a session, type the control command, followed by one of the following:

* `c` : create a new window in this session
* `,` : rename the current window
* `n/p` : navigate to next/previous window
* `s` : navigate to a different session
* `$` : rename the current session
* `%` : split the window vertically
* `"` : split the window horizontally
* `d` : detach from the current session

(for example, to detach from the session, which means just closing/minimizing the session window, type `ctrl` + `b` and then `d`)
