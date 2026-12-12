---
title: "配置简介"
weight: 1
---

# 配置简介

通过文件、目录和环境变量来配置你的站点。

## 通用设置与配置分类

项目配置中的每个顶层键，要么是一个**通用设置**，要么是一个**配置分类**。

通用设置是单个值。配置分类则把相关的嵌套设置归为一组。

```yaml
baseURL: https://example.org/
imaging:
  resampleFilter: lanczos
locale: en-us
params:
  subtitle: The Best Widgets on Earth
title: ABC Widgets, Inc.
```

```toml
baseURL = 'https://example.org/'
locale = 'en-us'
title = 'ABC Widgets, Inc.'
[imaging]
  resampleFilter = 'lanczos'
[params]
  subtitle = 'The Best Widgets on Earth'
```

```json
{
   "baseURL": "https://example.org/",
   "imaging": {
      "resampleFilter": "lanczos"
   },
   "locale": "en-us",
   "params": {
      "subtitle": "The Best Widgets on Earth"
   },
   "title": "ABC Widgets, Inc."
}
```

在这个例子里，`baseURL`、`locale` 和 `title` 是通用设置，而 `imaging` 和 `params` 是配置分类。

## 合理的默认值

Hugo 提供了大量配置项，但它的默认值通常已经够用。一个典型的新项目只需要定义这几项：

```yaml
baseURL: https://example.org/
locale: en-us
title: ABC Widgets, Inc.
```

```toml
baseURL = 'https://example.org/'
locale = 'en-us'
title = 'ABC Widgets, Inc.'
```

```json
{
   "baseURL": "https://example.org/",
   "locale": "en-us",
   "title": "ABC Widgets, Inc."
}
```

**只定义与默认值不同的设置。** 更小的配置文件更容易阅读、理解和调试。保持配置简洁。

> **v0.167.0 新增**

项目配置是可选的。没有[配置文件](#配置文件)或[配置目录](#配置目录)时，Hugo 会为每个设置使用默认值。例如，你可以构建一个只包含 `layouts/all.html` 模板的项目。

## 配置文件

在项目目录的根目录下创建项目配置文件，命名为 `hugo.toml`、`hugo.yaml` 或 `hugo.json`，优先级按此顺序递减。

```text
my-project/
└── hugo.toml
```

一个简单的例子：

```yaml
baseURL: https://example.org/
locale: en-us
params:
  contact:
    email: info@example.org
    phone: +1 202-555-1212
  subtitle: The Best Widgets on Earth
title: ABC Widgets, Inc.
```

```toml
baseURL = 'https://example.org/'
locale = 'en-us'
title = 'ABC Widgets, Inc.'
[params]
  subtitle = 'The Best Widgets on Earth'
  [params.contact]
    email = 'info@example.org'
    phone = '+1 202-555-1212'
```

```json
{
   "baseURL": "https://example.org/",
   "locale": "en-us",
   "params": {
      "contact": {
         "email": "info@example.org",
         "phone": "+1 202-555-1212"
      },
      "subtitle": "The Best Widgets on Earth"
   },
   "title": "ABC Widgets, Inc."
}
```

要在构建时使用不同的配置文件，使用 `--config` 标志：

```text
hugo build --config other.toml
```

组合两个或更多配置文件，优先级从左到右：

```text
hugo build --config a.toml,b.yaml,c.json
```

Hugo 按列出顺序加载文件，每个文件都会递归覆盖它前面文件中匹配的键。换句话说，对于冲突的键，**最后列出**的文件中的值生效。

各文件格式的规范见：[TOML](https://toml.io/en/latest)、[YAML](https://yaml.org/spec/) 和 [JSON](https://datatracker.ietf.org/doc/html/rfc7159)。

## 配置目录

除了单个项目配置文件，你还可以按[环境](https://gohugo.io/quick-reference/glossary/#environment)、配置分类和语言拆分配置。Hugo 先加载 `_default` 目录，再加载当前环境对应的目录，所以对于冲突的键，环境专属的值生效。例如：

```text
my-project/
└── config/
    ├── _default/
    │   ├── hugo.toml
    │   ├── menus.en.toml
    │   ├── menus.de.toml
    │   └── params.toml
    └── production/
        └── params.toml
```

配置分类包括：`HTTPCache`、`build`、`caches`、`contentTypes`、`deployment`、`frontmatter`、`imaging`、`languages`、`markup`、`mediaTypes`、`menus`、`minify`、`module`、`outputFormats`、`outputs`、`page`、`pagination`、`params`、`privacy`、`related`、`roles`、`search`、`security`、`segments`、`server`、`services`、`sitemap`、`taxonomies`、`uglyURLs` 和 `versions`。

### 省略或包含分类名

> **v0.162.0 新增**

按配置分类拆分配置时，你可以在组件文件中省略或包含分类名。例如，下面两种写法等价：

`config/_default/hugo.yaml`：

```yaml
params:
  foo: bar
```

`config/_default/params.yaml`：

```yaml
foo: bar
```

这同样适用于值是由切片组成的映射的键，例如 `menus`。例如，下面两种写法等价：

`config/_default/menus.yaml`：

```yaml
main:
- name: Home
  pageRef: /
  weight: 10
```

`config/_default/menus.yaml`：

```yaml
menus:
  main:
  - name: Home
    pageRef: /
    weight: 10
```

对于 `cascade` 和 `permalinks` 这类**纯切片类型的键**，则必须包含分类名。例如：

`config/_default/cascade.yaml`：

```yaml
cascade:
- params:
    color: red
  target:
    path: /articles/**
```

只有当分类是该文件中唯一的键，并且与文件的基本名匹配时，Hugo 才会"解包"这个分类。

### 递归解析

Hugo 会递归解析 `config` 目录，允许你把文件组织到子目录中。例如：

```text
my-project/
└── config/
    └── _default/
        ├── navigation/
        │   ├── menus.de.toml
        │   └── menus.en.toml
        └── hugo.toml
```

### 完整示例

```text
my-project/
└── config/
    ├── _default/
    │   ├── hugo.toml
    │   ├── menus.en.toml
    │   ├── menus.de.toml
    │   └── params.toml
    ├── production/
    │   ├── hugo.toml
    │   └── params.toml
    └── staging/
        ├── hugo.toml
        └── params.toml
```

考虑上面的结构，当运行 `hugo build --environment staging` 时，Hugo 会使用 `config/_default` 中的每一个设置，然后用 `staging` 中的设置覆盖匹配的键。

让我们通过一个例子来更好地理解。假设你为网站使用 Google Analytics，这需要在项目配置中指定一个 [Google 标记 ID](https://support.google.com/tagmanager/answer/12326985?hl=en)：

```yaml
services:
  googleAnalytics:
    ID: G-XXXXXXXXX
```

```toml
[services]
  [services.googleAnalytics]
    ID = 'G-XXXXXXXXX'
```

```json
{
   "services": {
      "googleAnalytics": {
         "ID": "G-XXXXXXXXX"
      }
   }
}
```

现在考虑以下场景：

1. 运行 `hugo server` 时你不想加载分析代码。
2. 你希望生产环境和预发环境使用不同的 Google 标记 ID。例如：
   - `G-PPPPPPPPP` 用于生产环境
   - `G-SSSSSSSSS` 用于预发环境

要满足这些需求，按如下方式配置站点：

1. `config/_default/hugo.toml`

   - 不包含 `services.googleAnalytics` 段。这样可以防止运行 `hugo server` 时加载分析代码。
   - 默认情况下，运行 `hugo server` 时 Hugo 会把 `environment` 设为 `development`。在没有 `config/development` 目录的情况下，Hugo 使用 `config/_default` 目录。

2. `config/production/hugo.toml`

   - 只包含这一段：

     ```yaml
     services:
       googleAnalytics:
         ID: G-PPPPPPPPP
     ```

   - 你不需要在这个文件里包含其他参数。只包含生产环境专属的参数。Hugo 会用这些参数覆盖默认配置。
   - 默认情况下，运行 `hugo build` 时 Hugo 会把 `environment` 设为 `production`。分析代码使用 `G-PPPPPPPPP` 标记 ID。

3. `config/staging/hugo.toml`

   - 只包含这一段：

     ```yaml
     services:
       googleAnalytics:
         ID: G-SSSSSSSSS
     ```

   - 你不需要在这个文件里包含其他参数。只包含预发环境专属的参数。Hugo 会用这些参数覆盖默认配置。
   - 要构建预发站点，运行 `hugo build --environment staging`。分析代码使用 `G-SSSSSSSSS` 标记 ID。

## 合并配置设置

Hugo 会合并来自[模块](https://gohugo.io/quick-reference/glossary/#module)（包括[主题](https://gohugo.io/quick-reference/glossary/#theme)）的配置设置，并优先使用项目自身的设置。这与用 `--config` 标志组合配置文件、或把配置拆分到[配置目录](#配置目录)不同——后两者总是覆盖同名键。给定下面这个包含两个主题的简化项目结构：

```text
project/
├── themes/
│   ├── theme-a/
│   │   └── hugo.toml
│   └── theme-b/
│       └── hugo.toml
└── hugo.toml
```

以及这个项目级配置：

```yaml
baseURL: https://example.org/
locale: en-us
theme:
- theme-a
- theme-b
title: My New Hugo Site
```

Hugo 按如下顺序合并设置：

1. 项目配置（项目根目录的 `hugo.toml`）
2. `theme-a` 的配置
3. `theme-b` 的配置

### 合并策略

每个[配置分类](#通用设置与配置分类)中的 `_merge` 设置控制**合并哪些**设置以及**如何合并**。

你可以在分类内的任意嵌套层级设置 `_merge`，不限于顶层。合并嵌套表时，如果该表自身设置了 `_merge`，Hugo 就使用该值；否则从最近的祖先继承。例如，只改变单个 Goldmark 扩展的合并策略而不影响 `markup` 分类的其余部分：

```yaml
markup:
  goldmark:
    extensions:
      typographer:
        _merge: deep
```

`_merge` 的取值可以是：

`none`
:   不合并。

`shallow`
:   只为新键添加值。

`deep`
:   为新键添加值，并为已存在的键合并值。

你不需要写得像下面的默认设置那样冗长。上层设置的 `_merge` 值，在下层未设置时会被继承。

```yaml
build:
  _merge: none
caches:
  _merge: none
cascade:
  _merge: none
contenttypes:
  _merge: none
deployment:
  _merge: none
frontmatter:
  _merge: none
httpcache:
  _merge: none
imaging:
  _merge: none
languages:
  _merge: none
  en:
    _merge: none
    menus:
      _merge: shallow
    params:
      _merge: deep
markup:
  _merge: none
mediatypes:
  _merge: shallow
menus:
  _merge: shallow
minify:
  _merge: none
module:
  _merge: none
outputformats:
  _merge: shallow
outputs:
  _merge: none
page:
  _merge: none
pagination:
  _merge: none
params:
  _merge: deep
permalinks:
  _merge: none
privacy:
  _merge: none
related:
  _merge: none
roles:
  _merge: none
search:
  _merge: shallow
security:
  _merge: none
segments:
  _merge: none
server:
  _merge: none
services:
  _merge: none
sitemap:
  _merge: none
taxonomies:
  _merge: none
versions:
  _merge: none
```

### 根级合并策略

你还可以在项目配置的根级、任意配置分类之外设置 `_merge`，从而为整个项目改变这一行为：

```yaml
_merge: none
baseURL: https://example.org/
locale: en-us
theme:
- theme-a
- theme-b
title: My New Hugo Site
```

根级 `_merge` 设为 `none` 会完全禁用模块配置的合并，无论各个配置分类上设置了什么 `_merge` 值。根级 `_merge` 设为 `shallow` 或 `deep`，则会改变那些未指定自身 `_merge` 值的配置分类的默认合并策略。

Hugo 可以把模块中的**映射**配置值合并进项目配置，但**不能合并切片值**。这适用于 `menus` 这类切片类型的配置分类，也适用于值本身是切片的映射键，例如 `outputs` 中按 kind 划分的格式列表。

### 安全影响

大多数配置分类默认采用 `none` 合并策略，正是为了保护你的项目免受第三方模块的影响。

把 `_merge` 设为 `shallow` 或 `deep` 会移除这层保护——无论它是直接应用在 `markup`、`security` 这类安全敏感的键上，还是设置在配置根级以改变每个键的默认值。只有在信任项目中**所有**模块的情况下，才对这些键使用宽松的 `_merge` 值。

## 环境变量

你也可以使用操作系统环境变量来配置设置：

```text
export HUGO_BASEURL=https://example.org/
export HUGO_ENABLEGITINFO=true
hugo
```

上面的示例配置了 `baseURL` 和 `enableGitInfo` 设置，然后构建项目。

环境变量会覆盖项目配置中的同名设置，而命令行标志又会覆盖两者，详见[优先级顺序](#优先级顺序)。

环境变量简化了 [CI/CD](https://gohugo.io/quick-reference/glossary/#cicd) 平台的配置，让你可以直接在各自的配置和工作流文件中设置值。

环境变量名必须以 `HUGO_` 为前缀。

要设置自定义站点参数，请用 `HUGO_PARAMS_` 作为名称前缀。

对于 snake_case 形式的变量名，标准的 `HUGO_` 前缀无法工作。Hugo 会从 `HUGO` 之后的第一个字符推断分隔符。这允许使用任意[允许的分隔符](https://pubs.opengroup.org/onlinepubs/000095399/basedefs/xbd_chap08.html)来构造变体，例如 `HUGOxPARAMSxAPI_KEY=abcdefgh`。

除了配置标准设置，环境变量还可以用来覆盖某些内部设置的默认值：

`DART_SASS_BINARY`
:   （`string`）Dart Sass 可执行文件的绝对路径。默认情况下，Hugo 会在 `PATH` 环境变量的各个路径中查找该可执行文件。

`HUGO_ENVIRONMENT`
:   （`string`）构建环境。运行 `hugo server` 时默认为 `development`，其它情况为 `production`。`--environment` 命令行标志会覆盖此值。

`HUGO_FILE_LOG_FORMAT`
:   （`string`）报告错误时，或从短代码、Markdown 渲染钩子调用 `Position` 方法时，所显示的文件路径、行号和列号的格式字符串。有效标记为 `:file`、`:line` 和 `:col`。默认值为 `":file::line::col"`，其中引号是格式的一部分。

`HUGO_MEMORYLIMIT`
:   （`int`）Hugo 在构建项目时可以使用的最大系统内存量，单位为 GB。默认值为系统总内存的 25%。注意 `HUGO_MEMORYLIMIT` 是一个"尽力而为"的设置。不要指望只靠 1 GB 内存就让 Hugo 构建一百万页。你可以运行 `hugo build --logLevel info` 并查看 `dynacache` 标签，以获得关于构建期间这一行为如何运作的更多信息。

`HUGO_NUMWORKERMULTIPLIER`
:   （`int`）并行处理中使用的工作线程数。默认值为逻辑 CPU 数量。

## 优先级顺序

Hugo 从以下来源确定每个设置的值，按优先级从低到高排列：

1. 默认值
2. 你的项目配置，包括来自[配置目录](#配置目录)的设置以及[从模块合并](#合并配置设置)的设置
3. 操作系统环境变量，例如 `HUGO_BUILDDRAFTS`
4. 命令行标志，例如 `--buildDrafts`

对于冲突的设置，优先级最高的来源中的值生效。例如，下面这条命令会包含草稿内容，因为命令行标志覆盖了环境变量：

```text
HUGO_BUILDDRAFTS=false hugo build --buildDrafts
```

环境也是如此。如果你同时设置了 `HUGO_ENVIRONMENT` 环境变量和 `--environment` 标志，Hugo 会使用标志中的值——既用于选择环境专属的配置目录，也作为 `hugo.Environment` 函数返回的值。

## 查看当前配置

显示完整的项目配置：

```text
hugo config
```

显示某个特定的配置设置：

```text
hugo config | grep [key]
```

显示已配置文件挂载（mounts）：

```text
hugo config mounts
```
