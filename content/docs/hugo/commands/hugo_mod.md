---
title: "hugo mod"
---

# hugo mod

## hugo mod

管理模块

### 概要

各种辅助命令，帮助你管理项目依赖图中的模块。
此处大多数操作都需要你的系统安装 Go（>= Go 1.12）以及相应的 VCS 客户端（通常是 Git）。
如果你只操作 /themes 内的模块，或已通过 `hugo mod vendor` 对它们做了 vendor 化，则无需这些。

注意，Hugo 始终会先解析项目配置中定义的组件，来源依次为：`_vendor` 目录（若未提供 –ignoreVendorPaths 标志）、Go Modules，以及 themes 目录内的文件夹。

更多信息请参阅 <https://gohugo.io/hugo-modules/>。

### 选项

```
-h, --help[=true|false]   help for mod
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
- [hugo mod clean](https://gohugo.io/commands/hugo_mod_clean/) - Delete the Hugo Module cache for the current project
- [hugo mod get](https://gohugo.io/commands/hugo_mod_get/) - Resolves dependencies in your current Hugo project
- [hugo mod graph](https://gohugo.io/commands/hugo_mod_graph/) - 打印模块依赖图
- [hugo mod init](https://gohugo.io/commands/hugo_mod_init/) - Initialize this project as a Hugo Module
- [hugo mod npm](https://gohugo.io/commands/hugo_mod_npm/) - Various npm helpers
- [hugo mod tidy](https://gohugo.io/commands/hugo_mod_tidy/) - Remove unused entries in go.mod and go.sum
- [hugo mod vendor](https://gohugo.io/commands/hugo_mod_vendor/) - Vendor all module dependencies into the \_vendor directory
- [hugo mod verify](https://gohugo.io/commands/hugo_mod_verify/) - Verify dependencies
