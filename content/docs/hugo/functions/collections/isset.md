---
title: "collections.IsSet"
weight: 13
---

# collections.IsSet

报告给定映射或切片中是否存在特定键或索引。

语法
:   collections.IsSet MAP|SLICE KEY|INDEX

返回值
:   bool

别名
:   isset

## 用法

`collections.IsSet` 函数报告给定映射或切片中是否存在特定键或索引。即使键的值为假值（例如 `false` 或 `0`），只要键存在，函数也返回 `true`。需要检测具有假值的键时，请使用本函数，而不是 [`if`](https://gohugo.io/functions/go-template/if/) 或 [`with`](https://gohugo.io/functions/go-template/with/) 语句。

函数匹配映射键时区分大小写。Hugo 会把站点参数与页面参数的键转为小写，因此传入这些映射时请使用小写键。

## 示例

下面的示例检查映射中的键。键 `b` 存在，尽管其值为 `false`：

```
{{ $m := dict "a" 1 "b" false }}
{{ collections.IsSet $m "b" }} → true
{{ collections.IsSet $m "c" }} → false
```

传入切片：

```
{{ $s := slice "a" "b" }}
{{ collections.IsSet $s 1 }} → true
{{ collections.IsSet $s 2 }} → false
```

这些示例使用以下项目配置：

hugo.

yaml

toml

json

```
params:
  showHeroImage: false
```

```
[params]
  showHeroImage = false
```

```
{
   "params": {
      "showHeroImage": false
   }
}
```

使用小写键检测值为 `false` 的参数：

```
{{ if collections.IsSet site.Params "showheroimage" }}
  <p>The showHeroImage parameter is set to {{ site.Params.showHeroImage }}.</p>
{{ end }}
```

与 `if` 语句比较：由于参数值为假值，`if` 语句无法检测到它：

```
{{ if site.Params.showHeroImage }}
  <p>This is not rendered.</p>
{{ end }}
```
