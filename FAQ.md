## If you cannot open on macOS

Make sure to use the latest github actions build.

You may have to `chmod +x /Applications/gonevim.app/Contents/macOS/goneovim`.

## How to set an application icon in linux

Modify `Exec` and `Icon` in the `goneovim.desktop` file, and register on the desktop or the dock.

```
Exec=/path/to/goneovim/goneovim
Icon=/path/to/goneovim/goneovim.ico
```

## The application crashes when attempting to connect to a remote `nvim` using `--ssh` option
Check if you can connect to the remote `nvim` using the following command in a terminal.

```
ssh user@targethost /bin/bash --login -c nvim
```

If you are unable to connect, you should open `.bash_profile` in the home directory of the connecting user on the remote host and make sure that the `$PATH` is properly set for `nvim` binary at login.

In addition, the following problems may occur in Windows.

https://github.com/PowerShell/Win32-OpenSSH/issues/1088

If this is the case, you can try an ssh connection with goneovim after running the following in `cmd.exe`.

```
mkdir \dev
echo x > \dev\tty
```