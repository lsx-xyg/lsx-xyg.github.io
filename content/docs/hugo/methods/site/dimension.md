---
title: "Dimension"
---

# Dimension

返回给定站点指定维度的 dimension 对象。

语法
:   SITE.Dimension DIMENSION

返回值
:   page.SiteDimension

[v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)

`Site` 对象上的 `Dimension` 方法返回给定[维度](https://gohugo.io/quick-reference/glossary/#dimension)的维度对象。

`DIMENSION` 参数必须是 `language`、`version` 或 `role` 之一。

| 示例 | 返回 | 等价于 |
| --- | --- | --- |
| `{{ site.Dimension "language" }}` | `langs.Language` | `{{ site.Language }}` |
| `{{ site.Dimension "version" }}` | `version.Version` | `{{ site.Version }}` |
| `{{ site.Dimension "role" }}` | `roles.Role` | `{{ site.Role }}` |

```
{{ $languageObject := site.Dimension "language" }}
{{ $languageObject.IsDefault }} → true
{{ $languageObject.Name }} → en

{{ $versionObject := site.Dimension "version" }}
{{ $versionObject.IsDefault }} → true
{{ $versionObject.Name }} → v1.0.0

{{ $roleObject := site.Dimension "role" }}
{{ $roleObject.IsDefault }} → true
{{ $roleObject.Name }} → guest
```
