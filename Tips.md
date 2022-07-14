## How to make goneovim closer to macvim
### key mappings
If you are using Goneovim on MacOS, you might want to use standard MacOS keyboard shortcuts such as <kbd><kbd>Cmd</kbd>+<kbd>X</kbd></kbd> to cut a highlighted region, <kbd><kbd>Cmd</kbd>+<kbd>C</kbd></kbd> to copy it, <kbd><kbd>Cmd</kbd>+<kbd>V</kbd></kbd> to paste, etc.

The easiest way to add these keymappings is to copy the vimscript file that defines these mappings for MacVim: https://github.com/macvim-dev/macvim/blob/master/runtime/macmap.vim. Then add a line like
```vim
source macmap.vim
```
to a startup file such as `$XDG_CONFIG_HOME/nvim/init.vim` .

If you don't want all of the definitions in macmap.vim, you can cut and paste the ones you want into a startup file.  In macmap.vim, "D-" represents the <kbd>Cmd</kbd> key.  For example, here are the definitions that allow you to use <kbd><kbd>Cmd</kbd>+<kbd>S</kbd></kbd> to save the buffer from within various Neovim modes:

```vim
nnoremap <silent> <special> <D-s> :if expand("%") == ""<Bar>browse confirm w<Bar> else<Bar>confirm w<Bar>endif<CR>
vmap <special> <D-s> <Esc><D-s>gv
imap <special> <D-s> <C-O><D-s>
cmap <special> <D-s> <C-C><D-s>
omap <special> <D-s> <Esc><D-s>
```

Also, if you want to change the font size using the <kbd><kbd>Cmd</kbd>+<kbd>+</kbd></kbd> or <kbd><kbd>Cmd</kbd>+<kbd>-</kbd></kbd> key, you can do so using vimscript or lua. The following is an example of lua configuration.
Note that the actual keys to be mapped depend on the keyboard language settings and layout. For example, `<D-;>` or `<D-=>` may be useful as a combination of <kbd>Cmd</kbd> and <kbd>+</kbd> key.

The following script allows you to change the fontsize without changing the window size:

``` lua
vim.keymap.set("n", "<D-+>", [[:lua guifontscale(1)<CR>]], { noremap = true })
vim.keymap.set("n", "<D-->", [[:lua guifontscale(-1)<CR>]], { noremap = true })
function guifontscale(n)
    if type(n) ~= "number" then
	return
    end

    local gfa = {}
    for c in vim.gsplit(vim.o.guifont, ":") do
        table.insert(gfa, c)
    end
    local buildnewgf = ""
    for k, v in ipairs(gfa) do
	if v:find("h", 1, true) == 1 then
	    fweight = ""
	    for w in vim.gsplit(v, "h") do
		if tonumber(w) == nil then
		    goto continue
		end
		wn = tonumber(w)
		wn = wn + n
		fweight = fweight .. tostring(wn)
		::continue::
	    end

	    buildnewgf = buildnewgf .. "h" .. fweight .. ":"
	else
	    v = string.gsub(v, " ", "_")
	    buildnewgf = buildnewgf ..  v .. ":"

	end
    end

    local setcmd = "set guifont=" .. buildnewgf
    vim.cmd(setcmd)
end
```

If you also want the window size to change, so that the proportions between font size and window dimensions stays the same, use the following function along with the `fontscale` function above, and rename the function calls to `guifontwinscale` in the keymapping lines above.  (This is what MacVim does by default in response to <kbd><kbd>Cmd</kbd>+<kbd>-</kbd></kbd> and <kbd><kbd>Cmd</kbd>+<kbd>=</kbd></kbd> or <kbd><kbd>Cmd</kbd>+<kbd>+</kbd></kbd>.)

```lua
function guifontwinscale(n)
    local lines = vim.api.nvim_get_option('lines')
    local columns = vim.api.nvim_get_option('columns')

    guifontscale(n)

    vim.cmd('sleep 10m')
    vim.cmd('winsize ' .. columns .. ' ' .. lines)
end
```


## Integration with `nvr`

`nvr` is a neovim remote tool that allows you to control nvim processes from a shell.

  https://github.com/mhinz/neovim-remote

For example, if you are running a terminal inside goneovim, the `nvr` command will allow you to open files on the goneovim side.

```
nvr /foo/baa/buzz  # then, goneovim open the file /foo/bar/buzz
```

This is because the `nvim` process, which is embedded internally by goneovim, sets an environment variable called `$NVIM_LISTEN_ADDRESS`. nvr provides remote functionality using `$NVIM_LISTEN_ADDRESS` by default.

The following steps allow goneovim to be controlled by nvr as well.

``` bash
export NVIM_LISTEN_ADDRESS=127.0.0.1:1234
nvim --headless &
/Applications/goneovim.app/Contents/MacOS/goneovim --server $NVIM_LISTEN_ADDRESS &
nvr --remote FILE1
nvr --remote-send 'iabc<cr><esc>'
nvr --remote-expr 'map([1,2,3], "v:val + 1")'
```