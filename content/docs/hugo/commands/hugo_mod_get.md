---
title: "hugo mod get"
---

# hugo mod get

## hugo mod get

解析当前 Hugo 项目中的依赖

### 概要

解析当前 Hugo 项目中的依赖。

一些示例：

为给定模块安装尽可能最新的版本：

```
hugo mod get github.com/gohugoio/testshortcodes
```

安装指定版本：

```
hugo mod get github.com/gohugoio/testshortcodes@v0.3.0
```

安装所有直接模块依赖的最新版本：

```
hugo mod get
hugo mod get ./... (recursive)
```

安装所有模块依赖（直接和间接）的最新版本：

```
hugo mod get -u
hugo mod get -u ./... (recursive)
```

更多信息请运行 `go help get`。所有适用于 `go get` 的标志在这里同样适用。

注意，Hugo 始终会先解析项目配置中定义的组件，来源依次为：`_vendor` 目录（若未提供 –ignoreVendorPaths 标志）、Go Modules，以及 themes 目录内的文件夹。

更多信息请参阅 <https://gohugo.io/hugo-modules/>。

```
hugo mod get [flags] [args]
```

### 选项

```
-h, --help[=true|false]   help for get
```

### 从父命令继承的选项

```
--clock string                  set the clock used by Hugo, e.g. --clock 2021-11-06T22:30:00.00+09:00
      --config string                 config file (default is hugo.yaml|json|toml)
      --configDir string              config dir (default "config")
  -d, --destination string            filesystem path to write files to
  -e, --environment string            build environment
      --ignoreVendorPaths string      ignores any _vendor for module paths matching the given Glob pattern
      --logLevel string               log level (debug|info|warn|error)
      --noBuildLock[=true|false]      don't create .hugo_build.lock file
      --quiet[=true|false]            build in quiet mode
  -M, --renderToMemory[=true|false]   render to memory (mostly useful when running the server)
  -s, --source string                 filesystem path to read files relative from
      --themesDir string              filesystem path to themes directory
```

### 另请参见

- [hugo mod](https://gohugo.io/commands/hugo_mod/) - 管理模块
