---
title: "PlainWords"
---

# PlainWords

返回调用 `Plain` 方法后按空白切分得到的单词切片。

语法
:   PAGE.PlainWords

返回值
:   []string

`Page` 对象上的 `PlainWords` 方法调用 [`Plain`](https://gohugo.io/methods/page/plain/) 方法，然后用 Go 的 [`strings.Fields`](https://pkg.go.dev/strings#Fields) 函数把结果拆分为词。

`strings.Fields` 函数按 [`unicode.IsSpace`](https://pkg.go.dev/unicode#IsSpace) 定义的一个或多个连续空白字符拆分字符串。因此，切片中的元素可能包含前导或尾部标点。

```
{{ .PlainWords }}
```

确定页面上大致的不重复词数：

```
{{ .PlainWords | uniq }} → 42
```

要在命名作用域中渲染内容，请在 `Page` 对象上调用 [`Markup.Render.PlainWords`](https://gohugo.io/methods/page/markup/#plainwords)。
