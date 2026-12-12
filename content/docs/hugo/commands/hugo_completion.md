---
title: "hugo completion"
---

# hugo completion

## hugo completion

为指定 shell 生成自动补全脚本

### 概要

为 hugo 生成指定 shell 的自动补全脚本。
关于如何使用生成的脚本，请参阅各子命令的帮助。

### 选项

```
-h, --help[=true|false]   help for completion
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
- [hugo completion bash](https://gohugo.io/commands/hugo_completion_bash/) - 为 bash 生成自动补全脚本
- [hugo completion fish](https://gohugo.io/commands/hugo_completion_fish/) - 为 fish 生成自动补全脚本
- [hugo completion powershell](https://gohugo.io/commands/hugo_completion_powershell/) - 为 powershell 生成自动补全脚本
- [hugo completion zsh](https://gohugo.io/commands/hugo_completion_zsh/) - 为 zsh 生成自动补全脚本
