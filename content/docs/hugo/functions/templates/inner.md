---
title: "templates.Inner"
weight: 4
---

# templates.Inner

用给定上下文执行由局部模板装饰器调用包裹的模板块，并返回结果。

语法
:   templates.Inner CONTEXT

返回值
:   any

别名
:   inner

## 用法

`templates.Inner` 函数用给定的上下文执行由[局部模板装饰器](https://gohugo.io/templates/partial-decorators/)调用包裹的模板块，并返回结果。在局部模板中调用该函数，以确定被包裹代码块出现的位置。

要把局部模板当作装饰器调用，在调用模板中使用 [`with`](https://gohugo.io/functions/go-template/with/) 语句。Hugo 执行 `with` 语句时不会渲染被包裹的代码块；而是由局部模板在每次调用 `templates.Inner` 时渲染该块。也就是说，局部模板控制外层结构，调用模板控制内层内容。

`CONTEXT` 参数决定被包裹代码块内点（`.`）的值。要使用传给局部模板的上下文，就把点传进去，例如 `{{ templates.Inner . }}`。`with` 语句会创建新的[作用域](https://gohugo.io/quick-reference/glossary/#scope)，因此调用模板在块外定义的变量在块内不可用。

一个局部模板可以调用 `templates.Inner` 零次或多次。如果局部模板没有调用该函数，Hugo 不会渲染被包裹的代码块。

## 示例

这个局部模板把被包裹的代码块放进 `div` 元素：

layouts/\_partials/components/card.html

```
<div class="card">
  {{ templates.Inner . }}
</div>
```

把该局部模板当作装饰器调用：

layouts/home.html

```
{{ with partial "components/card.html" . }}
  <h2>{{ .Title }}</h2>
{{ end }}
```

为集合中的每个条目渲染一次被包裹的代码块：

layouts/\_partials/list.html

```
<ul>
  {{ range .items }}
    <li>{{ templates.Inner . }}</li>
  {{ end }}
</ul>
```

把该局部模板当作装饰器调用，并传入一个页面集合：

layouts/home.html

```
{{ with partial "list.html" (dict "items" site.RegularPages) }}
  <a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a>
{{ end }}
```
