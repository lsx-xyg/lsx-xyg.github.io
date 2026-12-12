---
title: "param 短代码"
weight: 5
---

# param 短代码

使用 `param` 短代码把 front matter 或项目配置中的参数插入到内容中。

## 用法

`param` 短代码插入给定参数在 front matter 中的值，找不到时回退到同名的站点参数。如果参数不存在，Hugo 会让构建失败。

调用时使用百分号定界符：`{{%/* param "foo" */%}}`。

要覆盖 Hugo 内嵌的 `param` 短代码，请把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_shortcodes/param.html)复制到 `layouts/_shortcodes` 目录下的同名文件。

## 参数

`param` 短代码接受单个位置参数。

`KEY`
:   （`string`）参数名。要访问嵌套值，请[串联](https://gohugo.io/quick-reference/glossary/#chain)[标识符](https://gohugo.io/quick-reference/glossary/#identifier)，例如 `shirt.color`。

## 示例

`content/example.md`：

```text
---
title: Example
date: 2025-01-15T23:29:46-08:00
params:
  color: red
  size: medium
---

We found a {{%/* param "color" */%}} shirt.
```

Hugo 把它渲染为：

```html
<p>We found a red shirt.</p>
```

使用嵌套值：

`content/example.md`：

```text
---
title: Example
date: 2025-01-15T23:29:46-08:00
params:
  shirt:
    color: red
---

We found a {{%/* param "shirt.color" */%}} shirt.
```

Hugo 把它渲染为：

```html
<p>We found a red shirt.</p>
```
