---
title: "MainSections"
---

# MainSections

返回项目配置中定义的主要 section 名称切片；未定义时退回页面数最多的顶层 section。

语法
:   SITE.MainSections

返回值
:   []string

项目配置：

hugo.

yaml

toml

json

```
mainSections:
- books
- films
```

```
mainSections = ['books', 'films']
```

```
{
   "mainSections": [
      "books",
      "films"
   ]
}
```

Template:

```
{{ site.MainSections }} → [books films]
```

如果你的项目配置中未定义 `mainSections`，此方法返回一个只含一个元素的切片——即页面最多的顶层 section。

使用这个内容结构时，`films` section 的页面最多：

```
content/
├── books/
│   ├── book-1.md
│   └── book-2.md
├── films/
│   ├── film-1.md
│   ├── film-2.md
│   └── film-3.md
└── _index.md
```

Template:

```
{{ site.MainSections }} → [films]
```

创建主题时，不要在首页列出最相关页面时硬编码 section 名称，而应引导用户在其项目配置中设置 `mainSections`。

那么你的*首页*模板可以这样做：

layouts/home.html

```
{{ range where site.RegularPages "Section" "in" site.MainSections }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
