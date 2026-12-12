---
title: "Path"
---

# Path

返回给定页面的逻辑路径。

语法
:   PAGE.Path

返回值
:   string

## 用法

`Page` 对象上的 `Path` 方法返回给定页面的逻辑路径，无论该页面是否由文件支撑。

*逻辑路径*是从文件路径派生的页面或页面资源标识符。这个值既不是文件路径也不是 URL。从相对于 `content` 目录的文件路径开始，Hugo 通过移除任何语言、角色或版本标识符、转换为小写、然后用连字符替换空格来确定逻辑路径。对于页面，Hugo 还会移除文件扩展名以及任何 `index` 或 `_index` 文件名。非文件支撑的页面（如 `taxonomy` 和 `term` 页面）也有逻辑路径。斜杠（`/`）分隔路径段。

在描述内容时，逻辑路径是[*逻辑树*](https://gohugo.io/quick-reference/glossary/#logical-tree)中两个[*节点*](https://gohugo.io/quick-reference/glossary/#node)之间的路径，可以是相对路径，也可以是从树根开始的绝对路径。

```
{{ .Path }} → /posts/post-1
```

`Page` 对象上 `Path` 方法返回的值与内容格式、语言以及 `slug` 和 `url` 等 front matter 字段的 URL 修饰符无关。

使用逻辑路径可通过 `Site.GetPage` 和 `Page.Ref` 等方法查找页面，如[页面引用](https://gohugo.io/content-management/organization/#page-references)所述。

## 示例

以下示例演示 `Path` 方法在不同条件下的行为。

### 单语言项目

注意，逻辑路径与内容格式和 URL 修饰符无关。

| 文件路径 | Front matter slug | 逻辑路径 |
| --- | --- | --- |
| `content/_index.md` |  | `/` |
| `content/posts/_index.md` |  | `/posts` |
| `content/posts/post-1.md` | `foo` | `/posts/post-1` |
| `content/posts/post-2.html` | `bar` | `/posts/post-2` |

### 多语言项目

注意，逻辑路径与内容格式、语言标识符和 URL 修饰符无关。

| 文件路径 | Front matter slug | 逻辑路径 |
| --- | --- | --- |
| `content/_index.en.md` |  | `/` |
| `content/_index.de.md` |  | `/` |
| `content/posts/_index.en.md` |  | `/posts` |
| `content/posts/_index.de.md` |  | `/posts` |
| `content/posts/post-1.en.md` | `foo` | `/posts/post-1` |
| `content/posts/post-1.de.md` | `foo` | `/posts/post-1` |
| `content/posts/post-2.en.html` | `bar` | `/posts/post-2` |
| `content/posts/post-2.de.html` | `bar` | `/posts/post-2` |

### 非文件支撑的页面

`Page` 对象上的 `Path` 方法无论页面是否由文件支撑都会返回一个值。

```
content/
└── posts/
    └── post-1.md  <-- front matter: tags = ['hugo']
```

当你构建站点时：

```
public/
├── posts/
│   ├── post-1/
│   │   └── index.html    .Page.Path = /posts/post-1
│   └── index.html        .Page.Path = /posts
├── tags/
│   ├── hugo/
│   │   └── index.html    .Page.Path = /tags/hugo
│   └── index.html        .Page.Path = /tags
└── index.html            .Page.Path = /
```
