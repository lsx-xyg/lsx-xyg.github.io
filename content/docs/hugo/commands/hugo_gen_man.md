---
title: "hugo gen man"
---

# hugo gen man

## hugo gen man

为 Hugo CLI 生成 man 手册页

### 概要

此命令自动生成 Hugo 命令行接口的最新 man 手册页。
默认情况下，它在当前目录下的 `man` 目录中创建手册页文件。

```
hugo gen man [flags] [args]
```

### 选项

```
--dir string          the directory to write the man pages. (default "man/")
  -h, --help[=true|false]   help for man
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

有关可用样式的预览，请参阅 <https://gohugo.io/quick-reference/syntax-highlighting-styles/>。
