In the examples below, replace `<shortcut-name>` with the actual name of the keyboard shortcuts.

## Available shortcuts provided by Workspace Matrix:

| Name | Default | Description |
| --- | --- | --- |
| `workspace-overview-toggle` | <kbd>Super</kbd>+<kbd>w</kbd> | Open the workspace overview. |
| `workspace-overview-right` | <kbd>Right</kbd> | Move to the right in the workspace overview. |
| `workspace-overview-left` | <kbd>Left</kbd> | Move to the left in the workspace overview. |
| `workspace-overview-up` | <kbd>Up</kbd> | Move up in the workspace overview. |
| `workspace-overview-down` | <kbd>Down</kbd> | Move down in the workspace overview. |
| `workspace-overview-confirm` | <kbd>Return</kbd>, <kbd>Escape</kbd> | Confirm and close the workspace overview. |

**Show the current keyboard shortcut:**

```bash
gsettings --schemadir ~/.local/share/gnome-shell/extensions/wsmatrix@martin.zurowietz.de/schemas/ \
   get org.gnome.shell.extensions.wsmatrix-keybindings <shortcut-name>
```

**Set the keyboard shortcut:**

```bash
gsettings --schemadir ~/.local/share/gnome-shell/extensions/wsmatrix@martin.zurowietz.de/schemas/ \
   set org.gnome.shell.extensions.wsmatrix-keybindings <shortcut-name> ['<Shift><Super>o']
```

## Available shortcuts provided by GNOME (selection):

| Name | Default | Description |
| --- | --- | --- |
| `switch-to-workspace-right` | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>🠖</kbd> | Switch to the workspace to the right. |
| `switch-to-workspace-left` | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>🠔</kbd> | Switch to the workspace to the left. |
| `switch-to-workspace-up` | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>🠕</kbd> | Switch to the workspace above. |
| `switch-to-workspace-down` | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>🠗</kbd> | Switch to the workspace below. |
| `move-to-workspace-right` | <kbd>Shift</kbd>+<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>🠖</kbd> | Move window to the workspace to the right. |
| `move-to-workspace-left` | <kbd>Shift</kbd>+<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>🠔</kbd> | Move window to the workspace to the left. |
| `move-to-workspace-up` | <kbd>Shift</kbd>+<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>🠕</kbd> | Move window to the workspace above. |
| `move-to-workspace-down` | <kbd>Shift</kbd>+<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>🠗</kbd> | Move window to the workspace below. |

**Show the current keyboard shortcut:**

```bash
gsettings get org.gnome.desktop.wm.keybindings <shortcut-name>
```

**Set the keyboard shortcut:**

```bash
gsettings set org.gnome.desktop.wm.keybindings <shortcut-name> ['<Shift><Super>o']
```

## Reset default keyboard shortcuts:

In case all or some of the keybindings are not working, run the below statements to re-assign all switch/move workspaces keybindings to the default bindings mentioned above `<Ctrl><Alt>Arrow`

```bash
gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-left "['<Control><Alt>Left']"
gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-right "['<Control><Alt>Right']"
gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-up "['<Control><Alt>Up']"
gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-down "['<Control><Alt>Down']"

gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-left "['<Control><Shift><Alt>Left']"
gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-right "['<Control><Shift><Alt>Right']"
gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-up "['<Control><Shift><Alt>Up']"
gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-down "['<Control><Shift><Alt>Down']"
```