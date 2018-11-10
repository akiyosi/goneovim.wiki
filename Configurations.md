* [Gonvim config](#version)
* [Version](#version)
* [Modern UI](#modern-ui)
  * [Statusline](#disable-statusline)
  * [Tabline](#disable-tabline)
  * [Lint](#disable-the-lint-message-popup)
  * [Split](#disable-drawing-of-split-by-gonvim)
  * [Full screen](#start-in-fullscreen-mode)
* [Fuzzy finder](#fuzzy-finder-in-gui)
* [Workspace](#workspace)
* [Markdown Preview](#markdown-preview)
* [Minimap](#minimap)
* [Dein.vim GUI](#deinvim-gui)
* [Font](#font-and-line-spacing)

### Gonvim config
Gonvim editor config file is following.

```
~/.gonvim/setting.toml
```

Setting in toml format as follows.
``` toml
[editor]
# Editor minimum width (>= 800)
width = 1000
# Editor minimum height (>= 600)
height = 800
# Gonvim copy the yank text to clipboad
clipboard = true
# Editor font-family, font-size, linespace.
#  Note: If you want to control the font, linespace with the neovim command, you need 'equalsraf/neovim-gui-shim'.
fontFamily = "FuraCode Nerd Font Mono"
fontsize = 14
linespace = 10
# Editor cursor blink
cursorBlink = true
# Disable IME in Normal mode
disableIMEinNormal = true

[statusLine]
# textLabel / icon / background / none, default is "textLabel"
modeIndicatorType = "background"
# color for textLabel / background color for mode indicator
normalModeColor = "#123456"
commandModeColor = "#123456"
insertModeColor = "#123456"
replaceModeColor = "#123456"
visualModeColor = "#123456"
termnalModeColor = "#123456"

[miniMap]
visible = true

[scrollBar]
visible = true

[activityBar]
visible = true
dropshadow = false

[sideBar]
visible = false
dropshadow = false
width = 300
accentColor = "#519aba"

[workspace]
# name: directoryname
# full: /path/to/directoryname
# minimum: /p/t/directoryname
pathStyle = "minimum"
# Restore session-information that was ended without being saved
restoreSession = false

[dein]
tomlFile = '/Users/akiyosi/.config/nvim/dein.toml'
```


### Version

```
GonvimVersion           - Show Gonvim version
```

### Modern UI

##### Disable Statusline

```vim
let g:gonvim_draw_statusline = 0
```

##### Disable Tabline

```vim
let g:gonvim_draw_tabline = 0
```

##### Disable the lint message popup

```vim
let g:gonvim_draw_lint = 0
```

##### Start in fullscreen mode

```vim
let g:gonvim_start_fullscreen = 1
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

Note. This feature is not support for windows.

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


### Font and Line spacing

To change font and line spacing

* Install [equalsraf/neovim-gui-shim](https://github.com/equalsraf/neovim-gui-shim)

Add any these in your `init.vim` file based on your plugin manager.

```vim
Plug 'equalsraf/neovim-gui-shim'       " Vim plug
Neobundle 'equalsraf/neovim-gui-shim'  " Neobundle
Plugin 'equalsraf/neovim-gui-shim'     " Vundle
```

* Now use the following in your `ginit.vim`

```vim
GuiFont Monaco:h13
GuiLinespace 8
```
