---
title: "hugo mod npm"
---

# hugo mod npm

## hugo mod npm

各种 npm 辅助命令

### 概要

各种 npm（Node 包管理器）辅助命令。

```
hugo mod npm [command] [flags]
```

### 选项

```
-h, --help[=true|false]   help for npm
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
- [hugo mod npm pack](https://gohugo.io/commands/hugo_mod_npm_pack/) - Merges module Node.js dependencies into an npm workspace
