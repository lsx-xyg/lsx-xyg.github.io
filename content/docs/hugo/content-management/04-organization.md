---
title: "内容组织"
weight: 4
---

# 内容组织

了解 Hugo 如何识别页面、解析页面引用，以及如何根据 content 目录的结构创建 URL。

## 内容结构

组织 `content` 目录，使其与你想要发布的站点结构一致。默认情况下，每个页面的 URL 反映其内容文件的位置：

```
content/
├── about/
│   ├── index.md      <-- https://example.org/about/
│   └── team.jpg
├── posts/
│   ├── happy/
│   │   └── ness.md   <-- https://example.org/posts/happy/ness/
│   ├── _index.md     <-- https://example.org/posts/
│   ├── post-1.md     <-- https://example.org/posts/post-1/
│   └── post-2.md     <-- https://example.org/posts/post-2/
└── _index.md         <-- https://example.org/
```

Hugo 从每个内容文件创建一个页面，[叶级页面包](https://gohugo.io/content-management/organization/#leaf-bundles)中的内容文件除外。Hugo 还会创建没有文件支撑的页面，例如 `taxonomy` 和 `term` 页面。

`content` 目录中的其他每个文件（如 `team.jpg`）都是[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)。页面资源隶属于某个页面，你可以在该页面的模板中使用它。例如，`about` 页面可以渲染 `team.jpg`。叶级页面包中的内容文件也是页面资源。

要在不移动内容文件的情况下改变页面的 URL，可以在 front matter 中设置 [`slug`](https://gohugo.io/content-management/urls/#slug) 或 [`url`](https://gohugo.io/content-management/urls/#url) 字段，或配置[永久链接](https://gohugo.io/configuration/permalinks/)。

## 页面包

*页面包*（page bundle）是一个目录，其中包含一个带有某页面 front matter 和内容的索引文件，以及零个或多个[*页面资源*](https://gohugo.io/quick-reference/glossary/#page-resource)。页面包有两种类型：[*叶级页面包*](https://gohugo.io/quick-reference/glossary/#leaf-bundle)和[*分支页面包*](https://gohugo.io/quick-reference/glossary/#branch-bundle)。

有两个文件名具有特殊作用。包含其中任一文件的目录就是一个页面包：

- `index.md` 文件包含普通页面的 front matter 和内容。其目录是[叶级页面包](https://gohugo.io/quick-reference/glossary/#leaf-bundle)。
- `_index.md` 文件包含 `home`、`section`、`taxonomy` 或 `term` 页面的 front matter 和内容。其目录是[分支页面包](https://gohugo.io/quick-reference/glossary/#branch-bundle)。

文件扩展名取决于[内容格式](https://gohugo.io/quick-reference/glossary/#content-format)，例如 `index.html` 或 `_index.adoc`。在[内容结构](https://gohugo.io/content-management/organization/#content-structure)示例中，`about` 是叶级页面包，而 `posts` 和 `content` 目录本身是分支页面包。

叶级页面包和分支页面包的区别在于 Hugo 如何处理它们所含的文件：

|  | 叶级页面包 | 分支页面包 |
| --- | --- | --- |
| 索引文件 | `index.md` | `_index.md` |
| [页面类型](https://gohugo.io/quick-reference/glossary/#page-kind) | `page` | `home`、`section`、`taxonomy` 或 `term` |
| 其他内容文件 | 页面包的页面资源 | 页面 |
| 其他文件 | 页面包的页面资源 | 页面包的页面资源 |
| 后代页面 | 无 | 零个或多个 |

用叶级页面包把一个页面与它的图片及其他文件放在一起。用分支页面包定义列表页（如 section 页面）的 front matter 和内容。

### 叶级页面包

叶级页面包包含其目录及子目录中的每一个文件，无论层级多深。Hugo 不会从叶级页面包中的任何内容文件创建页面，包括子目录中的 `index.md` 或 `_index.md` 文件。相反，每个内容文件都是该页面包的一个页面资源，其[资源类型](https://gohugo.io/quick-reference/glossary/#resource-type)为 `page`。请看下面这个内容结构：

```
content/
└── posts/
    └── post-1/
        ├── images/
        │   └── a.jpg
        ├── part-2/
        │   └── index.md
        ├── index.md
        └── notes.md
```

Hugo 从 `content/posts/post-1/index.md` 创建一个页面。`images/a.jpg`、`part-2/index.md` 和 `notes.md` 文件都是该页面的页面资源。要让 `part-2` 成为独立页面，把它移出 `post-1` 目录。

### 分支页面包

分支页面包包含其目录中的文件，以及本身不是页面包的子目录中的文件。内容文件是页面，其他文件是分支页面包的页面资源。请看下面这个内容结构：

```
content/
├── posts/
│   ├── assets/
│   │   └── diagram.png
│   ├── post-1/
│   │   ├── a.jpg
│   │   └── index.md
│   ├── _index.md
│   ├── banner.jpg
│   └── post-2.md
├── _index.md
└── logo.png
```

`posts` section 页面有两个页面资源：`banner.jpg` 和 `assets/diagram.png`。`a.jpg` 文件是 `post-1` 叶级页面包的页面资源，`logo.png` 是主页的页面资源。`post-1` 和 `post-2` 页面属于 `posts` section。

`content` 目录是主页的分支页面包。顶层目录如果没有 `_index.md` 文件，也是分支页面包，除非它是叶级页面包。

### 无头页面包

用 front matter 中的[构建选项](https://gohugo.io/content-management/build-options/#headless-page)创建一个 Hugo 不渲染、不列出，但你仍可在其他页面中使用其内容和页面资源的叶级或分支页面包。例如，一个无头叶级页面包可以存放你想用 [`Site.GetPage`](https://gohugo.io/methods/site/getpage/) 方法渲染到主页上的内容和图片。

### 分类法页面包

要给 `taxonomy` 或 `term` 页面添加 front matter 和内容，可以用以[分类法](https://gohugo.io/quick-reference/glossary/#taxonomy)命名的目录创建一个分支页面包：

```
content/
└── tags/
    ├── red/
    │   └── _index.md  <-- term 页面
    └── _index.md      <-- taxonomy 页面
```

不要在分类法目录中创建其他内容文件。例如，Hugo 会把 `content/tags/blue.md` 渲染为普通页面，而不是 term 页面。

## Section

*Section* 是顶层内容目录，或任何包含 `_index.md` 文件的内容目录。顶层目录中如果是叶级页面包（如内容结构示例中的 `about`），则不是 section。

请看下面这个内容结构：

```
content/
├── articles/             <-- section（顶层目录）
│   ├── 2025/
│   │   └── article-1.md
│   └── 2026/
│       └── article-2.md
├── products/             <-- section（顶层目录）
│   ├── product-1/        <-- section（包含 _index.md）
│   │   ├── _index.md
│   │   └── feature-1.md
│   ├── product-2/        <-- section（包含 _index.md）
│   │   ├── _index.md
│   │   └── feature-2.md
│   └── _index.md
└── _index.md
```

`articles/2025` 和 `articles/2026` 目录不是 section，因此 Hugo 不会为这两个目录创建页面。两篇文章都属于 `articles` section，`articles` section 页面上的 [`Pages`](https://gohugo.io/methods/page/pages/) 方法会返回这两篇文章。

`products` 下的每个目录都是嵌套 section。`products` section 页面上的 `Pages` 方法返回 `product-1` 和 `product-2` section 页面，但不返回其中的页面。用 [`RegularPagesRecursive`](https://gohugo.io/methods/page/regularpagesrecursive/) 方法返回一个 section 及其嵌套 section 中的普通页面。

Section 决定页面层级。`feature-1.md` 的父级是 `product-1` section 页面，它的祖先是 `product-1`、`products` 和主页。用 [`Parent`](https://gohugo.io/methods/page/parent/) 和 [`Ancestors`](https://gohugo.io/methods/page/ancestors/) 方法遍历这个层级，例如在渲染面包屑导航时。

页面的顶层 section 决定其默认的[内容类型](https://gohugo.io/quick-reference/glossary/#content-type)，Hugo 用它来选择模板。你不能在 front matter 中改变页面的 section，但可以用 [`type`](https://gohugo.io/content-management/front-matter/#type) front matter 字段改变内容类型。

## 逻辑路径

Hugo 通过页面的逻辑路径来识别每个页面，而不是通过文件路径或 URL。

*逻辑路径*（logical path）是从文件路径派生出的页面或页面资源标识符。这个值既不是文件路径也不是 URL。Hugo 从相对于 `content` 目录的文件路径出发，移除任何语言、角色或版本标识符，转换为小写，再把空格替换为连字符，从而得到逻辑路径。对于页面，Hugo 还会移除文件扩展名以及任何 `index` 或 `_index` 文件名。没有文件支撑的页面（如 `taxonomy` 和 `term` 页面）也有逻辑路径。斜杠（`/`）分隔路径各段。

当用来描述内容时，逻辑路径是[*逻辑树*](https://gohugo.io/quick-reference/glossary/#logical-tree)中两个[*节点*](https://gohugo.io/quick-reference/glossary/#node)之间的路径，可以是相对路径，也可以是从树根出发的绝对路径。

| 文件路径 | 逻辑路径 |
| --- | --- |
| `content/_index.md` | `/` |
| `content/posts/_index.md` | `/posts` |
| `content/posts/post-1.md` | `/posts/post-1` |
| `content/posts/post-1.de.md` | `/posts/post-1` |
| `content/posts/post-2/index.md` | `/posts/post-2` |
| `content/posts/My Post.md` | `/posts/my-post` |
| `content/about._version_v2.0.0_.md` | `/about` |

当你在 front matter 中设置 `slug` 或 `url` 字段时，逻辑路径不会改变。用 `Page` 对象上的 [`Path`](https://gohugo.io/methods/page/path/) 方法获取页面的逻辑路径，包括没有文件支撑的页面，如 `taxonomy` 和 `term` 页面。

正如文件路径构成文件树一样，逻辑路径构成[逻辑树](https://gohugo.io/quick-reference/glossary/#logical-tree)。请看下面这个文件树：

```
content/
└── s1/
    ├── p1/
    │   └── index.md
    └── p2.md
```

这是同一内容表示为逻辑树的形式：

```
content/
└── s1/
    ├── p1
    └── p2
```

在文件树中，从 p1 到 p2 的相对路径是 `../p2.md`。在逻辑树中，相对路径是 `p2`。

## 页面引用

用这些方法、函数和短代码按路径查找页面：

| 方法 | 函数 | 短代码 |
| --- | --- | --- |
| `Site.GetPage` | [`urls.Ref`](https://gohugo.io/functions/urls/ref/) | [`ref`](https://gohugo.io/shortcodes/ref/) |
| [`Page.GetPage`](https://gohugo.io/methods/page/getpage/) | [`urls.RelRef`](https://gohugo.io/functions/urls/relref/) | [`relref`](https://gohugo.io/shortcodes/relref/) |
| [`Page.Ref`](https://gohugo.io/methods/page/ref/) |  |  |
| [`Page.RelRef`](https://gohugo.io/methods/page/relref/) |  |  |
| [`Shortcode.Ref`](https://gohugo.io/methods/shortcode/ref/) |  |  |
| [`Shortcode.RelRef`](https://gohugo.io/methods/shortcode/relref/) |  |  |

指定页面的逻辑路径，例如对于由 `content/posts/My Post.md` 支撑的页面，路径为 `/posts/my-post`。你不能通过 URL 查找页面。例如，如果你在 front matter 中把 `slug` 字段设为 `my-first-post`，路径 `/posts/my-first-post` 就找不到该页面。

要查找其他语言的页面，可以对 `Ref` 和 `RelRef` 方法、函数和短代码使用 `lang` 选项，或查询 [`Sites`](https://gohugo.io/methods/page/sites/) 对象。

### 文件路径

Hugo 还接受相对于 `content` 目录或当前页面的文件路径。这使得像 `[Post 1](post-1.md)` 这样的 Markdown 链接目标既能在 Hugo 中工作，也能在其他 Markdown 查看器（如代码编辑器或 Git 托管服务）中工作。[嵌入式链接渲染钩子](https://gohugo.io/render-hooks/links/#embedded-render-hook)把每个链接目标传给 `Page.GetPage` 方法。

在查找页面之前，Hugo 会把给定路径转换为逻辑路径。它把路径转为小写，把空格替换为连字符，并移除文件扩展名以及任何语言、角色或版本标识符。例如，下面每个路径都能找到由 `content/posts/My Post.md` 支撑的页面：

```
/posts/my-post
/posts/My Post
/posts/My Post.md
/posts/my-post.de.md
```

路径中的语言标识符并不选择语言。例如，`/posts/my-post.de.md` 找到的是当前语言的页面。

如果相对路径以 `../` 开头且包含文件扩展名，Hugo 在文件树中而不是逻辑树中解析它，如[路径解析](https://gohugo.io/content-management/organization/#path-resolution)示例所示。

### 路径解析

Hugo 根据给定路径的形式来解析它。

绝对路径
:   以斜杠开头的路径，相对于 `content` 目录。

相对路径
:   不以斜杠开头的路径，相对于当前页面。对于 `home`、`section`、`taxonomy` 或 `term` 页面，路径相对于页面本身。对于其他页面，路径相对于该页面在逻辑树中的父级。以 `../` 开头且包含文件扩展名的路径，相对于包含内容文件的目录。如果 Hugo 找不到页面，且路径不以点开头，Hugo 就相对于 `content` 目录解析该路径。

基本名称
:   如果 Hugo 找不到页面，且路径不包含斜杠，`Site.GetPage` 方法以及 `Ref` 和 `RelRef` 方法、函数和短代码会在整个逻辑树中搜索具有相同基本名称的页面。如果有多个页面具有相同的基本名称，Hugo 会抛出错误并使构建失败。`Page.GetPage` 方法不执行这种搜索。

例如，请看下面这个内容结构：

```
content/
├── books/
│   ├── book-1/
│   │   └── index.md
│   ├── _index.md
│   └── book-2.md
├── films/
│   ├── _index.md
│   └── film-1.md
└── book-2.md
```

下表显示在渲染 `content/books/book-1/index.md` 时，`Page.GetPage` 方法针对每条路径找到的页面：

| 路径 | 找到的页面 |
| --- | --- |
| `/books/book-2` | `content/books/book-2.md` |
| `book-2` | `content/books/book-2.md` |
| `../book-2` | `content/book-2.md` |
| `../book-2.md` | `content/books/book-2.md` |
| `films/film-1` | `content/films/film-1.md` |
| `film-1` | 无 |

对于 `Page.Ref` 和 `Page.RelRef` 方法，路径 `film-1` 会通过基本名称找到 `content/films/film-1.md`。

## URL 路径

Hugo 根据页面的逻辑路径创建其 URL 路径，如果设置了 front matter 中的 `slug` 字段，就用它替换最后一段。在 `section`、`taxonomy` 或 `term` 页面上设置的 `slug` 也会替换其下页面 URL 路径中的相应段。然后 Hugo 会清理 URL 路径的每一段：

1. 把每串空白字符替换为单个连字符。
2. 移除除字母、数字、组合标记、连字符、百分号编码字符（如 `%20`）以及这些字符以外的所有字符：`.` `_` `~` `+` `#` `@`
3. 把结果转换为小写，除非你在项目配置中把 [`disablePathToLower`](https://gohugo.io/configuration/all/#disablepathtolower) 设为 `true`。
4. 如果你在项目配置中把 [`removePathAccents`](https://gohugo.io/configuration/all/#removepathaccents) 设为 `true`，从复合字符中移除[非间距标记](https://www.compart.com/en/unicode/category/Mn)。

下表显示几个文件名在默认配置下的逻辑路径和 URL 路径：

| 文件路径 | 逻辑路径 | URL 路径 |
| --- | --- | --- |
| `content/posts/My First Post.md` | `/posts/my-first-post` | `/posts/my-first-post/` |
| `content/posts/Q&A.md` | `/posts/q&a` | `/posts/qa/` |
| `content/posts/Why (Not).md` | `/posts/why-(not)` | `/posts/why-not/` |
| `content/posts/Tips & Tricks.md` | `/posts/tips-&-tricks` | `/posts/tips--tricks/` |
| `content/posts/C++ Tips.md` | `/posts/c++-tips` | `/posts/c++-tips/` |
| `content/posts/a~b.md` | `/posts/a~b` | `/posts/a~b/` |
| `content/posts/C#.md` | `/posts/c#` | `/posts/c%23/` |
| `content/posts/Ça va.md` | `/posts/ça-va` | `/posts/%C3%A7a-va/` |

因为逻辑路径把每个空格替换为连字符，移除一个被空格包围的字符会在 URL 路径中留下两个连续连字符，如表中的 `Tips & Tricks.md` 所示。[`Permalink`](https://gohugo.io/methods/page/permalink/) 和 [`RelPermalink`](https://gohugo.io/methods/page/relpermalink/) 方法会对 `#` 字符和非 ASCII 字符做百分号编码。

如果你把 `disablePathToLower` 设为 `true`，URL 路径会保留文件路径的大小写。例如，`content/posts/My First Post.md` 的 URL 路径是 `/posts/My-First-Post/`。逻辑路径仍然是小写。

如果你把 `removePathAccents` 设为 `true`，`content/posts/Ça va.md` 的 URL 路径是 `/posts/ca-va/`。

Hugo 不会清理 front matter 中 `url` 字段的值，也不会清理页面资源的文件名。例如，`content/about/Team Photo.jpg` 的 URL 路径是 `/about/Team%20Photo.jpg`。

Hugo 根据页面的 URL 路径把它写入[发布路径](https://gohugo.io/quick-reference/glossary/#publication-path)。例如，Hugo 把 URL 路径为 `/posts/my-first-post/` 的页面写入 `public` 目录中的 `posts/my-first-post/index.html`。

## 文件名

在内容文件名中包含标识符，可以把文件分配给某种[语言](https://gohugo.io/quick-reference/glossary/#language)、[角色](https://gohugo.io/quick-reference/glossary/#role)或[版本](https://gohugo.io/quick-reference/glossary/#version)。用点号分隔每个标识符，并把它放在基本文件名和文件扩展名之间。页面资源的文件名也适用同样的规则。

要把文件分配给某种语言，在文件名中包含语言键：

```
content/
├── about.de.md  <-- 德语
└── about.md     <-- 默认语言
```

文件名中的语言键必须小写。例如，用 `about.en-us.md` 而不是 `about.en-US.md`。

[v0.161.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.161.0)

要把文件分配给某个角色或版本，使用带前缀的标识符。带前缀的标识符以 underscore（`_`）开头和结尾，包含[维度](https://gohugo.io/quick-reference/glossary/#dimension)名称、一个下划线和值。你也可以用带前缀的标识符把文件分配给某种语言。

下表显示每个维度的带前缀标识符：

| 标识符 | 示例 |
| --- | --- |
| `_language_<key>_` | `about._language_de_.md` |
| `_role_<name>_` | `about._role_member_.md` |
| `_version_<name>_` | `about._version_v1.0.0_.md` |

Hugo 不识别不带前缀的角色名或版本名。你可以在单个文件名中组合多个标识符。例如，`about._version_v1.0.0_.de.md` 把文件分配给德语中的 `v1.0.0` 版本。

[模板文件名](https://gohugo.io/templates/lookup-order/#file-names)使用相同的标识符。
