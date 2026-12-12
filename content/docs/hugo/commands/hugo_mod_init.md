---
title: "hugo mod init"
---

# hugo mod init

## hugo mod init

把当前项目初始化为 Hugo 模块

### 概要

把当前项目初始化为 Hugo 模块。
它会尝试猜测模块路径，但你也可以通过参数传入予以帮助，例如：

```
	hugo mod init github.com/gohugoio/testshortcodes

Note that Hugo Modules supports multi-module projects, so you can initialize a Hugo Module
inside a subfolder on GitHub, as one example.
```

```
hugo mod init [flags] [args]
```

### 选项

```
-b, --baseURL string           hostname (and path) to the root, e.g. https://spf13.com/
      --cacheDir string          filesystem path to cache directory
  -c, --contentDir string        filesystem path to content directory
  -h, --help[=true|false]        help for init
      --renderSegments strings   named segments to render (configured in the segments config)
  -t, --theme strings            themes to use (located in /themes/THEMENAME/)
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
