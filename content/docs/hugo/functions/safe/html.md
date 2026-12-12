---
title: "safe.HTML"
weight: 2
---

# safe.HTML

把给定的字符串声明为安全的 HTML。

语法
:   safe.HTML INPUT

返回值
:   template.HTML

别名
:   safeHTML

## 用法

`safe.HTML` 函数把给定的字符串声明为安全的 HTML。只能用于你确认安全的 HTML 文档片段，不要用于第三方的 HTML，也不要用于标签或注释未闭合的 HTML。细节见 [Go 文档](https://pkg.go.dev/html/template#HTML)。

只能对可信来源的内容使用该函数，因为 Hugo 不会检查内容中是否含不安全的值。Hugo 如何转义、每种安全数据类型如何影响转义，见[安全类型](https://gohugo.io/quick-reference/data-types/#safe-types)。

## 示例

```
{{ safe.HTML "<em>emphasized</em>" }} → <em>emphasized</em>
```

对比使用与不使用 `safe.HTML` 的结果，可以看到原始 HTML 输出：

```
{{ "<em>emphasized</em>" }} → &lt;em&gt;emphasized&lt;/em&gt;
{{ "<em>emphasized</em>" | safe.HTML }} → <em>emphasized</em>
```
