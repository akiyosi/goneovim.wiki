## FAQ

#### The character string of register garbled !
You should set `LANG` environment variable in `init.vim` or `vimrc`.

e.g.

```
  let $LANG = "ja_JP.UTF-8"
```

#### An error occured when execute gonvim.sh in linux

##### If you get the following error, execute `export QTWEBENGINE_DISABLE_SANDBOX=1`

```
Running as root without --no-sandbox is not supported. See https://crbug.com/638180.
```

##### If you encounter an error messages similar to the following, please execute `apt-get install libqt5x11extras5`.

```
This application failed to start because it could not find or load the Qt platform plugin "xcb"
in "".

Available platform plugins are: eglfs, linuxfb, minimal, minimalegl, offscreen, vnc, webgl, xcb.

Reinstalling the application may fix this problem.
SIGABRT: abort
PC=0x7fd8626ad428 m=0 sigcode=18446744073709551610
signal arrived during cgo execution

goroutine 1 [syscall, locked to thread]:
runtime.cgocall(0x928470, 0xc420067da0, 0x8)
        /usr/local/go/src/runtime/cgocall.go:128 +0x64 fp=0xc420067d60 sp=0xc420067d28 pc=0x48f6c4
github.com/therecipe/qt/widgets._Cfunc_QApplication_NewQApplication(0x0, 0x2b60710, 0x0)
        _cgo_gotypes.go:960 +0x4e fp=0xc420067da0 sp=0xc420067d60 pc=0x7c727e
github.com/therecipe/qt/widgets.NewQApplication(0x0, 0x0, 0x0, 0x0, 0x0)
        /home/user/work/src/github.com/therecipe/qt/widgets/widgets-minimal.go:918 +0xbd fp=0xc420067e00 sp=0xc420067da0 pc=0x7ecf4d
github.com/akiyosi/gonvim/editor.InitEditor()
        /media/sf_GOPATH0/src/github.com/akiyosi/gonvim/editor/editor.go:130 +0x2cf fp=0xc420067f68 sp=0xc420067e00 pc=0x8cbdaf
main.main()
        /media/sf_GOPATH0/src/github.com/akiyosi/gonvim/cmd/gonvim/gonvim.go:15 +0x3a fp=0xc420067f88 sp=0xc420067f68 pc=0x90868a
runtime.main()
        /usr/local/go/src/runtime/proc.go:198 +0x212 fp=0xc420067fe0 sp=0xc420067f88 pc=0x4ba932
runtime.goexit()
        /usr/local/go/src/runtime/asm_amd64.s:2361 +0x1 fp=0xc420067fe8 sp=0xc420067fe0 pc=0x4e8051

goroutine 6 [IO wait]:
internal/poll.runtime_pollWait(0x7fd8665b4f00, 0x72, 0x0)
        /usr/local/go/src/runtime/netpoll.go:173 +0x57
internal/poll.(*pollDesc).wait(0xc42012c318, 0x72, 0xc42006a000, 0x0, 0x0)
        /usr/local/go/src/internal/poll/fd_poll_runtime.go:85 +0x9b
internal/poll.(*pollDesc).waitRead(0xc42012c318, 0xffffffffffffff00, 0x0, 0x0)
        /usr/local/go/src/internal/poll/fd_poll_runtime.go:90 +0x3d
internal/poll.(*FD).Accept(0xc42012c300, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0)
        /usr/local/go/src/internal/poll/fd_unix.go:372 +0x1a8
net.(*netFD).accept(0xc42012c300, 0x7fd866610000, 0x0, 0xa9df90)
        /usr/local/go/src/net/fd_unix.go:238 +0x42
net.(*TCPListener).accept(0xc42000e0d0, 0xc420057e30, 0x49ee18, 0x30)
        /usr/local/go/src/net/tcpsock_posix.go:136 +0x2e
net.(*TCPListener).AcceptTCP(0xc42000e0d0, 0xa283c0, 0xc420081f20, 0x9d6480)
        /usr/local/go/src/net/tcpsock.go:246 +0x49
net/http.tcpKeepAliveListener.Accept(0xc42000e0d0, 0xc420026068, 0x9d6480, 0x1095dd0, 0xa54500)
        /usr/local/go/src/net/http/server.go:3216 +0x2f
net/http.(*Server).Serve(0xc420089040, 0xaf82c0, 0xc42000e0d0, 0x0, 0x0)
        /usr/local/go/src/net/http/server.go:2770 +0x1a5
net/http.(*Server).ListenAndServe(0xc420089040, 0xc420089040, 0x0)
        /usr/local/go/src/net/http/server.go:2711 +0xa9
net/http.ListenAndServe(0xa800f5, 0xe, 0x0, 0x0, 0x0, 0x0)
        /usr/local/go/src/net/http/server.go:2969 +0x7a
main.main.func1()
        /media/sf_GOPATH0/src/github.com/akiyosi/gonvim/cmd/gonvim/gonvim.go:13 +0x3e
created by main.main
        /media/sf_GOPATH0/src/github.com/akiyosi/gonvim/cmd/gonvim/gonvim.go:12 +0x35

rax    0x0
rbx    0x7ffe40ca8660
rcx    0x7fd8626ad428
rdx    0x6
rdi    0x62c2
rsi    0x62c2
rbp    0x7ffe40ca8650
rsp    0x7ffe40ca82f8
r8     0x7fd862a3e770
r9     0x7fd8666538c0
r10    0x8
r11    0x202
r12    0x2b686b0
r13    0x7ffe40ca8620
r14    0x7ffe40ca85f0
r15    0x7ffe40ca8630
rip    0x7fd8626ad428
rflags 0x202
cs     0x33
fs     0x0
gs     0x0
```

