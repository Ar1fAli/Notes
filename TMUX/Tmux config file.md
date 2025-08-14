```
# --- Prefix key (use Ctrl+a like GNU screen) ---
unbind C-b
set-option -g prefix C-a
bind C-a send-prefix

# --- Mouse support (click to select panes, scroll, resize) ---
set -g mouse on

# --- Terminal / color support ---
set -g default-terminal "tmux-256color"

# --- Status bar styling ---
set -g status-bg colour235
set -g status-fg white
set -g status-interval 5
set -g status-left-length 40
set -g status-right-length 90
set -g status-left '#[fg=green]#H'
set -g status-right '#[fg=yellow]%Y-%m-%d #[fg=cyan]%H:%M #[fg=magenta]#(whoami)'

# --- Window / pane numbering starting at 1 ---
set -g base-index 1
setw -g pane-base-index 1

# --- Easier pane resizing with Alt+arrows ---
bind -n M-Left resize-pane -L 3
bind -n M-Right resize-pane -R 3
bind -n M-Up resize-pane -U 3
bind -n M-Down resize-pane -D 3

# --- Split shortcuts (vertical/horizontal) ---
bind | split-window -h
bind - split-window -v

# --- Reload config quickly ---
bind r source-file ~/.tmux.conf \; display-message "tmux config reloaded"

# --- Vi-style copy mode ---
setw -g mode-keys vi

# --- History / scrollback ---
set -g history-limit 20000

# --- Plugins: TPM, resurrect, continuum ---
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'tmux-plugins/tmux-resurrect'
set -g @plugin 'tmux-plugins/tmux-continuum'

# Automatically save/restore
set -g @continuum-restore 'on'
set -g @continuum-save-interval '15'   # minutes

# --- Status updates for resurrect/continuum ---
set -g @resurrect-capture-pane-contents 'on'

# --- Optional: faster escape from copy mode ---
bind-key -T copy-mode-vi v send -X begin-selection
bind-key -T copy-mode-vi y send -X copy-selection-and-cancel
```
