---
title: "Paginator"
---

# Paginator

返回对上下文中收到的常规页面集合分页后得到的分页器。

语法
:   PAGE.Paginator

返回值
:   page.Pager

分页是把列表页拆分为两个或更多分页器的过程，每个分页器包含页面集合的一个子集以及指向其他分页器的导航链接。

每个分页器上的元素数量由你的[项目配置](https://gohugo.io/configuration/pagination/)决定。默认为 `10`。

你可以在[首页](https://gohugo.io/templates/types/#home)、[section](https://gohugo.io/templates/types/#section)、[分类法](https://gohugo.io/templates/types/#taxonomy)和[术语](https://gohugo.io/templates/types/#term)模板中调用分页。这些模板每个都在[上下文](https://gohugo.io/quick-reference/glossary/#context)中收到一个常规页面集合。当你调用 `Paginator` 方法时，它对上下文中收到的页面集合进行分页。

layouts/section.html

```
{{ range .Paginator.Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
{{ partial "pagination.html" . }}
```

在上面的示例中，内嵌的分页模板在分页器之间创建导航链接。

虽然 `Paginator` 方法调用简单，但你既不能用它过滤也不能排序页面集合。它只作用于上下文中收到的页面集合。[`Paginate`](https://gohugo.io/methods/page/paginate/) 方法更灵活，强烈推荐使用。

分页结果会被缓存。一旦调用了 `Paginator` 或 `Paginate` 方法，分页后的集合就是不可变的。再次调用这些方法不会产生任何效果。
