---
title: "hugo gen"
---

# hugo gen

## hugo gen

生成文档与语法高亮样式

### 概要

生成文档与语法高亮样式

### 选项

```
-h, --help[=true|false]   help for gen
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

- [hugo](https://gohugo.io/commands/hugo/) - 构建你的项目
- [hugo gen chromastyles](https://gohugo.io/commands/hugo_gen_chromastyles/) - 为 Chroma 代码高亮器生成 CSS 样式表
- [hugo gen doc](https://gohugo.io/commands/hugo_gen_doc/) - Generate Markdown documentation for the Hugo CLI
- [hugo gen man](https://gohugo.io/commands/hugo_gen_man/) - Generate man pages for the Hugo CLI
