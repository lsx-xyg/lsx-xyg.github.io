---
title: "transform.XMLEscape"
weight: 14
---

# transform.XMLEscape

返回先移除不允许的字符、再把结果转义为 XML 等价形式后的给定字符串。

语法
:   transform.XMLEscape INPUT

返回值
:   string

## 用法

`transform.XMLEscape` 函数先移除 XML 规范中定义的[不允许的字符](https://www.w3.org/TR/xml/#charsets)，再把结果中的下列字符替换为 [HTML 实体](https://developer.mozilla.org/en-US/docs/Glossary/Entity)：

- `"` → `&#34;`
- `'` → `&#39;`
- `&` → `&amp;`
- `<` → `&lt;`
- `>` → `&gt;`
- `\t` → `&#x9;`
- `\n` → `&#xA;`
- `\r` → `&#xD;`

在 HTML 模板中打印结果时，Hugo 会对实体再次转义。要避免重复转义，请把结果传入 [`safe.HTML`](https://gohugo.io/functions/safe/html/) 函数。详见[安全类型](https://gohugo.io/quick-reference/data-types/#safe-types)。

## 示例

```
{{ transform.XMLEscape "<p>abc</p>" }} → &lt;p&gt;abc&lt;/p&gt;
```

对比使用与不使用 `safe.HTML` 的结果，展示原始 HTML 输出：

```
{{ transform.XMLEscape "<p>abc</p>" }} → &amp;lt;p&amp;gt;abc&amp;lt;/p&amp;gt;
{{ transform.XMLEscape "<p>abc</p>" | safeHTML }} → &lt;p&gt;abc&lt;/p&gt;
```

在 RSS 模板中：

`layouts/rss.xml`

```
<description>{{ .Summary | transform.XMLEscape | safeHTML }}</description>
```
