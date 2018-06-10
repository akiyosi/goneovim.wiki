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
* [Font](#font-and-line-spacing)

### Gonvim config
Gonvim editor config file is following.
```
~/.gonvim/gonvimrc
```

This file is INI style configfile.
``` ini
[workspace]
# Whether tp display the workspace side widget at startup
display = true
# path display format
#   full: fullpath, 
#   name: directory name only, 
#   minimum: only the last directory is full name, middle directory is short form
path = name
# restore the previous sessions if there are exists.
restoresession = false
# width of workspace side widget
width = 300
# The number of register copied to clipboard.
# You can use it instead of `set clipboard=unnamed,unnamedplus`
# The text copied to the clipboard in the external application is stored in the same
# register by calling :GonvimPasteFromSystemClipBoard
# e.g. The following mapping is useful
# inoremap <D-v> <Esc>:GonvimPasteFromSystemClipBoard<CR>a
registernum = 0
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

##### Disable drawing of split by gonvim

```vim
let g:gonvim_draw_split = 0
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

## Miscellaneous Configuration

#### Font and Line spacing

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
