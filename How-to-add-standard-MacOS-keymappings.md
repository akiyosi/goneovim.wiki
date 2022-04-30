If you are using Goneovim on MacOS, you might want to use standard MacOS keyboard shortcuts such as `Command-X` to cut a highlighted region, `Command-C` to copy it, `Command-V` to paste, etc.

The easiest way to add these keymappings is to copy the vimscript file that defines these mappings for MacVim: https://github.com/macvim-dev/macvim/blob/master/runtime/macmap.vim. Then add a line like
```vim
source macmap.vim
```
to a startup file such as .config/nvim/init.vim .

If you don't want all of the definitions in macmap.vim, you can cut and paste the ones you want into a startup file.  In macmap.vim, "D-" represents the `Command` key.  For example, here are the definitions that allow you to use `Command-S` to save the buffer from within various Neovim modes:
```vim
nnoremap <silent> <special> <D-s> :if expand("%") == ""<Bar>browse confirm w<Bar> else<Bar>confirm w<Bar>endif<CR>
vmap <special> <D-s> <Esc><D-s>gv
imap <special> <D-s> <C-O><D-s>
cmap <special> <D-s> <C-C><D-s>
omap <special> <D-s> <Esc><D-s>
```
For more information on defining keymappings, see `:help map-commands` and `:map overview` in Goneovim or any Neovim instance.