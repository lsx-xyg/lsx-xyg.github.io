---
title: "hugo server trust"
---

# hugo server trust

## hugo server trust

把本地 CA 安装到系统信任存储

```
hugo server trust [flags] [args]
```

### 选项

```
-h, --help[=true|false]        help for trust
      --uninstall[=true|false]   Uninstall the local CA (but do not delete it).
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

- [hugo server](https://gohugo.io/commands/hugo_server/) - 启动内置 Web 服务器
