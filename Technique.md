## Integration with `nvr`

`nvr` is a neovim remote tool that allows you to control nvim processes from a shell.

  https://github.com/mhinz/neovim-remote

The following steps allow goneovim to be controlled by nvr as well.

``` bash
export NVIM_LISTEN_ADDRESS=127.0.0.1:1234
nvim --headless &
/Applications/goneovim.app/Contents/MacOS/goneovim --server $NVIM_LISTEN_ADDRESS &
nvr --remote FILE1
nvr --remote-send 'iabc<cr><esc>'
nvr --remote-expr 'map([1,2,3], "v:val + 1")'
```