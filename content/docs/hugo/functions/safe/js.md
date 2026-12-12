---
title: "safe.JS"
weight: 4
---

# safe.JS

把给定的字符串声明为安全的 JavaScript 表达式。

语法
:   safe.JS INPUT

返回值
:   template.JS

别名
:   safeJS

## 用法

`safe.JS` 函数把给定的字符串声明为安全的 JavaScript 表达式。只能用于你确认安全的 ECMAScript 5 表达式。

要确保表达式不会破坏预期的运算优先级，也不存在歧义。例如 `{ foo: bar() }\n['foo']()` 既是合法表达式又是合法程序，但两者含义不同。

在 `onclick` 这类事件处理属性中，Hugo 仍会为属性转义引号、& 等字符。细节见 [Go 文档](https://pkg.go.dev/html/template#JS)。

用 `safe.JS` 函数引入合法但不可信的 JSON 并不安全。正确做法是用 [`transform.Unmarshal`](https://gohugo.io/functions/transform/unmarshal/) 函数解析 JSON，再把得到的对象在 JavaScript 上下文中输出，Hugo 会把它转换为净化后的 JSON。

只能对可信来源的内容使用该函数，因为 Hugo 不会检查内容中是否含不安全的值。Hugo 如何转义、每种安全数据类型如何影响转义，见[安全类型](https://gohugo.io/quick-reference/data-types/#safe-types)。

## 示例

```
{{ $js := "x + y" }}
<script>const a = {{ $js }}</script>
<script>const b = {{ $js | safe.JS }}</script>
```

渲染结果：

```
<script>const a = "x + y"</script>
<script>const b = x + y</script>
```
