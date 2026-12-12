---
title: "构建"
weight: 3
---

# 配置构建

配置全局构建选项。

这是默认配置：

hugo.

yaml

toml

json

```
build:
  buildStats:
    disableClasses: false
    disableIDs: false
    disableTags: false
    enable: false
  cacheBusters:
  - source: '(postcss|tailwind)\.config\.(js|mjs|cjs)'
    target: (css|styles|scss|sass)
  cleanDestinationDir:
    enable: false
    keepDirs:
    - '{**/,}.*'
    keepFiles:
    - '{**/,}.{git,gitignore,gitattributes}'
  noJSConfigInAssets: false
  useResourceCacheWhen: fallback
```

```
[build]
  noJSConfigInAssets = false
  useResourceCacheWhen = 'fallback'
  [build.buildStats]
    disableClasses = false
    disableIDs = false
    disableTags = false
    enable = false
  [[build.cacheBusters]]
    source = '(postcss|tailwind)\.config\.(js|mjs|cjs)'
    target = '(css|styles|scss|sass)'
  [build.cleanDestinationDir]
    enable = false
    keepDirs = ['{**/,}.*']
    keepFiles = ['{**/,}.{git,gitignore,gitattributes}']
```

```
{
   "build": {
      "buildStats": {
         "disableClasses": false,
         "disableIDs": false,
         "disableTags": false,
         "enable": false
      },
      "cacheBusters": [
         {
            "source": "(postcss|tailwind)\\.config\\.(js|mjs|cjs)",
            "target": "(css|styles|scss|sass)"
         }
      ],
      "cleanDestinationDir": {
         "enable": false,
         "keepDirs": [
            "{**/,}.*"
         ],
         "keepFiles": [
            "{**/,}.{git,gitignore,gitattributes}"
         ]
      },
      "noJSConfigInAssets": false,
      "useResourceCacheWhen": "fallback"
   }
}
```

`buildStats`
:   参见下面的[构建统计](https://gohugo.io/configuration/build/#build-stats)一节。

`cachebusters`
:   参见下面的[缓存清除](https://gohugo.io/configuration/build/#cache-busters)一节。

`cleanDestinationDir`
:   参见下面的[清理目标目录](https://gohugo.io/configuration/build/#clean-destination-directory)一节。

`noJSConfigInAssets`
:   （`bool`）是否禁止在 `assets` 目录中写入一个 `jsconfig.json` 文件，该文件包含运行 [`js.Build`](https://gohugo.io/functions/js/build/) 时导入的映射。此文件旨在帮助 [VS Code](https://code.visualstudio.com/) 等代码编辑器中的智能感知/导航。注意，如果你不使用 `js.Build`，则不会写入任何文件。

`useResourceCacheWhen`
:   （`string`）何时从 [`assets`](https://gohugo.io/configuration/caches/#assets) 文件缓存中读取 [`css.PostCSS`](https://gohugo.io/functions/css/postcss/) 和 [`css.Sass`](https://gohugo.io/functions/css/sass/) 函数的结果，而不是运行 PostCSS 或 Dart Sass，取值为 `never`、`fallback` 或 `always` 之一。默认为 `fallback`。

    - `never`：始终运行 PostCSS 或 Dart Sass。
    - `fallback`：仅当 Hugo 找不到 PostCSS 或 Dart Sass 可执行文件时才从文件缓存读取。
    - `always`：始终从文件缓存读取，不运行 PostCSS 或 Dart Sass。如果文件缓存不包含结果，构建会失败。

    当 Hugo 运行 PostCSS 或 Dart Sass 时，无论此设置如何，它都会把结果写入文件缓存。

## 构建统计

hugo.

yaml

toml

json

```
build:
  buildStats:
    disableClasses: false
    disableIDs: false
    disableTags: false
    enable: false
```

```
[build]
  [build.buildStats]
    disableClasses = false
    disableIDs = false
    disableTags = false
    enable = false
```

```
{
   "build": {
      "buildStats": {
         "disableClasses": false,
         "disableIDs": false,
         "disableTags": false,
         "enable": false
      }
   }
}
```

`enable`
:   （`bool`）是否在项目根目录创建 `hugo_stats.json` 文件。此文件包含渲染后 HTML 文件中每个元素的 `class` 属性、`id` 属性和标签的数组。在[移除未使用的 CSS](https://gohugo.io/functions/templates/defer/#remove-unused-css)时，用此文件作为数据源。此过程也称为修剪（pruning）、清除（purging）或摇树（tree shaking）。默认为 `false`。

`disableIDs`
:   （`bool`）是否排除 `id` 属性。默认为 `false`。

`disableTags`
:   （`bool`）是否排除元素标签。默认为 `false`。

`disableClasses`
:   （`bool`）是否排除 `class` 属性。默认为 `false`。

鉴于 CSS 清除通常仅限于生产构建，请把 `buildStats` 对象放在 [`config/production`](https://gohugo.io/configuration/introduction/#configuration-directory) 下。

Hugo 为速度而构建，在解析渲染后的 HTML 文件时，可能会出现“误报”检测，例如把非 HTML 元素识别为 HTML 元素。这些“误报”很少见且无伤大雅。

由于服务器是部分构建的，新 HTML 实体会在服务器运行时加入，但旧值直到你重启服务器或运行 `hugo build` 才会被移除。

## 缓存清除

用 `build.cachebusters` 在被监视的源文件发生变化时，使资源缓存中的特定键失效，从而触发依赖资源（如 CSS）的重建。例如，使用 [`css.TailwindCSS`](https://gohugo.io/functions/css/tailwindcss/) 函数时用这个配置：

hugo.

yaml

toml

json

```
build:
  buildStats:
    enable: true
  cachebusters:
  - source: 'assets/notwatching/hugo_stats\.json'
    target: css
  - source: '(postcss|tailwind)\.config\.js'
    target: css
module:
  mounts:
  - source: assets
    target: assets
  - disableWatch: true
    source: hugo_stats.json
    target: assets/notwatching/hugo_stats.json
security:
  exec:
    allow:
    - ^(dart-)?sass$
    - ^go$
    - ^git$
    - ^node$
    - ^postcss$
    - ^tailwindcss$
```

```
[build]
  [build.buildStats]
    enable = true
  [[build.cachebusters]]
    source = 'assets/notwatching/hugo_stats\.json'
    target = 'css'
  [[build.cachebusters]]
    source = '(postcss|tailwind)\.config\.js'
    target = 'css'
[module]
  [[module.mounts]]
    source = 'assets'
    target = 'assets'
  [[module.mounts]]
    disableWatch = true
    source = 'hugo_stats.json'
    target = 'assets/notwatching/hugo_stats.json'
[security]
  [security.exec]
    allow = ['^(dart-)?sass$', '^go$', '^git$', '^node$', '^postcss$', '^tailwindcss$']
```

```
{
   "build": {
      "buildStats": {
         "enable": true
      },
      "cachebusters": [
         {
            "source": "assets/notwatching/hugo_stats\\.json",
            "target": "css"
         },
         {
            "source": "(postcss|tailwind)\\.config\\.js",
            "target": "css"
         }
      ]
   },
   "module": {
      "mounts": [
         {
            "source": "assets",
            "target": "assets"
         },
         {
            "disableWatch": true,
            "source": "hugo_stats.json",
            "target": "assets/notwatching/hugo_stats.json"
         }
      ]
   },
   "security": {
      "exec": {
         "allow": [
            "^(dart-)?sass$",
            "^go$",
            "^git$",
            "^node$",
            "^postcss$",
            "^tailwindcss$"
         ]
      }
   }
}
```

当 [`buildStats`](https://gohugo.io/configuration/build/#buildstats) 启用时，Hugo 会在每次构建时写入一个 `hugo_stats.json` 文件，包含渲染输出中使用的类、ID 和标签。对此文件的更改会触发 CSS 的重建。参见 [`css.TailwindCSS`](https://gohugo.io/functions/css/tailwindcss/) 函数获取可运行示例。

`source`
:   （`string`）匹配相对于 Hugo 某个虚拟组件目录（通常是 `assets/...`）的文件的[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)。

`target`
:   （`string`）匹配资源缓存中当 `source` 变化时应失效的键的[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)。你可以在表达式中使用来自 `source` 的匹配正则组，如 `$1`。

## 清理目标目录

Hugo 在构建项目之前不会清除 `public` 目录。现有文件会被覆盖，但不会被删除。这种行为是有意的，可防止意外删除你在构建后添加到 `public` 目录中的文件。

因此，`public` 目录会随着时间累积过期文件。例如，删除或重命名某个内容文件后，渲染出的页面可能仍然保留；草稿、过期和未来的内容在不再符合发布条件后也可能残留。启用 `cleanDestinationDir` 可让 Hugo 在每次构建时自动移除这些过期文件。

这是默认配置：

hugo.

yaml

toml

json

```
build:
  cleanDestinationDir:
    enable: false
    keepDirs:
    - '{**/,}.*'
    keepFiles:
    - '{**/,}.{git,gitignore,gitattributes}'
```

```
[build]
  [build.cleanDestinationDir]
    enable = false
    keepDirs = ['{**/,}.*']
    keepFiles = ['{**/,}.{git,gitignore,gitattributes}']
```

```
{
   "build": {
      "cleanDestinationDir": {
         "enable": false,
         "keepDirs": [
            "{**/,}.*"
         ],
         "keepFiles": [
            "{**/,}.{git,gitignore,gitattributes}"
         ]
      }
   }
}
```

`enable`
:   [v0.167.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.167.0)
:   （`bool`）是否在构建项目之前清理 `public` 目录。Hugo 会移除 `public` 目录中在[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)的 `static` 目录中没有对应文件的每个文件和目录。这会移除过期文件，如旧的渲染页面和已删除的静态资源，以及你自己添加到 `public` 目录中的文件（如 `CNAME` 或 `_redirects` 文件）。用 [`keepDirs`](https://gohugo.io/configuration/build/#keepdirs) 和 [`keepFiles`](https://gohugo.io/configuration/build/#keepfiles) 设置保留特定目录和文件。即使项目没有静态文件，此清理也会运行。默认为 `false`。用 `--cleanDestinationDir` 命令行标志可为单次构建覆盖此设置。

`keepDirs`
:   [v0.167.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.167.0)
:   （`[]string`）一个[glob 切片](https://gohugo.io/quick-reference/glossary/#glob-slice)，匹配清理目标目录时要保留的、相对于 `public` 目录的目录。在多语言多主机项目中，模式相对于 `public` 目录中每种语言的子目录。匹配的目录及其下所有内容（包括子目录及其内容）都会被保留。默认值（如上所示）匹配名称以点开头的目录，无论它们在目录树中的何处出现。你设置的值会替换默认值而不是追加，因此若要继续保留这些目录，请包含默认模式。

`keepFiles`
:   [v0.167.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.167.0)
:   （`[]string`）一个[glob 切片](https://gohugo.io/quick-reference/glossary/#glob-slice)，匹配清理目标目录时要保留的、相对于 `public` 目录的文件。在多语言多主机项目中，模式相对于 `public` 目录中每种语言的子目录。默认值（如上所示）匹配 `.git`、`.gitignore` 和 `.gitattributes` 文件，无论它们在目录树中的何处出现。你设置的值会替换默认值而不是追加，因此若要继续保留这些文件，请包含默认模式。
