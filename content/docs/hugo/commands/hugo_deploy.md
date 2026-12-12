---
title: "hugo deploy"
---

toYAML 把 content 目录中的所有 front matter
转换为使用 YAML 格式。

## hugo deploy

把你的项目部署到云服务商

### 概要

把你的项目部署到云服务商

详见 <https://gohugo.io/host-and-deployment/hugo-deploy/> 获取详细文档。

```
hugo deploy [flags] [args]
```

### 选项

```
--confirm[=true|false]         ask for confirmation before making changes to the target
      --dryRun[=true|false]          dry run
      --force[=true|false]           force upload of all files
  -h, --help[=true|false]            help for deploy
      --invalidateCDN[=true|false]   invalidate the CDN cache listed in the deployment target (default true)
      --maxDeletes int               maximum # of files to delete, or -1 to disable (default 256)
      --target string                target deployment from deployments section in config file; defaults to the first one
      --workers int                  number of workers to transfer files. defaults to 10 (default 10)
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
