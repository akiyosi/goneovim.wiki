## Install Dependencies

Install Qt (https://www1.qt.io/download-open-source/)

Install Qt go bindings

```
$> go get -u -v github.com/therecipe/qt/cmd/...
$> qtsetup
```

## Building

Clone this repository and doing some code generation

```
$> go get -d github.com/akiyosi/gonvim/editor/
$> cd GOPATH/github.com/akiyosi/gonvim/cmd/gonvim
$> qtmoc
```

Now you can build and run

```
$> qtsetup build desktop
```

If you want to get a target release different from your OS, build as follows, for example.
for Windows 64bit on macos:
```
$> docker pull therecipe/qt:windows_64_static
$> qtdeploy -docker build windows_64_shared
```

## Known Issues
Builds for Windows targets will fail depending on the environment. Please make the following modifications and build.
```
gonvim/editor/editor.go:363
-	char := core.NewQChar11(c)
+	char := core.NewQChar9(c)
```

