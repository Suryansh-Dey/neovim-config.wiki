Here is a nice `~/.tmux.conf` to use with
```tmux
set -g base-index 1
setw -g pane-base-index 1
set -g renumber-windows on
set -g focus-events on

bind -n M-1 select-window -t 1
bind -n M-2 select-window -t 2
bind -n M-3 select-window -t 3
bind -n M-4 select-window -t 4
bind -n M-5 select-window -t 5
bind -n M-6 select-window -t 6
bind -n M-7 select-window -t 7
bind -n M-8 select-window -t 8
bind -n M-9 select-window -t 9
bind -n M-l last-window

bind -n M-Left select-pane -L
bind -n M-Right select-pane -R
bind -n M-Up select-pane -U
bind -n M-Down select-pane -D
bind -n M-t new-window -n "notes" "nvim ~/Notes/tmp.md"

# Vertical split with last-window
bind -n M-a join-pane -h -s :!
# PageUp to scroll up
bind -n PageUp copy-mode -u
bind c new-window -c "#{pane_current_path}"

# Format the status line
set -g status-bg black
set -g status-fg white
set -g status-right ""
set-window-option -g window-status-current-format "#[fg=green]#I.#(basename #{pane_current_path}) #W "
set-window-option -g window-status-format "#I.#(basename #{pane_current_path}) #W "
```