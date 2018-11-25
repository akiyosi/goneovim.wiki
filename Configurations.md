* [Gonvim config](#version)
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
fontFamily = "FuraCode Nerd Font Mono"
fontsize = 14
linespace = 10
# Editor cursor blink
cursorBlink = true
# Disable IME in Normal mode
disableIMEinNormal = true
# start fullscreen
startFullScreen = true
# load vimscript after setting of g:gonvim_running=1
ginitvim = '''
  set guifont=FuraCode\ Nerd\ Font\ Mono:h14
  if g:gonvim_running == 1
    set laststatus=0
  endif
'''

[statusLine]
visible = true
# textLabel / icon / background / none
modeIndicatorType = "icon"
normalModeColor = "#123456"
commandModeColor = "#123456"
insertModeColor = "#123456"
replaceModeColor = "#123456"
visualModeColor = "#123456"
termnalModeColor = "#123456"

[tabline]
visible = true

[lint]
visible = true

[scrollBar]
visible = true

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


### Font and Line spacing

To change font and line spacing, configure `set guifont=hoge:h13` and `set linespace=11` to the `ginitvim` key of the `editor` table in `setting.toml`.

``` toml
[editor]
ginitvim = '''
  set guifont=FuraCode\ Nerd\ Font\ Mono:h13
  set linespace=11
'''
```
