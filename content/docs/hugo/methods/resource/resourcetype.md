---
title: "ResourceType"
---

# ResourceType

返回给定资源媒体类型的主要类型。

语法
:   RESOURCE.ResourceType

返回值
:   string

这适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

常见的资源类型包括 `audio`、`image`、`text` 和 `video`。

```
{{ with resources.Get "image/a.jpg" }}
  {{ .ResourceType }} → image
  {{ .MediaType.MainType }} → image
{{ end }}
```

处理内容文件时，资源类型为 `page`。

```
content/
├── lessons/
│   ├── lesson-1/
│   │   ├── _objectives.md  <-- resource type = page
│   │   ├── _topics.md      <-- resource type = page
│   │   ├── _example.jpg    <-- resource type = image
│   │   └── index.md
│   └── _index.md
└── _index.md
```

有了上面的结构，我们可以遍历 `page` 类型的页面资源来构建内容：

layouts/lessons/page.html

```
{{ range .Resources.ByType "page" }}
  {{ .Content }}
{{ end }}
```

对于资源类型为 `page` 的页面资源，front matter 是可选的。如果你省略 front matter，Hugo 会检查文件开头的第一个非空白字符，以判断文件是否以 front matter 开头。如果文件以以下任一字符开头，Hugo 就认为它具有 front matter：

- `+`（TOML）
- `-`（YAML）
- `{`（JSON）
- `#+`（Emacs Org Mode）

如果没有 front matter 的页面资源以这些字符之一开头，Hugo 要么使构建失败，要么把部分或全部内容当作 front matter。

要以这些字符之一开头内容，例如 Markdown 列表项或分隔线，请加入不含任何字段的 front matter 定界符：

content/example/snippet.md

```
---
---
- Item 1
- Item 2
```
