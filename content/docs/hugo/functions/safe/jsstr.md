---
title: "safe.JSStr"
weight: 5
---

# safe.JSStr

把给定的字符串声明为安全的 JavaScript 字符串。

语法
:   safe.JSStr INPUT

返回值
:   template.JSStr

别名
:   safeJSStr

## 用法

`safe.JSStr` 函数把给定的字符串声明为安全的 JavaScript 字符串。Hugo 输出该值的方式取决于输出位置：

- 在需要 JavaScript 值的 `script` 元素中，Hugo 会给值加上引号，且不做转义。
- 在你于模板中书写的引号之间，Hugo 仍会转义 `&`、`"` 等特殊字符，但保留 `\n` 这类转义序列不变。
- 在 `onclick` 这类事件处理属性中，Hugo 仍会为属性转义引号、& 等字符。

只能对可信来源的内容使用该函数，因为 Hugo 不会检查内容中是否含不安全的值。Hugo 如何转义、每种安全数据类型如何影响转义，见[安全类型](https://gohugo.io/quick-reference/data-types/#safe-types)。另见 [Go 文档](https://pkg.go.dev/html/template#JSStr)。

## 示例

```
{{ $title := "Lilo & Stitch" }}
<script>
  const a = "Title: " + {{ $title }};
  const b = "Title: " + {{ $title | safe.JSStr }};
</script>
```

渲染结果：

```
<script>
  const a = "Title: " + "Lilo \u0026 Stitch";
  const b = "Title: " + "Lilo & Stitch";
</script>
```

在引号之间输出带转义序列的值：

```
{{ $text := `line1\nline2` }}
<script>
  const a = "{{ $text }}";
  const b = "{{ $text | safe.JSStr }}";
</script>
```

渲染结果：

```
<script>
  const a = "line1\\nline2";
  const b = "line1\nline2";
</script>
```
