---
title: "hugo import jekyll"
---

# hugo import jekyll

## hugo import jekyll

从 Jekyll 导入 Hugo 项目

### 概要

从 Jekyll 导入 Hugo 项目。

从 Jekyll 导入需要两个路径，例如 `hugo import jekyll jekyll_root_path target_path`。

```
hugo import jekyll [flags] [args]
```

### 选项

```
--force[=true|false]   allow import into non-empty target directory
  -h, --help[=true|false]    help for jekyll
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

- [hugo import](https://gohugo.io/commands/hugo_import/) - 从其他系统导入项目
