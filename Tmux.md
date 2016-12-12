### List sessions

    tmux ls || ctrl+b -> s

### New session

    tmux new -s session_name

### Attach an existing session

    tmux a -t session-name

### Detach 

    tmux detach || ctrl+b -> d

### Kill session

    tmux kill-session -t session-name