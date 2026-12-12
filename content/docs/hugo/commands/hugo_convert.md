---
title: "hugo convert"
---

# hugo convert

## hugo convert

把 front matter 转换为另一种格式

### 概要

把 front matter 转换为另一种格式。

更多信息请参阅 convert 的子命令 toJSON、toTOML 和 toYAML。

### 选项

```
-h, --help[=true|false]     help for convert
  -o, --output string         filesystem path to write files to
      --unsafe[=true|false]   enable less safe operations, please backup first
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
- [hugo convert toJSON](https://gohugo.io/commands/hugo_convert_tojson/) - 把 front matter 转换为 JSON
- [hugo convert toTOML](https://gohugo.io/commands/hugo_convert_totoml/) - 把 front matter 转换为 TOML
- [hugo convert toYAML](https://gohugo.io/commands/hugo_convert_toyaml/) - 把 front matter 转换为 YAML
