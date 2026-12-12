---
title: "hugo completion powershell"
---

# hugo completion powershell

## hugo completion powershell

为 powershell 生成自动补全脚本

### 概要

为 powershell 生成自动补全脚本。

要在当前 shell 会话中加载补全：

```
hugo completion powershell | Out-String | Invoke-Expression
```

要在每个新会话中都加载补全，把上面命令的输出
添加到你的 powershell 配置文件中。

```
hugo completion powershell [flags]
```

### 选项

```
-h, --help[=true|false]              help for powershell
      --no-descriptions[=true|false]   disable completion descriptions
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

- [hugo completion](https://gohugo.io/commands/hugo_completion/) - 为指定 shell 生成自动补全脚本
