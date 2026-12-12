---
title: "figure 短代码"
weight: 2
---

# figure 短代码

使用 `figure` 短代码把 HTML `figure` 元素插入到内容中。

## 用法

`figure` 短代码渲染一个包含图片的 HTML `figure` 元素，并可附带链接、标题、图注和署名。

该短代码通过查找匹配的[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)来解析图片路径，找不到时回退到匹配的[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)。Hugo 会把远程 URL 原样传递；如果无法解析路径，它不会记录错误或警告。

把全局资源放在 `assets` 目录中。如果你的资源在 `static` 目录里且无法移动，请把下面两条目添加到项目配置中，把 `static` 目录挂载到 `assets` 目录：

```yaml
module:
  mounts:
  - source: assets
    target: assets
  - source: static
    target: assets
```

```toml
[module]
  [[module.mounts]]
    source = 'assets'
    target = 'assets'
  [[module.mounts]]
    source = 'static'
    target = 'assets'
```

```json
{
   "module": {
      "mounts": [
         {
            "source": "assets",
            "target": "assets"
         },
         {
            "source": "static",
            "target": "assets"
         }
      ]
   }
}
```

要覆盖 Hugo 内嵌的 `figure` 短代码，请把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_shortcodes/figure.html)复制到 `layouts/_shortcodes` 目录下的同名文件。

## 参数

`figure` 短代码接受命名参数。

`alt`
:   （`string`）`img` 元素的 `alt` 属性。如果你不设置该参数，Hugo 就使用转换为纯文本后的 `caption`。

`attr`
:   （`string`）署名，会从 Markdown 渲染为 HTML。Hugo 把署名放在图注之后、`figcaption` 元素内部。

`attrlink`
:   （`string`）包裹署名的锚点元素的 `href` 属性。

`caption`
:   （`string`）图注，会从 Markdown 渲染为 HTML。Hugo 把图注放在 `figcaption` 元素的底部。

`class`
:   （`string`）`figure` 元素的 `class` 属性。

`height`
:   （`int`）`img` 元素的 `height` 属性。

`link`
:   （`string`）包裹 `img` 元素的锚点元素的 `href` 属性。

`loading`
:   （`string`）`img` 元素的 `loading` 属性。

`rel`
:   （`string`）包裹 `img` 元素的锚点元素的 `rel` 属性。

`src`
:   （`string`）图片路径，通常是页面资源或全局资源。Hugo 用该值设置 `img` 元素的 `src` 属性。

`target`
:   （`string`）包裹 `img` 元素的锚点元素的 `target` 属性。

`title`
:   （`string`）标题，会被包裹在 `figcaption` 元素顶部的 `h4` 元素中。

`width`
:   （`int`）`img` 元素的 `width` 属性。

## 示例

`content/example.md`：

```text
{{</* figure
  src="https://gohugo.io/images/examples/zion-national-park.jpg"
  alt="A photograph of Zion National Park"
  link="https://www.nps.gov/zion/index.htm"
  caption="Zion National Park"
  class="ma0 w-75"
*/>}}
```

你的浏览器会显示为：

[![A photograph of Zion National Park](https://gohugo.io/images/examples/zion-national-park.jpg)](https://www.nps.gov/zion/index.htm)

Zion National Park

带标题和署名：

`content/example.md`：

```text
{{</* figure
  src="https://gohugo.io/images/examples/zion-national-park.jpg"
  alt="A photograph of Zion National Park"
  title="Zion National Park"
  caption="Southwestern Utah"
  attr="National Park Service"
  attrlink="https://www.nps.gov/"
*/>}}
```

你的浏览器会显示为：

![A photograph of Zion National Park](https://gohugo.io/images/examples/zion-national-park.jpg)

#### Zion National Park

Southwestern Utah
[National Park Service](https://www.nps.gov/)
