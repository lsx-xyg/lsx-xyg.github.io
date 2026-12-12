---
title: "目录结构"
weight: 2
---

# 目录结构

Hugo 目录结构概览。

每个 Hugo 项目都是一个目录，其中的子目录分别贡献于内容、结构、行为和呈现。

## 项目骨架

当你创建新项目时，Hugo 会生成一个项目骨架。例如，这条命令：

```
hugo new project my-project
```

会创建如下目录结构：

```
my-project/
├── archetypes/
│   └── default.md
├── assets/
├── content/
├── data/
├── i18n/
├── layouts/
├── static/
├── themes/
└── hugo.toml         <-- 项目配置
```

根据需求，你可能希望将项目配置组织到子目录中：

```
my-project/
├── archetypes/
│   └── default.md
├── assets/
├── config/           <-- 项目配置
│   └── _default/
│       └── hugo.toml
├── content/
├── data/
├── i18n/
├── layouts/
├── static/
└── themes/
```

当你构建项目时，Hugo 会创建一个 `public` 目录，通常还会创建一个 `resources` 目录：

```
my-project/
├── archetypes/
│   └── default.md
├── assets/
├── config/
│   └── _default/
│       └── hugo.toml
├── content/
├── data/
├── i18n/
├── layouts/
├── public/       <-- 构建项目时创建
├── resources/    <-- 构建项目时创建
├── static/
└── themes/
```

## 目录

每个子目录分别贡献于内容、结构、行为或呈现。

`archetypes`
:   `archetypes` 目录包含新内容的模板。参见[详情](https://gohugo.io/content-management/archetypes/)。

`assets`
:   `assets` 目录包含通常要经过资源管线的全局资源，包括图片、CSS、Sass、JavaScript 和 TypeScript 等资源。参见[详情](https://gohugo.io/hugo-pipes/introduction/)。

`config`
:   `config` 目录包含你的项目配置，可以拆分为多个子目录和文件。对于配置很少的项目，或不需要在不同环境下有不同行为的项目，在项目根部放一个名为 `hugo.toml` 的配置文件就足够了。参见[详情](https://gohugo.io/configuration/introduction/#configuration-directory)。

`content`
:   `content` 目录包含构成项目内容的标记文件（通常是 Markdown）和页面资源。参见[详情](https://gohugo.io/content-management/organization/)。

`data`
:   `data` 目录包含用于增强内容、配置、本地化和导航的数据文件（JSON、TOML、YAML 或 XML）。参见[详情](https://gohugo.io/content-management/data-sources/)。

`i18n`
:   `i18n` 目录包含多语言项目的翻译表。参见[详情](https://gohugo.io/content-management/multilingual/)。

`layouts`
:   `layouts` 目录包含将内容、数据和资源转换为完整网站的模板。参见[详情](https://gohugo.io/templates/)。

`public`
:   `public` 目录包含已发布的网站，在运行 `hugo build` 或 `hugo server` 命令时生成。Hugo 会根据需要重新创建此目录及其内容。参见[详情](https://gohugo.io/getting-started/usage/#build-your-project)。

`resources`
:   `resources` 目录包含 Hugo 资源管线的缓存输出，在运行 `hugo build` 或 `hugo server` 命令时生成。默认情况下，此缓存目录包含 CSS 和图片。Hugo 会根据需要重新创建此目录及其内容。

`static`
:   `static` 目录包含构建项目时将被复制到 `public` 目录的文件，例如 `favicon.ico`、`robots.txt` 以及验证网站所有权的文件。在[页面包](https://gohugo.io/quick-reference/glossary/#page-bundle)和[资源管线](https://gohugo.io/hugo-pipes/introduction/)出现之前，`static` 目录也用于存放图片、CSS 和 JavaScript。

`themes`
:   `themes` 目录包含一个或多个[主题](https://gohugo.io/quick-reference/glossary/#theme)，每个主题位于各自的子目录中。

## 统一文件系统

Hugo 创建了一个[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)，允许你将两个或更多目录挂载到同一位置。例如，假设你的主目录中一个目录存放 Hugo 项目，另一个目录存放共享内容：

```
home/
└── user/
    ├── my-project/
    │   ├── content/
    │   │   ├── books/
    │   │   │   ├── _index.md
    │   │   │   ├── book-1.md
    │   │   │   └── book-2.md
    │   │   └── _index.md
    │   ├── themes/
    │   │   └── my-theme/
    │   └── hugo.toml
    └── shared-content/
        └── films/
            ├── _index.md
            ├── film-1.md
            └── film-2.md
```

你可以使用[挂载（mount）](https://gohugo.io/quick-reference/glossary/#mount)来包含共享内容。在项目配置中：

hugo.yaml

```
module:
  mounts:
  - source: content
    target: content
  - source: ../shared-content
    target: content
```

hugo.toml

```
[module]
  [[module.mounts]]
    source = 'content'
    target = 'content'
  [[module.mounts]]
    source = '../shared-content'
    target = 'content'
```

hugo.json

```
{
   "module": {
      "mounts": [
         {
            "source": "content",
            "target": "content"
         },
         {
            "source": "../shared-content",
            "target": "content"
         }
      ]
   }
}
```

定义自定义挂载会替换该[组件](https://gohugo.io/quick-reference/glossary/#component)的默认挂载。要将外部目录叠加到项目默认值之上，你必须显式地挂载两者。

挂载之后，统一文件系统具有如下结构：

```
home/
└── user/
    └── my-project/
        ├── content/
        │   ├── books/
        │   │   ├── _index.md
        │   │   ├── book-1.md
        │   │   └── book-2.md
        │   ├── films/
        │   │   ├── _index.md
        │   │   ├── film-1.md
        │   │   └── film-2.md
        │   └── _index.md
        ├── themes/
        │   └── my-theme/
        └── hugo.toml
```

当两个或更多文件共享同一路径时，最高层的版本优先。在上面的示例中，如果 `shared-content` 目录包含 `books/book-1.md`，它将被忽略，因为项目的 `content` 目录是第一（最高）层挂载。

你可以将目录挂载到 `archetypes`、`assets`、`content`、`data`、`i18n`、`layouts` 和 `static`。参见[详情](https://gohugo.io/configuration/module/#mounts)。

你还可以使用模块从 Git 仓库挂载目录。参见[详情](https://gohugo.io/hugo-modules/)。

## 符号链接

*符号链接*（也称 symlink）是一种通过其路径指向另一个文件或目录的文件。当程序跟随符号链接时，它读取或写入的是目标而非链接本身。与[*硬链接*](https://gohugo.io/quick-reference/glossary/#hard-link)不同，符号链接并不指向数据本身。如果你移动或删除目标，链接就不再有效。

不要在你的项目或其[模块](https://gohugo.io/quick-reference/glossary/#module)（包括主题）中使用符号链接，包管理器在 `node_modules` 目录中创建的除外。符号链接的行为在不同操作系统之间有所不同，而且许多工具不会显示哪些文件和目录是符号链接。在 Windows 上，Git 可能会将符号链接检出为一个包含目标路径的普通文本文件，而 Hugo 会将其当作普通文件处理。也要避免 Windows 上的目录联接（directory junction），Hugo 会将它们当作符号链接。

要将其他位置的文件或目录添加到统一文件系统，请改用挂载。为每个挂载的 `source` 使用相对路径，这样配置才能在每台计算机上工作。

Hugo 不会跟随项目或其模块中的大多数符号链接。这可以防止模块读取其自身之外的文件。Hugo 根据以下规则处理符号链接：

- 在挂载内部，Hugo 忽略作为符号链接的文件或目录，并忽略作为符号链接的目录下的所有内容。这适用于项目和每个模块。
- 在项目配置中，挂载的 `source` 可以是符号链接，也可以位于作为符号链接的目录之下。
- 在模块配置中，如果挂载的 `source` 是符号链接或位于作为符号链接的目录之下，Hugo 会忽略该挂载。对于以 `node_modules/` 开头且 Hugo 在项目的 `node_modules` 目录中找到的 `source`，Hugo 允许解析到项目内路径的符号链接（例如 pnpm 创建的那些），并忽略那些解析到项目外路径的符号链接。
- 模块的根目录（例如项目的 `themes` 目录中的某个目录）可以是符号链接。如果某个模块位于另一个模块内部（例如在模块的 `_vendor` 目录中），当该模块的根目录、或它与另一个模块根目录之间的任何目录是符号链接时，构建将失败。
- 当 Hugo 读取模块的配置文件或 `resources` 目录时，它会忽略符号链接。[`hugo mod vendor`](https://gohugo.io/commands/hugo_mod_vendor/) 命令不会复制符号链接。
- [`os.FileExists`](https://gohugo.io/functions/os/fileexists/)、[`os.ReadFile`](https://gohugo.io/functions/os/readfile/) 和 [`os.Stat`](https://gohugo.io/functions/os/stat/) 函数将符号链接视为不存在的文件。[`os.ReadDir`](https://gohugo.io/functions/os/readdir/) 函数在读取作为符号链接的目录时返回空切片。在读取其他目录时，它会包含符号链接的条目，但其他 `os` 函数将这些条目视为不存在的路径。

某些资源函数会跟随符号链接，但受 [`node.permissions.allowRead`](https://gohugo.io/configuration/security/#nodepermissionsallowread) 安全设置约束：

- [`css.PostCSS`](https://gohugo.io/functions/css/postcss/)、[`css.TailwindCSS`](https://gohugo.io/functions/css/tailwindcss/) 和 [`js.Babel`](https://gohugo.io/functions/js/babel/) 函数会运行跟随符号链接的 Node.js 工具。当 Node 权限模型启用时，如果任何允许的路径包含目标位于允许路径之外的符号链接，即使没有任何东西导入它，构建也会失败。
- [`css.Build`](https://gohugo.io/functions/css/build/)、[`css.Sass`](https://gohugo.io/functions/css/sass/)、[`js.Batch`](https://gohugo.io/functions/js/batch/) 和 [`js.Build`](https://gohugo.io/functions/js/build/) 函数在从 `assets` 目录之外（例如 `node_modules` 目录中的文件）导入文件时会跟随符号链接。如果导入的文件解析到允许路径之外的路径，构建将失败。

## 主题骨架

当你创建新主题时，Hugo 会生成一个可用的主题骨架。例如，这条命令：

```
hugo new theme my-theme
```

会创建如下目录结构（未显示子目录）：

```
my-theme/
├── archetypes/
├── assets/
├── content/
├── data/
├── i18n/
├── layouts/
├── static/
└── hugo.toml
```

使用上述统一文件系统，Hugo 将这些目录中的每一个挂载到项目中的相应位置。当两个文件具有相同路径时，项目目录中的文件优先。例如，这允许你通过将主题模板的副本放在项目目录中的相同位置来覆盖它。

如果你同时使用来自两个或更多模块的组件，并且存在路径冲突，则第一个挂载优先。
