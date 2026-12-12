---
title: "hugo gen doc"
---

# hugo gen doc

## hugo gen doc

为 Hugo CLI 生成 Markdown 文档

### 概要

为 Hugo CLI 生成 Markdown 文档。
该命令主要用于为 <https://gohugo.io/> 生成 Hugo 命令行接口的最新文档。

```
It creates one Markdown file per command with front matter suitable
for rendering in Hugo.
```

```
hugo gen doc [flags] [args]
```

### 选项

```
--dir string          the directory to write the doc. (default "/tmp/hugodoc/")
  -h, --help[=true|false]   help for doc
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
