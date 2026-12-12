---
title: "safe.HTMLAttr"
weight: 3
---

# safe.HTMLAttr

把给定的键值对声明为安全的 HTML 属性。

语法
:   safe.HTMLAttr INPUT

返回值
:   template.HTMLAttr

别名
:   safeHTMLAttr

## 用法

`safe.HTMLAttr` 函数把给定的键值对声明为安全的 HTML 属性。把属性名、等号和带引号的属性值作为一个字符串传入，例如 `datetime="2024-05-26T07:19:55+02:00"`。细节见 [Go 文档](https://pkg.go.dev/html/template#HTMLAttr)。

只能对可信来源的内容使用该函数，因为 Hugo 不会检查内容中是否含不安全的值。Hugo 如何转义、每种安全数据类型如何影响转义，见[安全类型](https://gohugo.io/quick-reference/data-types/#safe-types)。

## 示例

```
{{ $date := "2024-05-26T07:19:55+02:00" }}
<time datetime="{{ $date }}">26 May 2024</time>
<time {{ printf "datetime=%q" $date | safe.HTMLAttr }}>26 May 2024</time>
```

渲染结果：

```
<time datetime="2024-05-26T07:19:55&#43;02:00">26 May 2024</time>
<time datetime="2024-05-26T07:19:55+02:00">26 May 2024</time>
```
