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