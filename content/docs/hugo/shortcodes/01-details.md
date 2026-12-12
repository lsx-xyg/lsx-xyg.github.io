---
title: "details 短代码"
weight: 1
---

# details 短代码

使用 `details` 短代码把 HTML `details` 元素插入到内容中。

## 用法

`details` 短代码渲染一个 HTML `details` 元素，并把其起止标签之间的内容从 Markdown 转换为 HTML。

用 CSS 来给 `details` 元素、`summary` 元素以及内容本身设置样式：

```css
/* 定位 details 元素 */
details { }

/* 定位 summary 元素 */
details > summary { }

/* 定位 summary 元素的子元素 */
details > summary > * { }

/* 定位内容 */
details > :not(summary) { }
```

要覆盖 Hugo 内嵌的 `details` 短代码，请把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_shortcodes/details.html)复制到 `layouts/_shortcodes` 目录下的同名文件。

## 参数

`details` 短代码接受命名参数。

`class`
:   （`string`）`details` 元素的 `class` 属性。

`name`
:   （`string`）`details` 元素的 `name` 属性。

`open`
:   （`bool`）是否初始显示 `details` 元素的内容。默认为 `false`。

`summary`
:   （`string`）子 `summary` 元素的内容，会从 Markdown 渲染为 HTML。默认为 `Details`。

`title`
:   （`string`）`details` 元素的 `title` 属性。

## 示例

内容初始为隐藏状态：

`content/example.md`：

```text
{{</* details summary="See the details" */>}}
This is a **bold** word.
{{</* /details */>}}
```

Hugo 把它渲染为：

```html
<details>
  <summary>See the details</summary>
  <p>This is a <strong>bold</strong> word.</p>
</details>
```

内容初始为显示状态：

`content/example.md`：

```text
{{</* details summary="See the details" open=true */>}}
This is a **bold** word.
{{</* /details */>}}
```

Hugo 把它渲染为：

```html
<details open>
  <summary>See the details</summary>
  <p>This is a <strong>bold</strong> word.</p>
</details>
```
