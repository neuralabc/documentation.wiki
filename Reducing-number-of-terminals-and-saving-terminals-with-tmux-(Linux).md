Note: tmux is installed on the server and all lab machines by default

## tmux allows many sessions, each of which can have many windows, and run in the background (allows to save a session)

### Install
sudo apt install tmux

### General commands
```tmux new```     ->   starts new session

```tmux list-sessions```

```tmux kill-session -t <num_of_sess>```      

```tmux kill-server```  -> kill all sessions

```tmux attach -t <num_of_sess>```

### shortcuts for other commands (all these start with ```Ctrl-b```, release)
c -> new window

p -> previous window    n -> next

d -> disconnect