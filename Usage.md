* [Configuration](#configurattion)
* [Workspace](#workspace)
* [Fuzzy finder](#fuzzy-finder)
* [Markdown Preview](#markdown-preview)
* [Minimap](#minimap)
* [Remote Attachment](#remote-attachment)
* [Disable Gonvim UI](#disable-gonvim-ui)

### Configuration
GoNeovim’s config file is located at 

```
~/.goneovim/setting.toml
```

Example GoNeovim configuration, showing all possible options:

```toml
# ~/.goneovim/setting.toml

[Editor]
# Editor minimum window width (>= 800)
Width = 800
# Editor minimum window height (>= 600)
Height = 600

# Start maximized window
StartMaximizedWindow = false

# Start fullscreen
StartFullscreen = false

# Editor external font-family, font-size, and linespace.
FontFamily = "Monospace"
FontSize = 14
Linespace = 0

# Neovim external UI features
ExtCmdline = false
ExtPopupmenu = true
ExtTabline  = false
ExtMessages = true

# Drawing window border instead of vertical split, statusline
DrawBorder = true

# Copy yanked text to clipboard
Clipboard = true

# Disable IME in Normal mode
DisableImeInNormal = false

# Transparent window alpha
# Note: This setting also implicitly enables the Drawborder setting
Transparent = 0.8

# Draw indent guide
IndentGuide = true

[Statusline]
Visible = false

# Options: “textLabel” / “icon” / “background” / “none”
ModeIndicatorType = "textLabel"

# Optional setting colors per Neovim editing modes
NormalModeColor = "#3cabeb"
CommandModeColor = "#5285b8"
InsertModeColor = "#2abcb4"
ReplaceModeColor = "#ff8c0a"
VisualModeColor = "#9932cc"
TerminalModeColor = "#778899"

# Statusline components
Left = [ "mode", "filepath", "filename" ]
Right = [ "message", "git", "filetype", "fileformat", "fileencoding", "curpos", "lint" ]

[Palette]
Transparent = 0.8

[Message]
Transparent = 0.8

[Popupmenu]
# show detail column
ShowDetail = true
# total number to display item
Total = 20
# width of `menu` column
MenuWidth = 400
# width of `info` column
InfoWidth = 1
# width of `detail` column
DetailWidth = 250


[Tabline]
Visible = true

[Lint]
Visible = true

[ScrollBar]
Visible = true

[MiniMap]
Visible = false

[SideBar]
Visible = false
DropShadow = false
Width = 200
AccentColor = "#5596ea"

[Workspace]
# This setting sets the format of the path string of CWD in the sidebar.
#  name: directoryname
#  full: /path/to/directoryname
#  minimum: /p/t/directoryname
PathStyle = "minimum"

# Restore session — information that was ended without being saved
RestoreSession = false

# File open command in gonvim file explorer
```



### Workspace

You can use the following commands to control workspace

```
GonvimWorkspaceNew       -  Create a new workspace
GonvimWorkspaceNext      -  Switch to the next workspace
GonvimWorkspacePrevious  -  Switch to the previous workspace
GonvimWorkspaceSwitch n  -  Switch to workspace n
```

### Fuzzy finder

To set up fuzzy finder :

* Install [akiyosi/gonvim-fuzzy](https://github.com/akiyosi/gonvim-fuzzy).

Add any these in your `init.vim` file based on your plugin manager.

```vim
Plug 'akiyosi/gonvim-fuzzy'       " Vim plug
Neobundle 'akiyosi/gonvim-fuzzy'  " Neobundle
Plugin 'akiyosi/gonvim-fuzzy'     " Vundle
```

Now you have the following commands available for fuzzy gui search:

```
GonvimFuzzyFiles   - For Files
GonvimFuzzyBLines  - For Lines in the Current File
GonvimFuzzyAg      - For runing FZF_AG ( searches current directory )
GonvimFuzzyBuffers - For searching opened Buffers
```

### Markdown Preview

```
GonvimMarkdown           - Toggle markdown preview window
```

## External file explorer

```
GonvimFilerOpen
```


### MiniMap

```
GonvimMiniMap           - Toggle minimap window
```


### Transparent window

put the following lines into `~/.goneovim/setting.toml`

``` toml
[Editor]
# Transparent window alpha
# Note: This setting also implicitly enables the Drawborder setting
Transparent = 0.8
```

### Indent guide

put the following lines into `~/.goneovim/setting.toml`

``` toml
[Editor]
IndentGuide = true
```

### Independent font settings per window (alpha stage)

Note: In the current version 0.4.0, if the window size is changed after applying independent font settings to a window, the screen UI is broken.

```
GonvimGridFont "Fira Code:h14"
```

### Desktop Notifications

put the following lines into `~/.goneovim/setting.toml`

``` toml
[Editor]
ExtMessages = true
DesktopNotifications = true
```

### Remote Attachment
Gonvim supports remote attachment.
Usage is the same as neovim-qt [remote attachment](https://github.com/equalsraf/neovim-qt/wiki/Remote-attachment).

Usage:

```
gonvim --server ~/.local/nvim_remotes/ubuntu
gonvim --server {host}:{port}
```

Note:
In the remote attachment, workspaces feature are not supported.



### Disable explicitly of Gonvim UI
To disable all gonvim UI, add the following vimscript to `ginitvim` of `setting.toml`.

```
[editor]
ginitvim = '''
  augroup GonvimAu
    autocmd!
  augroup end
  augroup GonvimAuStatusline
    autocmd!
  augroup end
  augroup GonvimAuLint
    autocmd!
  augroup end
  augroup GonvimAuMd
    autocmd!
  augroup end
  augroup GonvimAuFilePath
    autocmd!
  augroup end
  augroup GonvimAuMinimap
    autocmd!
  augroup end
  augroup GonvimAuScrollbar
    autocmd!
  augroup end
'''
```
