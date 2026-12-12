---
title: "partials.IncludeCached"
weight: 2
---

# partials.IncludeCached

执行给定的局部模板并返回缓存的结果，可选择传入一个或多个变体键。

语法
:   partials.IncludeCached NAME CONTEXT [VARIANT...]

返回值
:   any

别名
:   partialCached

## 用法

`partials.IncludeCached` 函数执行给定的局部模板并返回缓存后的结果，可选择传入一个或多个变体键。如果局部模板中含有 [`return`](https://gohugo.io/functions/go-template/return/) 语句，结果就是该语句给出的值；否则结果是渲染输出，类型依局部模板的输出格式为 `template.HTML` 或 `string`。细节见 [`partials.Include`](https://gohugo.io/functions/partials/include/)。

该函数适用于不需要在每次调用时重新渲染的复杂局部模板。首次调用会渲染局部模板并缓存结果，之后用相同 `NAME` 和 `VARIANT` 值的调用直接返回缓存，即使 `CONTEXT` 不同也如此。

每个站点（例如每种语言）各有自己的缓存，因此每个站点至少会执行一次局部模板。

Hugo 并行渲染页面，并发调用可能让局部模板被渲染多次。Hugo 缓存结果之后，后续进入构建流水线的页面都使用缓存。

## 参数

`NAME`
:   （`string`）局部模板的路径，相对于 `layouts/_partials` 目录。在局部模板内部，Hugo 会把以 `./` 或 `../` 开头的路径解析为相对于调用方局部模板所在目录的路径。细节见 [`partials.Include`](https://gohugo.io/functions/partials/include/)。

`CONTEXT`
:   （`any`）传给局部模板的上下文。与 `partials.Include` 不同，该参数是必填的；不需要传上下文时传 `nil`。

`VARIANT`
:   （`any`）一个或多个任意数据类型的值，用于生成唯一的缓存键。Hugo 为变体值的每个唯一组合分别缓存结果。局部模板无法访问这些值。

## 示例

为所有页面缓存一份结果：

```
{{ partials.IncludeCached "footer.html" . }}
```

按 section 各缓存一份结果，适用于对同一 section 内所有页面输出相同内容的复杂局部模板：

layouts/baseof.html

```
{{ partials.IncludeCached "footer.html" . .Section }}
```

按两个值的每种组合各缓存一份结果：

```
{{ partials.IncludeCached "footer.html" . .Params.country .Params.province }}
```
