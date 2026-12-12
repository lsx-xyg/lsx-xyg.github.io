---
title: "transform.HTMLEscape"
weight: 5
---

# transform.HTMLEscape

返回把特殊字符替换为 HTML 实体进行转义后的给定字符串。

语法
:   transform.HTMLEscape INPUT

返回值
:   string

别名
:   htmlEscape

## 用法

`transform.HTMLEscape` 函数返回把特殊字符替换为 [HTML 实体](https://developer.mozilla.org/en-US/docs/Glossary/Entity)进行转义后的给定字符串。它转义以下五个字符：

- `&` → `&amp;`
- `<` → `&lt;`
- `>` → `&gt;`
- `'` → `&#39;`
- `"` → `&#34;`

在 HTML 模板中打印结果时，Hugo 会对实体再次转义。要避免重复转义，请把结果传入 [`safe.HTML`](https://gohugo.io/functions/safe/html/) 函数。详见[安全类型](https://gohugo.io/quick-reference/data-types/#safe-types)。

## 示例

```
{{ transform.HTMLEscape "Lilo & Stitch" }} → Lilo &amp; Stitch
{{ transform.HTMLEscape "7 > 6" }} → 7 &gt; 6
```

对比使用与不使用 `safe.HTML` 的结果，展示原始 HTML 输出：

```
{{ transform.HTMLEscape "Lilo & Stitch" }} → Lilo &amp;amp; Stitch
{{ transform.HTMLEscape "Lilo & Stitch" | safeHTML }} → Lilo &amp; Stitch
```
