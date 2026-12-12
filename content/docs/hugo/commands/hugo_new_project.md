---
title: "hugo new project"
---

# hugo new project

## hugo new project

创建新项目

### 概要

在指定路径创建一个新项目。

```
hugo new project [path] [flags]
```

### 选项

```
-f, --force[=true|false]   init inside non-empty directory
      --format string        preferred file format (toml, yaml or json) (default "toml")
  -h, --help[=true|false]    help for project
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

- [hugo new](https://gohugo.io/commands/hugo_new/) - 创建新内容
