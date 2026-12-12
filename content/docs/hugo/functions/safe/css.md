---
title: "safe.CSS"
weight: 1
---

# safe.CSS

把给定的字符串声明为安全的 CSS。

语法
:   safe.CSS INPUT

返回值
:   template.CSS

别名
:   safeCSS

## 用法

`safe.CSS` 函数把给定的字符串声明为安全的 CSS。只能用于符合下列任一形式、且你确认安全的内容：

1. CSS3 样式表产生式，例如 `p { color: purple }`。
2. CSS3 规则产生式，例如 `a[href=~"https:"].foo#bar`。
3. CSS3 声明产生式，例如 `color: red; margin: 2px`。
4. CSS3 值产生式，例如 `rgba(0, 0, 255, 127)`。

如果不做安全声明，Hugo 会把在 CSS 上下文中无法确认安全的内容替换为 `ZgotmplZ`。在 `style` 属性中，Hugo 仍会为属性转义引号、& 等字符。细节见 [Go 文档](https://pkg.go.dev/html/template#CSS)。

只能对可信来源的内容使用该函数，因为 Hugo 不会检查内容中是否含不安全的值。Hugo 如何转义、每种安全数据类型如何影响转义，见[安全类型](https://gohugo.io/quick-reference/data-types/#safe-types)。

## 示例

```
{{ $style := "color: red;" }}
<p style="{{ $style }}">foo</p>
<p style="{{ $style | safe.CSS }}">foo</p>
```

渲染结果：

```
<p style="ZgotmplZ">foo</p>
<p style="color: red;">foo</p>
```
