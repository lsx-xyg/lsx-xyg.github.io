---
title: "hugo"
---

# hugo

## hugo

构建你的项目

### 概要

hugo 是主命令，用于构建你的 Hugo 项目。

Hugo 是一个快速而灵活的静态站点生成器，
由 spf13 及朋友们用 Go 语言满怀热爱地打造。

完整文档见 <https://gohugo.io/>。

```
hugo [flags]
```

### 选项

```
-b, --baseURL string                      hostname (and path) to the root, e.g. https://spf13.com/
  -D, --buildDrafts[=true|false]            include content marked as draft
  -E, --buildExpired[=true|false]           include expired content
  -F, --buildFuture[=true|false]            include content with publishdate in the future
      --cacheDir string                     filesystem path to cache directory
      --cleanDestinationDir[=true|false]    remove stale files from destination
      --clock string                        set the clock used by Hugo, e.g. --clock 2021-11-06T22:30:00.00+09:00
      --config string                       config file (default is hugo.yaml|json|toml)
      --configDir string                    config dir (default "config")
  -c, --contentDir string                   filesystem path to content directory
  -d, --destination string                  filesystem path to write files to
      --disableKinds strings                disable different kind of pages (home, RSS etc.)
      --enableGitInfo[=true|false]          add Git revision, date, author, and CODEOWNERS info to the pages
  -e, --environment string                  build environment
      --forceSyncStatic[=true|false]        copy all files when static is changed.
      --gc[=true|false]                     enable to run some cleanup tasks (remove unused cache files) after the build
  -h, --help[=true|false]                   help for hugo
      --ignoreCache[=true|false]            ignore the configured file caches
      --ignoreVendorPaths string            ignores any _vendor for module paths matching the given Glob pattern
  -l, --layoutDir string                    filesystem path to layout directory
      --logLevel string                     log level (debug|info|warn|error)
      --minify[=true|false]                 minify any supported output format (HTML, XML etc.)
      --noBuildLock[=true|false]            don't create .hugo_build.lock file
      --noChmod[=true|false]                don't sync permission mode of files
      --noTimes[=true|false]                don't sync modification time of files
      --panicOnWarning[=true|false]         panic on first WARNING log
      --poll string                         set this to a poll interval, e.g --poll 700ms, to use a poll based approach to watch for file system changes
      --printI18nWarnings[=true|false]      print missing translations
      --printMemoryUsage[=true|false]       print memory usage to screen at intervals
      --printPathWarnings[=true|false]      print warnings on duplicate target paths etc.
      --printUnusedTemplates[=true|false]   print warnings on unused templates.
      --quiet[=true|false]                  build in quiet mode
      --renderSegments strings              named segments to render (configured in the segments config)
  -M, --renderToMemory[=true|false]         render to memory (mostly useful when running the server)
  -s, --source string                       filesystem path to read files relative from
      --templateMetrics[=true|false]        display metrics about template executions
      --templateMetricsHints[=true|false]   calculate some improvement hints when combined with --templateMetrics
  -t, --theme strings                       themes to use (located in /themes/THEMENAME/)
      --themesDir string                    filesystem path to themes directory
      --trace file                          write trace to file (not useful in general)
  -w, --watch[=true|false]                  watch filesystem for changes and recreate as needed
```

### 另请参见

- [hugo build](https://gohugo.io/commands/hugo_build/) - 构建你的项目
- [hugo completion](https://gohugo.io/commands/hugo_completion/) - 为指定 shell 生成自动补全脚本
- [hugo config](https://gohugo.io/commands/hugo_config/) - 显示项目配置
- [hugo convert](https://gohugo.io/commands/hugo_convert/) - 把 front matter 转换为另一种格式
- [hugo deploy](https://gohugo.io/commands/hugo_deploy/) - 把你的项目部署到云服务商
- [hugo env](https://gohugo.io/commands/hugo_env/) - 显示版本和环境信息
- [hugo gen](https://gohugo.io/commands/hugo_gen/) - 生成文档与语法高亮样式
- [hugo import](https://gohugo.io/commands/hugo_import/) - 从其他系统导入项目
- [hugo list](https://gohugo.io/commands/hugo_list/) - 列出内容
- [hugo mod](https://gohugo.io/commands/hugo_mod/) - 管理模块
- [hugo new](https://gohugo.io/commands/hugo_new/) - 创建新内容
- [hugo server](https://gohugo.io/commands/hugo_server/) - 启动内置 Web 服务器
- [hugo version](https://gohugo.io/commands/hugo_version/) - 显示版本
