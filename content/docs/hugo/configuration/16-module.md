---
title: "模块"
weight: 16
---

# 配置模块

配置模块。

要使用模块，你必须安装 [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) 和 [Go](https://go.dev/doc/install)。

## 顶层设置

这是默认配置：

hugo.

yaml

toml

json

```
module:
  noProxy: none
  noVendor: ''
  private: '*.*'
  proxy: direct
  vendorClosest: false
  workspace: 'off'
```

```
[module]
  noProxy = 'none'
  noVendor = ''
  private = '*.*'
  proxy = 'direct'
  vendorClosest = false
  workspace = 'off'
```

```
{
   "module": {
      "noProxy": "none",
      "noVendor": "",
      "private": "*.*",
      "proxy": "direct",
      "vendorClosest": false,
      "workspace": "off"
   }
}
```

`auth`
:   **v0.144.0 新增**
:   （`string`）在执行模块操作的 Go 命令时配置 `GOAUTH`。这是一个以分号分隔的认证命令列表，用于 go-import 与 HTTPS 模块镜像的交互。这对私有仓库很有用。更多信息参见 `go help goauth`。

`noProxy`
:   （`string`）以逗号分隔的 [glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)列表，匹配不应使用[已配置代理服务器](#proxy)的路径。

`noVendor`
:   （`string`）匹配在 vendor 时要跳过的模块路径的 [glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。

`private`
:   （`string`）以逗号分隔的 [glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)列表，匹配应被视为私有的路径。

`proxy`
:   （`string`）用于下载远程模块的代理服务器。默认为 `direct`，即 `git clone` 之类的方式。

`replacements`
:   （`string`）主要用于本地模块开发，是以逗号分隔的"模块路径 → 目录"映射列表。路径可以是绝对路径，也可以是相对于 `themesDir` 的路径。Hugo 只从项目配置中应用此设置，在模块中定义时会被忽略。

    hugo.

    yaml

    toml

    json

```
module:
  replacements: github.com/user/theme -> ../..,github.com/user/shortcodes -> /some/path
```

```
[module]
  replacements = 'github.com/user/theme -> ../..,github.com/user/shortcodes -> /some/path'
```

```
{
   "module": {
      "replacements": "github.com/user/theme -\u003e ../..,github.com/user/shortcodes -\u003e /some/path"
   }
}
```

`vendorClosest`
:   （`bool`）是否选择距离使用方最近的 vendored 模块。默认行为是选择第一个。注意，给定模块路径仍然只能有一个依赖，因此一旦被使用就不能重定义。默认为 `false`。

`workspace`
:   （`string`）要使用的 Go workspace 文件，可以是绝对路径，也可以是相对于当前工作目录的路径。启用它会激活 Go workspace 模式，需要 Go 1.18 或更高版本。默认为 `off`。

你也可以使用环境变量来设置上述任意一项。例如：

```
export HUGO_MODULE_PROXY="https://proxy.example.org"
export HUGO_MODULE_REPLACEMENTS="github.com/user/theme -> ../.."
export HUGO_MODULE_WORKSPACE="/my/hugo.work"
```

## Hugo 版本

你可以在 `module` 段中为模块指定所需的 Hugo 版本。这样，如果用户的 Hugo 版本不兼容，他们就会收到警告。

这是默认配置：

hugo.

yaml

toml

json

```
module:
  hugoVersion:
    extended: false
    max: ''
    min: ''
```

```
[module]
  [module.hugoVersion]
    extended = false
    max = ''
    min = ''
```

```
{
   "module": {
      "hugoVersion": {
         "extended": false,
         "max": "",
         "min": ""
      }
   }
}
```

你可以省略上述任意设置。

`extended`
:   **v0.153.0 已废弃**
:   （`bool`）此设置无效。

`max`
:   （`string`）支持的最高 Hugo 版本，例如 `0.153.0`。

`min`
:   （`string`）支持的最低 Hugo 版本，例如 `0.102.0`。

## 导入（imports）

hugo.

yaml

toml

json

```
module:
  imports:
  - disable: false
    ignoreConfig: false
    ignoreImports: false
    path: github.com/user/shortcodes
  - path: my-shortcodes
```

```
[module]
  [[module.imports]]
    disable = false
    ignoreConfig = false
    ignoreImports = false
    path = 'github.com/user/shortcodes'
  [[module.imports]]
    path = 'my-shortcodes'
```

```
{
   "module": {
      "imports": [
         {
            "disable": false,
            "ignoreConfig": false,
            "ignoreImports": false,
            "path": "github.com/user/shortcodes"
         },
         {
            "path": "my-shortcodes"
         }
      ]
   }
}
```

`disable`
:   （`bool`）是否禁用该模块但在 `go.*` 文件中保留版本信息。默认为 `false`。

`ignoreConfig`
:   （`bool`）是否忽略模块配置文件，例如 `hugo.toml`。这也会阻止加载任何传递性模块依赖。默认为 `false`。

`ignoreImports`
:   （`bool`）是否忽略模块导入。默认为 `false`。

`noMounts`
:   （`bool`）是否禁用此导入的目录挂载。默认为 `false`。

`noVendor`
:   （`bool`）是否禁用此导入的 vendoring。此设置仅限主项目使用。默认为 `false`。

`path`
:   （`string`）模块路径，可以是有效的 Go 模块路径（如 `github.com/user/shortcodes`），或者是存储于 `themesDir` 中的目录名。

`usePackageJSON`
:   **v0.159.0 新增**
:   （`string`）是否在 `hugo mod npm pack` 中使用该导入的 npm 依赖。取 `auto`（默认）、`always` 或 `never`。设为 `auto` 时，如果模块根目录存在 Hugo 配置文件（如 `hugo.toml`）或 `package.hugo.json` 文件，Hugo 就会启用此项。

`version`
:   **v0.150.0 新增**
:   （`string`）把导入固定到特定版本的[版本查询](https://go.dev/ref/mod#version-queries)。详见[固定模块版本](https://gohugo.io/hugo-modules/use-modules/#pin)。

## 挂载（mounts）

*挂载*（mount）是一种配置对象，它把文件路径（source）映射到 Hugo [*统一文件系统*](https://gohugo.io/quick-reference/glossary/#unified-file-system)中的[*组件*](https://gohugo.io/quick-reference/glossary/#component)路径（target）。

如果你定义了一个或多个挂载来把文件系统路径映射到组件路径，就不要再使用这些旧版配置项：`archetypeDir`、`assetDir`、`contentDir`、`dataDir`、`i18nDir`、`layoutDir` 或 `staticDir`。

### 默认挂载

在项目配置中为某个组件定义挂载，会移除该组件的默认挂载。

在模块配置中，或在项目配置中对应的模块导入里定义一个或多个挂载，会移除该模块的**所有**默认挂载。这让你可以精确控制 Hugo 从模块中使用哪些文件。

如果你仍然需要某些默认挂载，必须在添加新挂载的同时显式加上它们。

以下是默认挂载：

hugo.

yaml

toml

json

```
module:
  mounts:
  - disableWatch: false
    files: null
    sites:
      complements:
        languages: null
        roles: null
        versions: null
      matrix:
        languages: null
        roles: null
        versions: null
    source: content
    target: content
  - disableWatch: false
    files: null
    sites:
      complements:
        languages: null
        roles: null
        versions: null
      matrix:
        languages: null
        roles: null
        versions: null
    source: data
    target: data
  - disableWatch: false
    files: null
    sites:
      complements:
        languages: null
        roles: null
        versions: null
      matrix:
        languages: null
        roles: null
        versions: null
    source: layouts
    target: layouts
  - disableWatch: false
    files: null
    sites:
      complements:
        languages: null
        roles: null
        versions: null
      matrix:
        languages: null
        roles: null
        versions: null
    source: i18n
    target: i18n
  - disableWatch: false
    files: null
    sites:
      complements:
        languages: null
        roles: null
        versions: null
      matrix:
        languages: null
        roles: null
        versions: null
    source: archetypes
    target: archetypes
  - disableWatch: false
    files: null
    sites:
      complements:
        languages: null
        roles: null
        versions: null
      matrix:
        languages: null
        roles: null
        versions: null
    source: assets
    target: assets
  - disableWatch: false
    files: null
    sites:
      complements:
        languages: null
        roles: null
        versions: null
      matrix:
        languages: null
        roles: null
        versions: null
    source: static
    target: static
```

```
[module]
  [[module.mounts]]
    disableWatch = false
    source = 'content'
    target = 'content'
    [module.mounts.sites]
      [module.mounts.sites.complements]
      [module.mounts.sites.matrix]
  [[module.mounts]]
    disableWatch = false
    source = 'data'
    target = 'data'
    [module.mounts.sites]
      [module.mounts.sites.complements]
      [module.mounts.sites.matrix]
  [[module.mounts]]
    disableWatch = false
    source = 'layouts'
    target = 'layouts'
    [module.mounts.sites]
      [module.mounts.sites.complements]
      [module.mounts.sites.matrix]
  [[module.mounts]]
    disableWatch = false
    source = 'i18n'
    target = 'i18n'
    [module.mounts.sites]
      [module.mounts.sites.complements]
      [module.mounts.sites.matrix]
  [[module.mounts]]
    disableWatch = false
    source = 'archetypes'
    target = 'archetypes'
    [module.mounts.sites]
      [module.mounts.sites.complements]
      [module.mounts.sites.matrix]
  [[module.mounts]]
    disableWatch = false
    source = 'assets'
    target = 'assets'
    [module.mounts.sites]
      [module.mounts.sites.complements]
      [module.mounts.sites.matrix]
  [[module.mounts]]
    disableWatch = false
    source = 'static'
    target = 'static'
    [module.mounts.sites]
      [module.mounts.sites.complements]
      [module.mounts.sites.matrix]
```

```
{
   "module": {
      "mounts": [
         {
            "disableWatch": false,
            "files": null,
            "sites": {
               "complements": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               },
               "matrix": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               }
            },
            "source": "content",
            "target": "content"
         },
         {
            "disableWatch": false,
            "files": null,
            "sites": {
               "complements": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               },
               "matrix": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               }
            },
            "source": "data",
            "target": "data"
         },
         {
            "disableWatch": false,
            "files": null,
            "sites": {
               "complements": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               },
               "matrix": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               }
            },
            "source": "layouts",
            "target": "layouts"
         },
         {
            "disableWatch": false,
            "files": null,
            "sites": {
               "complements": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               },
               "matrix": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               }
            },
            "source": "i18n",
            "target": "i18n"
         },
         {
            "disableWatch": false,
            "files": null,
            "sites": {
               "complements": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               },
               "matrix": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               }
            },
            "source": "archetypes",
            "target": "archetypes"
         },
         {
            "disableWatch": false,
            "files": null,
            "sites": {
               "complements": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               },
               "matrix": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               }
            },
            "source": "assets",
            "target": "assets"
         },
         {
            "disableWatch": false,
            "files": null,
            "sites": {
               "complements": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               },
               "matrix": {
                  "languages": null,
                  "roles": null,
                  "versions": null
               }
            },
            "source": "static",
            "target": "static"
         }
      ]
   }
}
```

`source`
:   （`string`）挂载的源目录。对于主项目，它可以是相对于项目的路径或绝对路径，也可以是[符号链接](https://gohugo.io/getting-started/directory-structure/#symbolic-links)。对于其他模块，它必须相对于模块根目录，且不能解析到模块之外的路径。
    **v0.152.2 新增**

    例外是以 `node_modules/` 开头的路径。当模块挂载这样的路径时，Hugo 会先在模块内查找，然后在项目根目录下查找。这允许模块使用安装在项目中的 npm 包。例如：

    hugo.

    yaml

    toml

    json

```
module:
  mounts:
  - source: node_modules/bootstrap
    target: assets/vendor/bootstrap
```

```
[module]
  [[module.mounts]]
    source = 'node_modules/bootstrap'
    target = 'assets/vendor/bootstrap'
```

```
{
   "module": {
      "mounts": [
         {
            "source": "node_modules/bootstrap",
            "target": "assets/vendor/bootstrap"
         }
      ]
   }
}
```

    对于主项目之外的模块，如果源是符号链接，或位于一个本身是符号链接的目录之下，Hugo 会忽略该挂载。对于以 `node_modules/` 开头、且 Hugo 在项目根目录下找到的路径，Hugo 允许那些解析到项目内路径的符号链接（例如 pnpm 创建的链接），并忽略那些解析到项目外路径的链接。

`target`
:   （`string`）挂载在 Hugo [统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)中的位置。它必须以 Hugo 的某个[组件](https://gohugo.io/quick-reference/glossary/#component)目录开头：archetypes、assets、content、data、i18n、layouts 或 static。例如 `content/blog`。

`disableWatch`
:   （`bool`）是否在监视模式下禁用对此挂载的监视。默认为 `false`。

`excludeFiles`
:   **v0.153.0 已废弃**
:   请改用 [`files`](#files) 设置。

`files`
:   **v0.153.0 新增**
:   （`[]string`）定义要包含或排除的文件的 [glob 切片](https://gohugo.io/quick-reference/glossary/#glob-slice)。

`includeFiles`
:   **v0.153.0 已废弃**
:   请改用 [`files`](#files) 设置。

`lang`
:   **v0.153.0 已废弃**
:   请改用 [`sites`](#sites) 设置。

`sites`
:   **v0.153.0 新增**
:   （`map`）用于为该挂载定义[站点矩阵](https://gohugo.io/quick-reference/glossary/#sites-matrix)和[站点补集](https://gohugo.io/quick-reference/glossary/#sites-complements)的映射。与 `content`、`layouts` 挂载相关，在多主机模式下也与 `static` 挂载相关。对于 `static` 和 `layouts`，只支持 `matrix` 关键字。

### 示例

hugo.

yaml

toml

json

```
module:
  mounts:
  - files:
    - '! docs/*'
    source: content
    target: content
  - source: node_modules
    target: assets
  - source: assets
    target: assets
```

```
[module]
  [[module.mounts]]
    files = ['! docs/*']
    source = 'content'
    target = 'content'
  [[module.mounts]]
    source = 'node_modules'
    target = 'assets'
  [[module.mounts]]
    source = 'assets'
    target = 'assets'
```

```
{
   "module": {
      "mounts": [
         {
            "files": [
               "! docs/*"
            ],
            "source": "content",
            "target": "content"
         },
         {
            "source": "node_modules",
            "target": "assets"
         },
         {
            "source": "assets",
            "target": "assets"
         }
      ]
   }
}
```
