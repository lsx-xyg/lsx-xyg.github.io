---
title: "hugo mod npm pack"
---

# hugo mod npm pack

## hugo mod npm pack

把模块的 Node.js 依赖合并到 npm 工作区

### 概要

把所有 Hugo 模块中的 Node.js 依赖合并到一个 `packages/hugoautogen` npm 工作区。

合并后的依赖写入 packages/hugoautogen/package.json，并且根 package.json
会更新一个指向 `packages/hugoautogen` 的 `workspaces` 条目。

源条目从模块根目录下的 package.hugo.json 或 package.json 中读取；若两者都存在，优先使用 package.hugo.json。

更多信息请参阅 [Node.js 依赖](https://gohugo.io/hugo-modules/nodejs-dependencies/)。

```
hugo mod npm pack [flags] [args]
```

### 选项

```
-b, --baseURL string           hostname (and path) to the root, e.g. https://spf13.com/
      --cacheDir string          filesystem path to cache directory
  -c, --contentDir string        filesystem path to content directory
  -h, --help[=true|false]        help for pack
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

- [hugo mod npm](https://gohugo.io/commands/hugo_mod_npm/) - 各种 npm 辅助命令
