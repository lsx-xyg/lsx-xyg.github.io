---
title: "级联"
weight: 5
---

# 配置级联

配置级联（cascade）。

*级联*（cascade）是指把来自某个[*分支*](https://gohugo.io/quick-reference/glossary/#branch)页面或项目配置的[*front matter*](https://gohugo.io/quick-reference/glossary/#front-matter)值应用到后代页面。如果后代已经定义了该字段，或者更近的祖先分支、或 cascade 数组中更早的元素已经为同一字段设置了值，Hugo 就不会级联该值。用[*页面匹配器*](https://gohugo.io/quick-reference/glossary/#page-matcher)可以把级联限制到页面子集。

用 `cascade` 配置把值向下传递给页面。Hugo 支持两种形式：用于单个级联的映射（map）形式，以及用于对不同页面子集应用不同值的数组（array）形式。两种形式都支持 [`target`](https://gohugo.io/configuration/cascade/#target) 键。你也可以在页面的 front matter 中配置级联行为。参见[详情](https://gohugo.io/content-management/front-matter/#cascade-1)。

## 映射形式

定义单个级联映射。例如，此配置把 `color` 页面参数级联到所有页面：

hugo.

yaml

toml

json

```
cascade:
  params:
    color: red
```

```
[cascade]
  [cascade.params]
    color = 'red'
```

```
{
   "cascade": {
      "params": {
         "color": "red"
      }
   }
}
```

## 数组形式

定义一个级联映射数组，对不同页面子集应用不同的值。例如，此配置把不同的 `color` 页面参数级联到 `articles` 和 `tutorials` 两个 section 及其后代：

hugo.

yaml

toml

json

```
cascade:
- params:
    color: red
  target:
    path: '{/articles,/articles/**}'
- params:
    color: blue
  target:
    path: '{/tutorials,/tutorials/**}'
```

```
[[cascade]]
  [cascade.params]
    color = 'red'
  [cascade.target]
    path = '{/articles,/articles/**}'
[[cascade]]
  [cascade.params]
    color = 'blue'
  [cascade.target]
    path = '{/tutorials,/tutorials/**}'
```

```
{
   "cascade": [
      {
         "params": {
            "color": "red"
         },
         "target": {
            "path": "{/articles,/articles/**}"
         }
      },
      {
         "params": {
            "color": "blue"
         },
         "target": {
            "path": "{/tutorials,/tutorials/**}"
         }
      }
   ]
}
```

## 目标

在映射形式和数组形式中，可选的 `target` 键都接受一个[页面匹配器](https://gohugo.io/quick-reference/glossary/#page-matcher)，把级联值限制到页面子集。如果省略 `target`，值会级联到所有页面。

*页面匹配器*按逻辑路径、页面类型、环境或站点筛选页面。可以用下列任意关键字的组合来指定筛选条件。

`environment`
:   （`string`）匹配构建[环境](https://gohugo.io/quick-reference/glossary/#environment)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{staging,production}`。

`kind`
:   （`string`）匹配[页面类型](https://gohugo.io/quick-reference/glossary/#page-kind)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{taxonomy,term}`。

`lang`
:   [v0.153.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   改用 [`sites`](https://gohugo.io/configuration/cascade/#sites) 设置。

`path`
:   （`string`）匹配页面[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{/books,/books/**}`。

`sites`
:   [v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   （`map`）匹配任意[内容维度](https://gohugo.io/quick-reference/glossary/#content-dimension)（包括语言、版本和角色）组合的[站点矩阵](https://gohugo.io/quick-reference/glossary/#sites-matrix)。

例如，此配置把 `color` 页面参数级联到 `articles` section 及其后代，但仅针对英语（`en`）和德语（`de`）语言站点：

hugo.

yaml

toml

json

```
cascade:
  params:
    color: red
  target:
    path: '{/articles,/articles/**}'
    sites:
      matrix:
        languages: '{en,de}'
```

```
[cascade]
  [cascade.params]
    color = 'red'
  [cascade.target]
    path = '{/articles,/articles/**}'
    [cascade.target.sites]
      [cascade.target.sites.matrix]
        languages = '{en,de}'
```

```
{
   "cascade": {
      "params": {
         "color": "red"
      },
      "target": {
         "path": "{/articles,/articles/**}",
         "sites": {
            "matrix": {
               "languages": "{en,de}"
            }
         }
      }
   }
}
```
