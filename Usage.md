* [Configiguration](#configurattion)
* [Workspace](#workspace)
* [Fuzzy finder](#fuzzy-finder)
* [Markdown Preview](#markdown-preview)
* [Minimap](#minimap)
* [Remote Attachment](#remote-attachment)
* [Disable Gonvim UI](#disable-gonvim-ui)

### Configiguration
Goneovim config file is the following.

```
~/.goneovim/setting.toml
```

Setting in toml format as follows.

``` toml
[Editor]
# Editor minimum width (>= 800)
Width = 800
# Editor minimum height (>= 600)
Height = 600
# start fullscreen
StartFullscreen = false
# Editor font-family, font-size, linespace.
FontFamily = "Monospace"
FontSize = 14
Linespace = 0
# neovim extend UI feature
ExtCmdline = false
ExtPopupmenu = true
ExtTabline  = false
ExtMessages = true
# Drawing window border instead of vertcal split, statusline
DrawBorder = true
# Gonvim copy the yank text to clipboad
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
# textLabel / icon / background / none
ModeIndicatorType = "textLabel"
# Color setting per vim-modes, if you want to change
NormalModeColor = "#3cabeb"
CommandModeColor = "#5285b8"
InsertModeColor = "#2abcb4"
ReplaceModeColor = "#ff8c0a"
VisualModeColor = "#9932cc"
TerminalModeColor = "#778899"
# Statusline component
# Left = [ "mode", "filepath", "filename" ]
# Right = [ "message", "git", "filetype", "fileformat", "fileencoding", "curpos", "lint" ]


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
# Restore session-information that was ended without being saved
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

### Remote Attachment
Gonvim supports remote attachment.
Usage is the same as neovim-qt [remote attachment](https://github.com/equalsraf/neovim-qt/wiki/Remote-attachment).

Usage:

```
gonvim --server ~/.local/nvim_remotes/ubuntu
gonvim --server {host}:{port}
```

Note:
In the remote attachment, workspace, file-explorer, Dein GUI are not supported.


### Font and Line spacing

To change font and line spacing, configure `set guifont=hoge:h13` and `set linespace=11` to the `ginitvim` key of the `editor` table in `setting.toml`.

``` toml
[editor]
ginitvim = '''
  set guifont=FuraCode\ Nerd\ Font\ Mono:h13
  set linespace=11
'''
```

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
