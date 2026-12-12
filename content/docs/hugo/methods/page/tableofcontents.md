---
title: "TableOfContents"
---

# TableOfContents

返回给定页面的目录。

语法
:   PAGE.TableOfContents

返回值
:   template.HTML

`Page` 对象上的 `TableOfContents` 方法返回一个有序或无序列表，列出页面内容中的 Markdown [ATX](https://spec.commonmark.org/current/#atx-headings) 和 [setext](https://spec.commonmark.org/current/#setext-headings) 标题。

这段模板代码：

```
{{ .TableOfContents }}
```

生成如下 HTML：

```
<nav id="TableOfContents">
  <ul>
    <li><a href="#section-1">Section 1</a>
      <ul>
        <li><a href="#section-11">Section 1.1</a></li>
        <li><a href="#section-12">Section 1.2</a></li>
      </ul>
    </li>
    <li><a href="#section-2">Section 2</a></li>
  </ul>
</nav>
```

默认情况下，`TableOfContents` 方法返回 2 级和 3 级标题的无序列表。你可以在项目配置中调整：

hugo.

yaml

toml

json

```
markup:
  tableOfContents:
    endLevel: 3
    ordered: false
    startLevel: 2
```

```
[markup]
  [markup.tableOfContents]
    endLevel = 3
    ordered = false
    startLevel = 2
```

```
{
   "markup": {
      "tableOfContents": {
         "endLevel": 3,
         "ordered": false,
         "startLevel": 2
      }
   }
}
```
