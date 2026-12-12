---
title: "Inner"
---

# Inner

返回短代码开始标签与结束标签之间的内容，仅当调用时使用了结束标签才有效。

语法
:   SHORTCODE.Inner

返回值
:   template.HTML

这些内容：

content/services.md

```
{{</* card title="Product Design" */>}}
We design the **best** widgets in the world.
{{</* /card */>}}
```

使用这个短代码：

layouts/\_shortcodes/card.html

```
<div class="card">
  {{ with .Get "title" }}
    <div class="card-title">{{ . }}</div>
  {{ end }}
  <div class="card-content">
    {{ .Inner | strings.TrimSpace }}
  </div>
</div>
```

渲染为：

```
<div class="card">
  <div class="card-title">Product Design</div>
  <div class="card-content">
    We design the **best** widgets in the world.
  </div>
</div>
```

开始和结束短代码标签之间的内容可能包含前导和/或尾部换行，具体取决于其在 Markdown 中的位置。使用如上所示的 [`strings.TrimSpace`](https://pkg.go.dev/strings#TrimSpace) 或相关方法，或参照示例中的 [`strings.FindRE`](https://gohugo.io/functions/strings/findre/) 检查并处理空白。

在上面的示例中，`Inner` 返回的值是 Markdown，但它被当作纯文本渲染。请用以下任一方法把 Markdown 渲染为 HTML。

## 使用 RenderString

让我们修改上面的示例，把 `Inner` 返回的值通过 `Page` 对象上的 [`RenderString`](https://gohugo.io/methods/page/renderstring/) 方法传递：

layouts/\_shortcodes/card.html

```
<div class="card">
  {{ with .Get "title" }}
    <div class="card-title">{{ . }}</div>
  {{ end }}
  <div class="card-content">
    {{ .Inner | strings.TrimSpace | .Page.RenderString }}
  </div>
</div>
```

Hugo 渲染结果为：

```
<div class="card">
  <div class="card-title">Product design</div>
  <div class="card-content">
    We produce the <strong>best</strong> widgets in the world.
  </div>
</div>
```

你可以用 [`markdownify`](https://gohugo.io/functions/transform/markdownify/) 函数代替 `RenderString` 方法，但后者更灵活。参见[详情](https://gohugo.io/methods/page/renderstring/)。

## 替代写法

不要用 `{{</* */>}}` 记法调用短代码，而应使用 `{{%/* */%}}` 记法：

content/services.md

```
{{%/* card title="Product Design" */%}}
We design the **best** widgets in the world.
{{%/* /card */%}}
```

当你使用 `{{%/* */%}}` 记法时，Hugo 把整个短代码当作 Markdown 渲染，因此需要做以下改动。

首先，配置渲染器以允许 Markdown 中使用原始 HTML：

hugo.

yaml

toml

json

```
markup:
  goldmark:
    renderer:
      unsafe: true
```

```
[markup]
  [markup.goldmark]
    [markup.goldmark.renderer]
      unsafe = true
```

```
{
   "markup": {
      "goldmark": {
         "renderer": {
            "unsafe": true
         }
      }
   }
}
```

如果内容由*你*掌控，此配置并不危险。更多请阅读 Hugo 的[安全模型](https://gohugo.io/about/security/)。

其次，因为我们把整个短代码当作 Markdown 渲染，必须遵守 [CommonMark](https://spec.commonmark.org/current/) 规范中关于[缩进](https://spec.commonmark.org/current/#indented-code-blocks)和包含[原始 HTML 块](https://spec.commonmark.org/current/#html-blocks)的规则。

layouts/\_shortcodes/card.html

```
<div class="card">
  {{ with .Get "title" }}
  <div class="card-title">{{ . }}</div>
  {{ end }}
  <div class="card-content">

  {{ .Inner | strings.TrimSpace }}
  </div>
</div>
```

本例与前一个例子的区别很微妙但却是必需的。注意缩进的变化、空行的增加以及 `RenderString` 方法的移除。

```
--- layouts/_shortcodes/a.html
+++ layouts/_shortcodes/b.html
@@ -1,8 +1,9 @@
 <div class="card">
   {{ with .Get "title" }}
-    <div class="card-title">{{ . }}</div>
+  <div class="card-title">{{ . }}</div>
   {{ end }}
   <div class="card-content">
-    {{ .Inner | strings.TrimSpace | .Page.RenderString }}
+
+  {{ .Inner | strings.TrimSpace }}
   </div>
 </div>
```

使用[Markdown 记法](https://gohugo.io/content-management/shortcodes/#notation)调用短代码时，不要用 `RenderString` 或 `markdownify` 处理 `Inner` 值。
