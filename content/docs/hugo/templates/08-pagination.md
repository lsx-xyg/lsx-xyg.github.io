---
title: "分页"
weight: 8
---

# 分页

把一个列表页拆分成两个或更多子集。

在一个列表页上展示大量页面集合对用户不友好：

- 一个庞大的列表令人生畏且难以浏览。用户可能淹没在海量信息中迷失方向。
- 大页面加载更慢，可能让用户受挫并导致他们离开站点。
- 没有任何过滤或组织，找到特定条目会变成乏味的滚动操作。

通过对 `home`、`section`、`taxonomy` 和 `term` 页面进行分页来改善可用性。

与分页相关的最常见模板错误，是对一个给定的列表页多次调用分页。参见下面的[缓存](https://gohugo.io/templates/pagination/#caching)一节。

## 术语

paginate（分页）
:   把一个[列表页](https://gohugo.io/quick-reference/glossary/#list-page)拆分成两个或更多子集。

pagination（分页处理）
:   对列表页进行分页的过程。

pager（分页页）
:   在分页过程中创建，一个 pager 包含列表页的一个子集以及指向其它 pager 的导航链接。

paginator（分页器集合）
:   pager 的集合。

## 配置

参见[配置分页](https://gohugo.io/configuration/pagination/)。

## 方法

要对 `home`、`section`、`taxonomy` 或 `term` 页面分页，可在相应模板中的 `Page` 对象上调用以下任一方法：

- [`Paginate`](https://gohugo.io/methods/page/paginate/)
- [`Paginator`](https://gohugo.io/methods/page/paginator/)

`Paginate` 方法更灵活，允许你：

- 对任意页面集合分页
- 过滤、排序和分组页面集合
- 覆盖项目配置中定义的每页页面数

相比之下，`Paginator` 方法对传入模板的页面集合分页，你不能覆盖每页的页面数。

## 示例

要用 `Paginate` 方法对列表页分页：

```
{{ $pages := where site.RegularPages "Type" "posts" }}
{{ $paginator := .Paginate $pages.ByTitle 7 }}

{{ range $paginator.Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}

{{ partial "pagination.html" . }}
```

在上面的例子中，我们：

1. 构建一个页面集合
2. 按标题排序页面集合
3. 对页面集合分页，每个 pager 7 页
4. 遍历分页后的页面集合，为每个页面渲染一个链接
5. 调用内置分页模板创建 pager 之间的导航链接

要用 `Paginator` 方法对列表页分页：

```
{{ range .Paginator.Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}

{{ partial "pagination.html" . }}
```

在上面的例子中，我们：

1. 对传入模板的页面集合分页，使用默认的每页页面数
2. 遍历分页后的页面集合，为每个页面渲染一个链接
3. 调用内置分页模板创建 pager 之间的导航链接

## 缓存

无论使用哪种分页方法，初次调用都会被缓存且无法更改。如果你对一个给定的列表页多次调用分页，后续调用会使用缓存的结果。这意味着后续调用不会按你所写的那样执行。

条件分页时，不要使用 `compare.Conditional` 函数，因为它会急切求值参数。应使用 `if-else` 结构代替。

## 分组

分页可与任何[分组方法](https://gohugo.io/quick-reference/page-collections/#group)一起使用。例如：

```
{{ $pages := where site.RegularPages "Type" "posts" }}
{{ $paginator := .Paginate ($pages.GroupByDate "Jan 2006") }}

{{ range $paginator.PageGroups }}
  <h2>{{ .Key }}</h2>
  {{ range .Pages }}
    <h3><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h3>
  {{ end }}
{{ end }}

{{ partial "pagination.html" . }}
```

## 导航

如上面的例子所示，添加 pager 之间导航的最简单方法是使用 Hugo 的内置分页模板：

```
{{ partial "pagination.html" . }}
```

内置分页模板有两种格式：`default` 和 `terse`。上面等价于：

```
{{ partial "pagination.html" (dict "page" . "format" "default") }}
```

`terse` 格式的控件和页码槽更少，在样式化为水平列表时占用空间更少。要使用 `terse` 格式：

```
{{ partial "pagination.html" (dict "page" . "format" "terse") }}
```

要覆盖 Hugo 内置的分页模板，把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_partials/pagination.html)复制到 `layouts/_partials` 目录中同名文件里，然后用 [`partial`](https://gohugo.io/functions/partials/include/) 函数调用它：

`{{ partial "pagination.html" . }}`

可使用任意 `Pager` 方法创建自定义导航组件：

[`First`](https://gohugo.io/methods/pager/first/)
:   返回 pager 集合中的第一个 pager。

[`HasNext`](https://gohugo.io/methods/pager/hasnext/)
:   报告当前 pager 之后是否还有 pager。

[`HasPrev`](https://gohugo.io/methods/pager/hasprev/)
:   报告当前 pager 之前是否还有 pager。

[`Last`](https://gohugo.io/methods/pager/last/)
:   返回 pager 集合中的最后一个 pager。

[`Next`](https://gohugo.io/methods/pager/next/)
:   返回 pager 集合中的下一个 pager。

[`NumberOfElements`](https://gohugo.io/methods/pager/numberofelements/)
:   返回当前 pager 中的页面数。

[`PageGroups`](https://gohugo.io/methods/pager/pagegroups/)
:   返回当前 pager 中的页面分组。

[`PageNumber`](https://gohugo.io/methods/pager/pagenumber/)
:   返回当前 pager 在 pager 集合中的编号。

[`Pagers`](https://gohugo.io/methods/pager/pagers/)
:   返回 pager 集合。

[`PagerSize`](https://gohugo.io/methods/pager/pagersize/)
:   返回每个 pager 的页面数。

[`Pages`](https://gohugo.io/methods/pager/pages/)
:   返回当前 pager 中的页面。

[`Prev`](https://gohugo.io/methods/pager/prev/)
:   返回 pager 集合中的上一个 pager。

[`TotalNumberOfElements`](https://gohugo.io/methods/pager/totalnumberofelements/)
:   返回 pager 集合中的页面总数。

[`TotalPages`](https://gohugo.io/methods/pager/totalpages/)
:   返回 pager 集合中的 pager 数量。

[`URL`](https://gohugo.io/methods/pager/url/)
:   返回当前 pager 相对于站点根目录的 URL。

## 结构

下面的例子描述了对列表页分页时 `public` 目录的结构。

给定如下内容：

```
content/
├── posts/
│   ├── _index.md
│   ├── post-1.md
│   ├── post-2.md
│   ├── post-3.md
│   └── post-4.md
└── _index.md
```

以及如下项目配置：

hugo.yaml

```
pagination:
  disableAliases: false
  pagerSize: 2
  path: page
```

hugo.toml

```
[pagination]
  disableAliases = false
  pagerSize = 2
  path = 'page'
```

hugo.json

```
{
   "pagination": {
      "disableAliases": false,
      "pagerSize": 2,
      "path": "page"
   }
}
```

以及如下 *section* 模板：

layouts/section.html

```
{{ range (.Paginate .Pages).Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}

{{ partial "pagination.html" . }}
```

`public` 目录的结构如下：

```
public/
├── posts/
│   ├── page/
│   │   ├── 1/
│   │   │   └── index.html  <-- 指向 public/posts/index.html 的别名
│   │   └── 2/
│   │       └── index.html
│   ├── post-1/
│   │   └── index.html
│   ├── post-2/
│   │   └── index.html
│   ├── post-3/
│   │   └── index.html
│   ├── post-4/
│   │   └── index.html
│   └── index.html
└── index.html
```

要为第一个 pager 禁用别名生成，修改项目配置：

hugo.yaml

```
pagination:
  disableAliases: true
  pagerSize: 2
  path: page
```

hugo.toml

```
[pagination]
  disableAliases = true
  pagerSize = 2
  path = 'page'
```

hugo.json

```
{
   "pagination": {
      "disableAliases": true,
      "pagerSize": 2,
      "path": "page"
   }
}
```

现在 `public` 目录的结构如下：

```
public/
├── posts/
│   ├── page/
│   │   └── 2/
│   │       └── index.html
│   ├── post-1/
│   │   └── index.html
│   ├── post-2/
│   │   └── index.html
│   ├── post-3/
│   │   └── index.html
│   ├── post-4/
│   │   └── index.html
│   └── index.html
└── index.html
```
