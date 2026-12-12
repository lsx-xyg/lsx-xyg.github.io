---
title: "OutputFormats"
---

# OutputFormats

返回 `OutputFormat` 对象切片，每个元素代表该页面启用的一种输出格式。

语法
:   PAGE.OutputFormats

返回值
:   []OutputFormat

*输出格式*是一组设置，定义 Hugo 在构建期间如何渲染文件。例如，`html`、`json` 和 `rss` 是内置输出格式。你可以创建多个输出格式，并根据[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)控制它们的生成，或为特定页面启用一种或多种输出格式。

`Page` 对象上的 `OutputFormats` 方法返回 `OutputFormat` 对象切片，每个对象代表为该页面启用的一种输出格式。参见[详情](https://gohugo.io/configuration/output-formats/)。

## 方法

在 `OutputFormats` 对象上使用这些方法。

`Canonical`
:   [v0.154.4 新增](https://github.com/gohugoio/hugo/releases/tag/v0.154.4)
:   (`page.OutputFormat`) 返回当前页面的[规范输出格式](https://gohugo.io/quick-reference/glossary/#canonical-output-format)（如果已定义）。捕获对象后，可使用其任何[相关方法](https://gohugo.io/methods/output-format/)。

    ```
    {{ with site.Home.OutputFormats.Canonical }}
      {{ .MediaType.Type }} → text/html
      {{ .MediaType.MainType }} → text
      {{ .MediaType.SubType }} → html
      {{ .Name }} → html
      {{ .Permalink }} → https://example.org/
      {{ .Rel }} → canonical
      {{ .RelPermalink }} → /
    {{ end }}
    ```

`Get`
:   (`page.OutputFormat`) 返回具有给定标识符的 `OutputFormat` 对象。捕获对象后，可使用其任何[相关方法](https://gohugo.io/methods/output-format/)。

    ```
    {{ with site.Home.OutputFormats.Get "rss" }}
      {{ .MediaType.Type }} → application/rss+xml
      {{ .MediaType.MainType }} → application
      {{ .MediaType.SubType }} → rss
      {{ .Name }} → rss
      {{ .Permalink }} → https://example.org/index.xml
      {{ .Rel }} → alternate
      {{ .RelPermalink }} → /index.xml
    {{ end }}
    ```

## 示例

此示例渲染一个 `link` 元素，指向当前页面的[规范输出格式](https://gohugo.io/quick-reference/glossary/#canonical-output-format)：

```
{{ with .OutputFormats.Canonical }}
  {{ printf "<link rel=%q type=%q href=%q>" .Rel .MediaType.Type .Permalink | safeHTML }}
{{ end }}
```

为当前页面渲染一个指向 `rss` 输出格式的锚元素：

```
{{ with .OutputFormats.Get "rss" }}
  <a href="{{ .RelPermalink }}">RSS Feed</a>
{{ end }}
```

请阅读[链接到输出格式](https://gohugo.io/configuration/output-formats/#link-to-output-formats)一节，以理解上面写法的重要性。
