---
title: "hugo server"
---

# hugo server

## hugo server

启动内置 Web 服务器

### 概要

Hugo 提供自己的 Web 服务器，用于构建并提供项目内容。
虽然 hugo server 性能很高，但它是一个选项有限的 Web 服务器。

`hugo server` 命令默认从磁盘写入并提供文件，但
你可以使用 `--renderToMemory` 标志渲染到内存。这在某些情况下
可能更快，但会消耗更多内存。

默认情况下，Hugo 还会监视你对文件所做的任何更改并
自动重新构建项目。随后它会实时重载所有打开的浏览器页面，
并把最新内容推送给它们。由于大多数 Hugo 项目只需几分之一秒即可构建完成，
你几乎可以即时保存并看到更改。

```
hugo server [command] [flags]
```

### 选项

```
--appendPort[=true|false]             append port to baseURL (default true)
  -b, --baseURL string                      hostname (and path) to the root, e.g. https://spf13.com/
      --bind string                         interface to which the server will bind (default "127.0.0.1")
  -D, --buildDrafts[=true|false]            include content marked as draft
  -E, --buildExpired[=true|false]           include expired content
  -F, --buildFuture[=true|false]            include content with publishdate in the future
      --cacheDir string                     filesystem path to cache directory
      --cleanDestinationDir[=true|false]    remove stale files from destination
  -c, --contentDir string                   filesystem path to content directory
      --disableBrowserError[=true|false]    do not show build errors in the browser
      --disableFastRender[=true|false]      enables full re-renders on changes
      --disableKinds strings                disable different kind of pages (home, RSS etc.)
      --disableLiveReload[=true|false]      watch without enabling live browser reload on rebuild
      --enableGitInfo[=true|false]          add Git revision, date, author, and CODEOWNERS info to the pages
      --forceSyncStatic[=true|false]        copy all files when static is changed.
      --gc[=true|false]                     enable to run some cleanup tasks (remove unused cache files) after the build
  -h, --help[=true|false]                   help for server
      --ignoreCache[=true|false]            ignore the configured file caches
  -l, --layoutDir string                    filesystem path to layout directory
      --liveReloadPort int                  port for live reloading (i.e. 443 in HTTPS proxy situations) (default -1)
      --minify[=true|false]                 minify any supported output format (HTML, XML etc.)
  -N, --navigateToChanged[=true|false]      navigate to changed content file on live browser reload
      --noChmod[=true|false]                don't sync permission mode of files
      --noHTTPCache[=true|false]            disable browser caching of pages served by the embedded web server
      --noTimes[=true|false]                don't sync modification time of files
  -O, --openBrowser[=true|false]            open the project in a browser after server startup
      --panicOnWarning[=true|false]         panic on first WARNING log
      --poll string                         set this to a poll interval, e.g --poll 700ms, to use a poll based approach to watch for file system changes
  -p, --port int                            port on which the server will listen (default 1313)
      --pprof[=true|false]                  enable the pprof server (port 8080)
      --printI18nWarnings[=true|false]      print missing translations
      --printMemoryUsage[=true|false]       print memory usage to screen at intervals
      --printPathWarnings[=true|false]      print warnings on duplicate target paths etc.
      --printUnusedTemplates[=true|false]   print warnings on unused templates.
      --renderSegments strings              named segments to render (configured in the segments config)
      --renderStaticToDisk[=true|false]     serve static files from disk and dynamic files from memory
      --templateMetrics[=true|false]        display metrics about template executions
      --templateMetricsHints[=true|false]   calculate some improvement hints when combined with --templateMetrics
  -t, --theme strings                       themes to use (located in /themes/THEMENAME/)
      --tlsAuto[=true|false]                generate and use locally-trusted certificates.
      --tlsCertFile string                  path to TLS certificate file
      --tlsKeyFile string                   path to TLS key file
      --trace file                          write trace to file (not useful in general)
  -w, --watch[=true|false]                  watch filesystem for changes and recreate as needed (default true)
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
- [hugo server trust](https://gohugo.io/commands/hugo_server_trust/) - Install the local CA in the system trust store
