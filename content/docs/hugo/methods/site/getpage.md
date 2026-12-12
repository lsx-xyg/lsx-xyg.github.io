---
title: "GetPage"
---

# GetPage

按给定路径返回 `Page` 对象。

语法
:   SITE.GetPage PATH

返回值
:   page.Page

## 用法

`Site` 对象上的 `GetPage` 方法返回具有给定[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)的页面，路径相对于 `content` 目录。`Page` 对象上的 [`GetPage`](https://gohugo.io/methods/page/getpage/) 方法也接受相对于当前页面的路径。

如果路径不含斜杠且 Hugo 未找到页面，该方法会搜索具有相同基本名称的页面。如果有多个页面具有相同基本名称，Hugo 会抛出错误并使构建失败。

如果[路径解析](https://gohugo.io/content-management/organization/#path-resolution)规则未找到页面，该方法返回 `nil`。

在多语言项目中，该方法返回当前语言的页面。要获取其他语言的页面，请如下所示查询 `Sites` 对象。

## 示例

考虑这个内容结构：

```
content/
├── works/
│   ├── paintings/
│   │   ├── _index.md
│   │   ├── starry-night.md
│   │   └── the-mona-lisa.md
│   ├── sculptures/
│   │   ├── _index.md
│   │   ├── david.md
│   │   └── the-thinker.md
│   └── _index.md
└── _index.md
```

这个*首页*模板：

layouts/home.html

```
{{ with site.GetPage "/works/paintings" }}
  <ul>
    {{ range .Pages }}
      <li>{{ .Title }} by {{ .Params.artist }}</li>
    {{ end }}
  </ul>
{{ end }}
```

渲染为：

```
<ul>
  <li>Starry Night by Vincent van Gogh</li>
  <li>The Mona Lisa by Leonardo da Vinci</li>
</ul>
```

获取常规页面而非 section 页面：

layouts/home.html

```
{{ with site.GetPage "/works/paintings/starry-night" }}
  {{ .Title }} → Starry Night
  {{ .Params.artist }} → Vincent van Gogh
{{ end }}
```

通过查询 `Sites` 对象获取其他语言的页面：

```
{{ with where hugo.Sites "Language.Name" "eq" "de" }}
  {{ with index . 0 }}
    {{ with .GetPage "/works/paintings/starry-night" }}
      {{ .Title }} → Sternenklare Nacht
    {{ end }}
  {{ end }}
{{ end }}
```

渲染 `content/headless/index.md` 处[无头包](https://gohugo.io/quick-reference/glossary/#headless-bundle)中的图像：

layouts/home.html

```
{{ with site.GetPage "/headless" }}
  {{ range .Resources.ByType "image" }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```
