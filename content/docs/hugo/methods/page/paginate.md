---
title: "Paginate"
---

# Paginate

返回对给定页面集合分页后得到的分页器。

语法
:   PAGE.Paginate COLLECTION [N]

返回值
:   page.Pager

分页是把列表页拆分为两个或更多分页器的过程，每个分页器包含页面集合的一个子集以及指向其他分页器的导航链接。

默认情况下，每个分页器上的元素数量由你的[项目配置](https://gohugo.io/configuration/pagination/)决定。默认为 `10`。调用 `Paginate` 方法时提供第二个参数（一个整数）可覆盖该值。

`Page` 对象上也有 `Paginator` 方法，但它既不能过滤也不能排序页面集合。`Paginate` 方法更灵活。

你可以在[首页](https://gohugo.io/templates/types/#home)、[section](https://gohugo.io/templates/types/#section)、[分类法](https://gohugo.io/templates/types/#taxonomy)和[术语](https://gohugo.io/templates/types/#term)模板中调用分页。

layouts/section.html

```
{{ $pages := where site.RegularPages "Section" "articles" }}
{{ $pages = $pages.ByTitle }}
{{ range (.Paginate $pages 7).Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .Title }}</a></h2>
{{ end }}
{{ partial "pagination.html" . }}
```

在上面的示例中，我们：

1. 构建页面集合
2. 按标题排序集合
3. 对集合分页，每个分页器 7 个元素
4. 遍历分页后的页面集合，渲染指向每个页面的链接
5. 调用内嵌的分页模板创建分页器之间的导航链接

分页结果会被缓存。一旦调用了 `Paginator` 或 `Paginate` 方法，分页后的集合就是不可变的。再次调用这些方法不会产生任何效果。
