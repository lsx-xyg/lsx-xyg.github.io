---
title: "Section"
---

# Section

返回给定页面所在最顶层 section 的名称。

语法
:   PAGE.Section

返回值
:   string

*section* 是顶层内容目录，或任何包含 `_index.md` 文件的内容目录。

使用这个内容结构：

```
content/
├── lessons/
│   ├── math/
│   │   ├── _index.md
│   │   ├── lesson-1.md
│   │   └── lesson-2.md
│   └── _index.md
└── _index.md
```

渲染 lesson-1.md 时：

```
{{ .Section }} → lessons
```

在上面的示例中，“lessons”是顶层 section。

`Section` 方法常与 [`where`](https://gohugo.io/functions/collections/where/) 函数一起用于构建页面集合。

```
{{ range where site.RegularPages "Section" "lessons" }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

这类似于把 [`Type`](https://gohugo.io/methods/page/type/) 方法与 `where` 函数一起使用

```
{{ range where site.RegularPages "Type" "lessons" }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

不过，如果在一个或多个页面上定义了 front matter 中的 `type` 字段，基于 `Type` 的页面集合将不同于基于 `Section` 的页面集合。
