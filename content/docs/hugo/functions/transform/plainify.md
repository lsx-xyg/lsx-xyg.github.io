---
title: "transform.Plainify"
weight: 9
---

# transform.Plainify

返回移除所有 HTML 标签后的给定输入。

语法
:   transform.Plainify INPUT

返回值
:   any

别名
:   plainify

## 用法

`transform.Plainify` 函数返回移除所有 HTML 标签后的给定输入。

返回类型取决于 `INPUT` 的类型。如果 `INPUT` 是 `template.HTML` 类型，函数返回 `template.HTML`；否则返回 `string`。

在 HTML 模板中打印 `string` 结果时，Hugo 会对结果中的 HTML 实体再次转义。要避免转义，请把 `template.HTML` 值作为 `INPUT` 传入，例如 [`safe.HTML`](https://gohugo.io/functions/safe/html/) 函数的返回值。详见[安全类型](https://gohugo.io/quick-reference/data-types/#safe-types)。

## 示例

```
{{ transform.Plainify "<b>BatMan</b>" }} → BatMan
```

对比 `string` 与 `template.HTML` 输入，展示原始 HTML 输出：

```
{{ "<b>Lilo &amp; Stitch</b>" | transform.Plainify }} → Lilo &amp;amp; Stitch
{{ "<b>Lilo &amp; Stitch</b>" | safeHTML | transform.Plainify }} → Lilo &amp; Stitch
```
