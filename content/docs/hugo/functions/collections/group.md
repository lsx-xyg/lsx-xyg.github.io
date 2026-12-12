---
title: "collections.Group"
weight: 9
---

# collections.Group

用给定键标记给定页面集合，返回页面组。

语法
:   collections.Group KEY PAGES

返回值
:   page.PageGroup

别名
:   group

## 用法

`collections.Group` 函数用给定键标记给定[页面集合](https://gohugo.io/quick-reference/glossary/#page-collection)，返回页面组。返回的页面组与[页面分组方法](https://gohugo.io/quick-reference/page-collections/#group)返回的每个元素类型相同，因此可以把本函数创建的页面组放入切片并[分页](https://gohugo.io/templates/pagination/)。

可以在 `PageGroup` 对象上使用这些方法：

`Key`
:   （`any`）返回键。

`Pages`
:   （`page.Pages`）返回页面集合。

## 示例

下面的示例从前 10 个普通页面创建一个页面组，从后 10 个普通页面创建另一个页面组，然后为每组渲染标题和链接列表：

```
{{ $new := site.RegularPages | first 10 | collections.Group "New" }}
{{ $old := site.RegularPages | last 10 | collections.Group "Old" }}
{{ range slice $new $old }}
  <h2>{{ .Key }}</h2>
  <ul>
    {{ range .Pages }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```
