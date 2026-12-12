---
title: "Rotate"
---

# Rotate

返回一个页面集合，这些页面沿指定维度变化，同时共享当前页面其他维度的值（包括当前页面），并按该维度的默认排序顺序排序。

语法
:   PAGE.Rotate DIMENSION

返回值
:   page.Pages

[v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)

页面对象上的 rotate 方法返回一个页面集合，这些页面沿指定[维度](https://gohugo.io/quick-reference/glossary/#dimension)变化，同时保持其他维度不变。结果包括当前页面，并按指定维度的规则排序。例如，沿[语言](https://gohugo.io/quick-reference/glossary/#language)旋转返回共享当前页面[版本](https://gohugo.io/quick-reference/glossary/#version)和[角色](https://gohugo.io/quick-reference/glossary/#role)的所有语言变体。

`DIMENSION` 参数必须是 `language`、`version` 或 `role` 之一。

## 排序顺序

用以下规则理解 Hugo 如何对 `Rotate` 方法返回的集合排序。

| 维度 | 主排序 | 次排序 |
| --- | --- | --- |
| 语言 | 权重升序 | 字典序升序 |
| 版本 | 权重升序 | 语义版本降序 |
| 角色 | 权重升序 | 字典序升序 |

## 示例

此示例渲染当前页面的语言变体列表（含当前页面），并共享其当前版本和角色：

```
{{/* Returns languages sorted by weight ascending, then lexicographically ascending */}}
{{ range .Rotate "language" }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

渲染当前页面的版本变体列表（含当前页面），并共享其当前语言和角色：

```
{{/* Returns versions sorted by weight ascending, then semantic version descending */}}
{{ range .Rotate "version" }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

渲染当前页面的角色变体列表（含当前页面），并共享其当前语言和版本：

```
{{/* Returns roles sorted by weight ascending, then lexicographically ascending */}}
{{ range .Rotate "role" }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
