---
title: "使用模块"
weight: 2
---

# 使用模块

使用模块来管理站点的内容、布局、表现和行为。

要使用模块，必须安装 [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) 和 [Go](https://go.dev/doc/install)。

## 简介

*模块*（module）是一个打包好的[*组件*](https://gohugo.io/quick-reference/glossary/#component)组合，其中可以包含[*原型*](https://gohugo.io/quick-reference/glossary/#archetype)、资源、内容、数据、模板、[翻译表](https://gohugo.io/quick-reference/glossary/#translation-table)和静态文件。模块可以是一个[*主题*](https://gohugo.io/quick-reference/glossary/#theme)、一个完整的项目，或者是一个或多个组件的较小集合。

- 模块可以按任意组合或顺序导入。
- 模块导入是递归的：导入模块 A 可能触发模块 B 的导入，依此类推。
- 模块可以提供配置文件和目录，但需遵守文档[合并配置设置](https://gohugo.io/configuration/introduction/#merge-configuration-settings)一节中描述的约束。
- 可以挂载外部目录（包括来自非 Hugo 项目的目录），以创建[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)。

## 导入

要导入模块，先把项目本身初始化为一个模块。例如：

```
hugo mod init github.com/user/project
```

这会在项目根目录生成一个 [`go.mod`](https://go.dev/ref/mod#go-mod-file) 文件。

模块名是唯一标识符，而非托管要求。使用 `github.com/user/project` 这样的名字是一种常见约定，但并不意味着你必须使用 Git 或把代码托管在 GitHub 上。如果你不打算让别人把你的项目作为模块导入，可以用任何你喜欢的名字。例如，运行初始化命令时可以用 `my-project` 这样的简单名字。

然后在项目配置中定义一个或多个导入。下面这个人为构造的例子导入了三个模块，每个都包含自定义短代码：

hugo.

yaml

toml

json

```
module:
  imports:
  - path: shortcodes-a
  - path: /home/user/shortcodes-b
  - path: github.com/user/shortcodes-c
```

```
[module]
  [[module.imports]]
    path = 'shortcodes-a'
  [[module.imports]]
    path = '/home/user/shortcodes-b'
  [[module.imports]]
    path = 'github.com/user/shortcodes-c'
```

```
{
   "module": {
      "imports": [
         {
            "path": "shortcodes-a"
         },
         {
            "path": "/home/user/shortcodes-b"
         },
         {
            "path": "github.com/user/shortcodes-c"
         }
      ]
   }
}
```

导入优先级是从上到下。例如，如果 `shortcodes-a`、`shortcodes-b` 和 `shortcodes-c` 各自定义了一个 `image` 短代码，那么 `shortcodes-a` 中的 `image` 短代码会生效。

如果多个模块包含路径相同的数据文件或[翻译表](https://gohugo.io/quick-reference/glossary/#translation-table)，数据会按从上到下的优先级深度合并。

当你构建项目时，Hugo 会：

1. 下载模块
2. 缓存它们以供将来使用
3. 在项目根目录生成 [`go.sum`](https://go.dev/ref/mod#go-sum-files) 文件

详情参见[配置模块导入](https://gohugo.io/configuration/module/#imports)。

## 更新

当你导入模块时，Hugo 会在项目根目录创建 `go.mod` 和 `go.sum` 文件，存储版本和校验和数据。清除模块缓存并重新构建会重新下载 `go.mod` 文件中指定的最初导入的模块版本，从而确保构建一致。模块可以按需更新到其他版本。

要把某个模块更新到最新版本：

```
hugo mod get -u github.com/user/shortcodes-c
```

要把某个模块更新到指定版本：

```
hugo mod get -u github.com/user/shortcodes-c@v0.42.0
```

要把所有模块更新到最新版本：

```
hugo mod get -u
```

要以递归方式把所有模块更新到最新版本：

```
hugo mod get -u ./...
```

## 锁定

要把某个导入锁定到指定版本，请在项目配置中设置其 [`version`](https://gohugo.io/configuration/module/#version)。例如：

hugo.

yaml

toml

json

```
module:
  imports:
  - path: github.com/user/shortcodes-c
    version: v1.2.3
```

```
[module]
  [[module.imports]]
    path = 'github.com/user/shortcodes-c'
    version = 'v1.2.3'
```

```
{
   "module": {
      "imports": [
         {
            "path": "github.com/user/shortcodes-c",
            "version": "v1.2.3"
         }
      ]
   }
}
```

当你锁定某个导入时，Hugo 会直接下载所请求的版本，而 `hugo mod get` 命令会忽略该导入。要更改版本，请编辑项目配置。

版本可以是任意[版本查询](https://go.dev/ref/mod#version-queries)，包括：

- 语义化版本，如 `v1.2.3`
- 版本前缀，如 `v1.2`
- 比较表达式，如 `>=v1.2.0`
- 字符串 `latest`
- 分支名，如 `main`
- 提交哈希

尽可能使用语义化版本，这样 Hugo 可以缓存模块，而不必在每次构建项目时重新下载。如果模块的 Git 标签不是有效的语义化版本（如 `v8.0`），请改为锁定提交哈希。

对于主版本 2 及更高版本，如果模块有 `go.mod` 文件，模块路径必须以主版本结尾，且版本必须与之匹配。例如：

hugo.

yaml

toml

json

```
module:
  imports:
  - path: github.com/user/theme/v3
    version: v3.0.0
```

```
[module]
  [[module.imports]]
    path = 'github.com/user/theme/v3'
    version = 'v3.0.0'
```

```
{
   "module": {
      "imports": [
         {
            "path": "github.com/user/theme/v3",
            "version": "v3.0.0"
         }
      ]
   }
}
```

要列出某个模块可用的版本，用模块路径运行 `go list -m -versions`：

```
go list -m -versions github.com/user/theme/v3
```

你可以多次导入同一个模块，把每次导入锁定到不同版本，并把每个版本挂载到不同位置。一种常见模式是让当前版本不锁定，以便用 `hugo mod get` 更新它，而锁定较旧的版本。例如，下面这个配置把模块的当前版本挂载到 `content` 目录，把 0.1.0 版本挂载到 `content/v1` 目录：

hugo.

yaml

toml

json

```
module:
  imports:
  - path: github.com/user/content
  - mounts:
    - source: content
      target: content/v1
    path: github.com/user/content
    version: v0.1.0
```

```
[module]
  [[module.imports]]
    path = 'github.com/user/content'
  [[module.imports]]
    path = 'github.com/user/content'
    version = 'v0.1.0'
    [[module.imports.mounts]]
      source = 'content'
      target = 'content/v1'
```

```
{
   "module": {
      "imports": [
         {
            "path": "github.com/user/content"
         },
         {
            "mounts": [
               {
                  "source": "content",
                  "target": "content/v1"
               }
            ],
            "path": "github.com/user/content",
            "version": "v0.1.0"
         }
      ]
   }
}
```

## 整理

要从 `go.mod` 和 `go.sum` 文件中移除未使用的条目：

```
hugo mod tidy
```

## 缓存

Hugo 会缓存模块，以避免构建期间重复下载。默认情况下，这些模块存储在 [`cacheDir`](https://gohugo.io/configuration/all/#cachedir) 内的 `modules` 目录中。

要清理当前项目的模块缓存：

```
hugo mod clean
```

要清理所有项目的模块缓存：

```
hugo mod clean --all
```

关于缓存位置和清除的详情，参见[配置文件缓存](https://gohugo.io/configuration/caches/)。

## Vendor

*vendor*（动词）是指把第三方依赖的源代码包含到你自己项目的仓库中，而不是在需要时从外部包管理器下载。

当你 vendor 依赖时，你会把它们从临时缓存复制到你提交到版本控制系统的专用目录中。

vendor 一个模块会带来上述好处，并允许你本地检查它的[组件](https://gohugo.io/quick-reference/glossary/#component)。

```
hugo mod vendor
```

该命令创建一个 `_vendor` 目录，其中包含所有导入模块的副本，用于后续构建。注意：

- `hugo mod vendor` 命令可以在任意模块树层级运行。
- `themes` 目录中的模块不会被 vendor。
- 该命令不会复制[符号链接](https://gohugo.io/getting-started/directory-structure/#symbolic-links)。
- `--ignoreVendorPaths` 标志允许你从特定命令中排除匹配某种[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)的已 vendor 模块。

不要直接修改 `_vendor` 目录中的文件，而是在项目根目录中创建一个具有相同相对路径的对应文件来覆盖它们。

要移除已 vendor 的模块，删除 `_vendor` 目录即可。

## Replace

对于本地模块开发，在 `go.mod` 中使用指向本地目录的 `replace` 指令：

```
replace github.com/user/module => /home/user/projects/module
```

在 `hugo serve` 运行时，此更改会触发配置重新加载，并把本地目录加入监视列表。或者，通过项目配置中的 [`replacements`](https://gohugo.io/configuration/module/#replacements) 参数来配置替换。

## Workspace

*工作区*（workspace）是磁盘上一组[*模块*](https://gohugo.io/quick-reference/glossary/#module)的集合。

工作区简化了带模块的站点的本地开发。创建一个 `.work` 文件来定义工作区，并通过 [`workspace`](https://gohugo.io/configuration/module/#workspace) 配置设置或 `HUGO_MODULE_WORKSPACE` 环境变量来激活它。

`.work` 文件示例：

```
go 1.27

use .
use ../my-hugo-module
```

用 `use` 指令列出模块路径，包括主项目（`.`）。启用工作区启动 Hugo 服务器：

```
HUGO_MODULE_WORKSPACE=hugo.work hugo server --ignoreVendorPaths "**"
```

`--ignoreVendorPaths` 标志用于忽略已 vendor 的依赖（如适用），它支持对工作区内的本地编辑进行实时重新加载。

## Graph

要生成[依赖图](https://gohugo.io/quick-reference/glossary/#dependency-graph)（包括 vendor、模块替换和禁用模块信息），在目标模块目录中执行 `hugo mod graph`。例如：

```
$ hugo mod graph

github.com/bep/my-modular-site github.com/bep/hugotestmods/mymounts@v1.2.0
github.com/bep/my-modular-site github.com/bep/hugotestmods/mypartials@v1.0.7
github.com/bep/hugotestmods/mypartials@v1.0.7 github.com/bep/hugotestmods/myassets@v1.0.4
github.com/bep/hugotestmods/mypartials@v1.0.7 github.com/bep/hugotestmods/myv2@v1.0.0
DISABLED github.com/bep/my-modular-site github.com/spf13/hyde@v0.0.0-20190427180251-e36f5799b396
github.com/bep/my-modular-site github.com/bep/hugo-fresh@v1.0.1
github.com/bep/my-modular-site in-themesdir
```

## Mounts

导入的模块会自动把它们的组件目录挂载到 Hugo 的[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)。你也可以手动把任意目录（包括来自非 Hugo 项目的目录）挂载到组件目录。

详情参见[配置模块挂载](https://gohugo.io/configuration/module/#mounts)。
