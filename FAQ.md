## Q. I got garbled characters
You should set `LANG` environment variable in `init.vim` or `vimrc`.

e.g.

```
  let $LANG = "ja_JP.UTF-8"
```

## Q. An error occured when execute gonvim.sh in linux

#### I got an error: `Running as root without --no-sandbox is not supported.`

Try to execute `export QTWEBENGINE_DISABLE_SANDBOX=1`

#### I got an error: `This application failed to start because it could not find or load the Qt platform plugin "xcb" in "".` and very long stack.

Try to execute `apt-get install libqt5x11extras5`.

## Q. How to set an application icon in linux

Modify `Exec` and `Icon` in the `gonvim.desktop` file, and register on the desktop or the dock.

```
Exec=/path/to/gonvim/gonvim.sh
Icon=/path/to/gonvim.ico
```