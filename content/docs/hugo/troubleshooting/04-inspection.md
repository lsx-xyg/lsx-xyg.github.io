---
title: "数据检查"
weight: 4
---

# 数据检查

用模板函数检查值和数据结构。

用 [`debug.Dump`](https://gohugo.io/functions/debug/dump/) 函数检查数据结构：

```text
<pre>{{ debug.Dump .Params }}</pre>
```

```json
{
  "date": "2023-11-10T15:10:42-08:00",
  "draft": false,
  "iscjklanguage": false,
  "lastmod": "2023-11-10T15:10:42-08:00",
  "publishdate": "2023-11-10T15:10:42-08:00",
  "tags": [
    "foo",
    "bar"
  ],
  "title": "My first post"
}
```

用 [`fmt.Printf`](https://gohugo.io/functions/fmt/printf/) 函数渲染简单的数据结构，或用 [`fmt.Warnf`](https://gohugo.io/functions/fmt/warnf/) 函数把它记录到控制台。下面例子中的格式字符串会同时显示值和它的[数据类型](https://gohugo.io/quick-reference/data-types/)：

```go
{{ $value := 42 }}
{{ printf "%[1]v (%[1]T)" $value }} → 42 (int)
```

> **v0.146.0 新增**

用 [`templates.Current`](https://gohugo.io/functions/templates/current/) 函数来可视化标记模板执行边界，或显示模板调用栈。
