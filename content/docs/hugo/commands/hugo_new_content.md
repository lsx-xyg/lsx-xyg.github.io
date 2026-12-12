---
title: "hugo new content"
---

# hugo new content

## hugo new content

创建新内容

### 概要

创建一个新的内容文件，并自动设置日期和标题。
它会根据所提供的路径推断要创建哪种类型的文件。

你也可以通过 `-k KIND` 指定类型。

如果你的主题或项目中提供了原型（archetype），则会使用它们。

请确保在项目根目录下运行此命令。

```
hugo new content [path] [flags]
```

### 选项

```
-b, --baseURL string           hostname (and path) to the root, e.g. https://spf13.com/
      --cacheDir string          filesystem path to cache directory
  -c, --contentDir string        filesystem path to content directory
      --editor string            edit new content with this editor, if provided
  -f, --force[=true|false]       overwrite file if it already exists
  -h, --help[=true|false]        help for content
  -k, --kind string              content type to create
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

- [hugo new](https://gohugo.io/commands/hugo_new/) - 创建新内容
