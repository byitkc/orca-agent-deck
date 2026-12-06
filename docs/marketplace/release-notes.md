Version 1.2.0: easier to read pane keys.

- A pane key's label takes at most two lines and never gets smaller than 16; what does not fit ends in "…".
- Labels leave out the agent's name, spinners and title icons: a pane titled "Claude Code" reads as its branch.
- On Graphite, a working key fills with cyan.

What it does:

- Pane keys show each Orca pane's state (working, needs input, awaiting reply, done, error, offline) and the agent's icon. Press a key to focus that pane.
- The Attention key counts the panes that need you and takes you to the next one, errors first; with none, it brings up finished agents you have not read, then your recent panes.
- The Status key shows setup checks and tells you when the Orca plugin is missing.
- Map keys from the Agent Deck panel in Orca: hold a key, or press Cmd+Alt+K (Ctrl+Alt+K on Windows).
- Works with local panes, SSH hosts and tmux.
- Requires Orca 1.4.248 or newer and the companion Orca plugin.
