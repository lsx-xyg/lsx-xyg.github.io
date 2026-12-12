---
title: "hugo convert toTOML"
---

# hugo convert toTOML

## hugo convert toTOML

把 front matter 转换为 TOML

### 概要

toTOML 把 content 目录中的所有 front matter
转换为使用 TOML 格式。

```
hugo convert toTOML [flags] [args]
```

### 选项

```
-h, --help[=true|false]   help for toTOML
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
  -o, --output string                 filesystem path to write files to
      --quiet[=true|false]            build in quiet mode
  -M, --renderToMemory[=true|false]   render to memory (mostly useful when running the server)
  -s, --source string                 filesystem path to read files relative from
      --themesDir string              filesystem path to themes directory
      --unsafe[=true|false]           enable less safe operations, please backup first
```

### 另请参见

- [hugo convert](https://gohugo.io/commands/hugo_convert/) - 把 front matter 转换为另一种格式
