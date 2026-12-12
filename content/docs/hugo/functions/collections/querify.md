---
title: "collections.Querify"
weight: 18
---

# collections.Querify

根据给定映射、切片或键值对序列返回 URL 查询字符串。

语法
:   collections.Querify MAP
:   collections.Querify SLICE
:   collections.Querify KEY VALUE [KEY VALUE...]

返回值
:   string

别名
:   querify

## 用法

`collections.Querify` 函数根据给定映射、切片或键值对序列返回 URL 查询字符串。函数按键排序这些键值对，并对键和值进行 URL 编码。

键值对可以表示为映射、元素个数为偶数的切片，或个数为偶数的标量值序列。每个键都必须是字符串，否则函数报错。

## 示例

下列写法彼此等价：

```
{{ collections.Querify (dict "a" 1 "b" 2) }} → a=1&b=2
{{ collections.Querify (slice "a" 1 "b" 2) }} → a=1&b=2
{{ collections.Querify "a" 1 "b" 2 }} → a=1&b=2
```

编码特殊字符：

```
{{ collections.Querify "q" "hugo & go" }} → q=hugo+%26+go
```

把查询字符串追加到 URL，显示原始 HTML 输出：

```
{{ $qs := collections.Querify (dict "a" 1 "b" 2) }}
{{ $href := printf "https://example.org?%s" $qs }}
<a href="{{ $href }}">Link</a> → <a href="https://example.org?a=1&amp;b=2">Link</a>
```

从 front matter 的映射创建查询字符串：

content/example.md

yaml

toml

json

```
