---
title: "hugo list"
---

# hugo list

## hugo list

列出内容

### 概要

列出内容。

list 需要一个子命令，例如 hugo list drafts

### 选项

```
-h, --help[=true|false]   help for list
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
- [hugo list all](https://gohugo.io/commands/hugo_list_all/) - 列出所有内容
- [hugo list drafts](https://gohugo.io/commands/hugo_list_drafts/) - List draft content
- [hugo list expired](https://gohugo.io/commands/hugo_list_expired/) - 列出过期内容
- [hugo list future](https://gohugo.io/commands/hugo_list_future/) - 列出未来内容
- [hugo list published](https://gohugo.io/commands/hugo_list_published/) - 列出已发布内容
