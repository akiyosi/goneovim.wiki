* [Gonvim config](#version)
* [Fuzzy finder](#fuzzy-finder-in-gui)
* [Workspace](#workspace)
* [Markdown Preview](#markdown-preview)
* [Minimap](#minimap)
* [Dein.vim GUI](#deinvim-gui)
* [Remote Attachment](#remote-attachment)
* [Font](#font-and-line-spacing)
* [Disable Gonvim UI](#disable-gonvim-ui)

### Gonvim config
Gonvim editor config file is following.

```
~/.gonvim/setting.toml
```

Setting in toml format as follows.
``` toml
[Editor]
# Editor minimum width (>= 800)
Width = 800
# Editor minimum height (>= 600)
Height = 600
# Editor font-family, font-size, linespace.
FontFamily = "Monospace"
FontSize = 14
Linespace = 0
# neovim extend feature
ExtCmdline = false
ExtWildmenu = true
ExtPopupmenu = true
ExtTabline  = true
# Gonvim copy the yank text to clipboad
Clipboard = false
# Editor cursor blink
CursorBlink = false
# Disable IME in Normal mode
DisableImeInNormal = false
# load vimscript after setting of g:gonvim_running=1
GinitVim = '''
  	set guifont=FuraCode\ Nerd\ Font\ Mono:h14
'''
# start fullscreen
StartFullscreen = false

[Statusline]
Visible = true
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

[ActivityBar]
Visible = true
DropShadow = false

[MiniMap]
Visible = false

[SideBar]
Visible = false
DropShadow = false
Width = 300
AccentColor = "#5596ea"

[Workspace]
# name: directoryname
# full: /path/to/directoryname
# minimum: /p/t/directoryname
PathStyle = "minimum"
# Restore session-information that was ended without being saved
RestoreSession = false
# File open command in gonvim file explorer
FileExplorerOpenCmd = ":tabnew"


[Dein]
# toml file path for dein.vim
TomlFile = '/root/.config/nvim/dein.toml'
```


### Fuzzy finder in GUI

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

### Workspace

You can use the following commands to control workspace

```
GonvimWorkspaceNew       -  Create a new workspace
GonvimWorkspaceNext      -  Switch to the next workspace
GonvimWorkspacePrevious  -  Switch to the previous workspace
GonvimWorkspaceSwitch n  -  Switch to workspace n
```

### Markdown Preview

```
GonvimMarkdown           - Toggle markdown preview window
```

### MiniMap

This is a trial features at 0.3.0 and displays the contents of the buffer saved as a file.

```
GonvimMiniMap           - Toggle minimap window
```

### Dein.vim GUI

This is a trial features at 0.3.0.
Provide easy access to manage plugin in dein.vim.

* Install [Shougo/dein.vim](https://github.com/Shougo/dein.vim).
* Set up a toml file to `dein#load_toml` of dein.vim in `init.vim`
* Set up setting.toml of Gonvim

Note. This feature might destroy the toml file that is set to setting.toml. It is recommended to back up.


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

### Disable Gonvim UI

To disable all gonvim UI, add the following vimscript to `ginitvim` of `setting.toml`.

```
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
  augroup GonvimAuFileExplorer
    autocmd!
  augroup end
  augroup GonvimAuMinimap
    autocmd!
  augroup end
  augroup GonvimAuScrollbar
    autocmd!
  augroup end
```