---
title: "InnerDeindent"
---

# InnerDeindent

返回短代码开始标签与结束标签之间的内容并去除缩进，仅当调用时使用了结束标签才有效。

语法
:   SHORTCODE.InnerDeindent

返回值
:   template.HTML

与 [`Inner`](https://gohugo.io/methods/shortcode/inner/) 方法类似，`InnerDeindent` 返回开始和结束短代码标签之间的内容。但使用 `InnerDeindent` 时，内容之前的缩进会被移除。

这使我们能够有效绕过 [CommonMark](https://spec.commonmark.org/current/#indented-code-blocks) 规范中关于缩进的规则。

考虑这段 Markdown，一个无序列表，每个列表项内含一个缩略图小图库：

content/about.md

```
- Gallery one

    {{</* gallery */>}}
    ![kitten a](thumbnails/a.jpg)
    ![kitten b](thumbnails/b.jpg)
    {{</* /gallery */>}}

- Gallery two

    {{</* gallery */>}}
    ![kitten c](thumbnails/c.jpg)
    ![kitten d](thumbnails/d.jpg)
    {{</* /gallery */>}}
```

在上面的示例中，注意开始和结束短代码标签之间的内容缩进了四个空格。根据 CommonMark 规范，这被视为缩进代码块。

使用这个短代码时，用 `Inner` 代替 `InnerDeindent`：

layouts/\_shortcodes/gallery.html

```
<div class="gallery">
  {{ .Inner | strings.TrimSpace | .Page.RenderString }}
</div>
```

Hugo 把 Markdown 渲染为：

```
<ul>
  <li>
    <p>Gallery one</p>
    <div class="gallery">
      <pre><code>![kitten a](images/a.jpg)
      ![kitten b](images/b.jpg)
      </code></pre>
    </div>
  </li>
  <li>
    <p>Gallery two</p>
    <div class="gallery">
      <pre><code>![kitten c](images/c.jpg)
      ![kitten d](images/d.jpg)
      </code></pre>
    </div>
  </li>
</ul>
```

虽然按照 CommonMark 规范这在技术上是正确的，但这不是我们想要的。如果我们用 `InnerDeindent` 方法去掉缩进：

layouts/\_shortcodes/gallery.html

```
<div class="gallery">
  {{ .InnerDeindent | strings.TrimSpace | .Page.RenderString }}
</div>
```

Hugo 把 Markdown 渲染为：

```
<ul>
  <li>
    <p>Gallery one</p>
    <div class="gallery">
      <img src="images/a.jpg" alt="kitten a">
      <img src="images/b.jpg" alt="kitten b">
    </div>
  </li>
  <li>
    <p>Gallery two</p>
    <div class="gallery">
      <img src="images/c.jpg" alt="kitten c">
      <img src="images/d.jpg" alt="kitten d">
    </div>
  </li>
</ul>
```
