## Install Dependencies

#### Install Qt
In macOS, please install the Qt of HomeBrew Version. It is failed to build Gonvim in Official Qt.

#### Install Qt go bindings

```
$> go get -u -v github.com/therecipe/qt/cmd/...
$> qtsetup
```

## Building

#### Clone this repository and doing some code generation

```
$> go get -d github.com/akiyosi/gonvim/editor/
$> cd $GOPATH/src/github.com/akiyosi/gonvim/cmd/gonvim
$> qtmoc
```

#### Build

```
$> qtdeploy build desktop
```

#### Build for other OS
If you want to get a target release different from your OS, build as follows.

For Windows 64bit in macOS:
```
$> docker pull therecipe/qt:windows_64_static
$> qtdeploy -docker build windows_64_shared
```

## Known Issues
Builds will fail depending on a environment. Please make the following modifications and build.
```diff
gonvim/editor/editor.go:363
-	char := core.NewQChar11(c)
+	char := core.NewQChar9(c)
```

