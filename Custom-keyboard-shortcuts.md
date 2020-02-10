In the examples below, replace `<shortcut-name>` with the actual name of the keyboard shortcuts. Available shortcuts are:

| Name | Default | Description |
| --- | --- | --- |
| `workspace-overview-toggle` | <kbd>&lt;Super&gt;</kbd>+<kbd>w</kbd> | Keybinding to open the workspace overview. |
| `workspace-overview-right` | <kbd>Right</kbd> | Keybinding to move to the right in the workspace overview. |
| `workspace-overview-left` | <kbd>Left</kbd> | Keybinding to move to the left in the workspace overview. |
| `workspace-overview-up` | <kbd>Up</kbd> | Keybinding to move up in the workspace overview. |
| `workspace-overview-down` | <kbd>Down</kbd> | Keybinding to move down in the workspace overview. |
| `workspace-overview-confirm` | <kbd>Return</kbd>, <kbd>Escape</kbd> | Keybinding to confirm and close the workspace overview. |


**Show the current keyboard shortcut:**

```
gsettings --schemadir ~/.local/share/gnome-shell/extensions/wsmatrix@martin.zurowietz.de/schemas/ \
   get org.gnome.shell.extensions.wsmatrix-keybindings <shortcut-name>
```

**Set the keyboard shortcut:**

```
gsettings --schemadir ~/.local/share/gnome-shell/extensions/wsmatrix@martin.zurowietz.de/schemas/ \
   set org.gnome.shell.extensions.wsmatrix-keybindings <shortcut-name> ['<Shift><Super>o']
```

