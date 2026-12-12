---
title: "表格渲染钩子"
weight: 8
---

# 表格渲染钩子

创建表格渲染钩子模板，覆盖 Markdown 表格到 HTML 的渲染。

## 用途

表格渲染钩子是一种 [Markdown 渲染钩子](https://gohugo.io/render-hooks/introduction/)，用于覆盖 Markdown 表格到 HTML 的转换。可用它改变表格标记，例如把表格包裹在容器元素中，或给单元格添加类。

## 上下文

表格渲染钩子模板接收以下[上下文](https://gohugo.io/quick-reference/glossary/#context)：

`Attributes`
:   （`map`）[Markdown 属性](https://gohugo.io/content-management/markdown-attributes/)，在按如下方式配置项目时可用：

    hugo.yaml

```
markup:
  goldmark:
    parser:
      attribute:
        block: true
```

    hugo.toml

```
[markup]
  [markup.goldmark]
    [markup.goldmark.parser]
      [markup.goldmark.parser.attribute]
        block = true
```

    hugo.json

```
{
   "markup": {
      "goldmark": {
         "parser": {
            "attribute": {
               "block": true
            }
         }
      }
   }
}
```

`Ordinal`
:   （`int`）表格在页面上的从零开始的序号。

`Page`
:   （`page`）对当前页面的引用。

`PageInner`
:   （`page`）当渲染由 [`RenderShortcodes`](https://gohugo.io/methods/page/rendershortcodes/) 方法插入的内容时，对[嵌套页面](https://gohugo.io/render-hooks/introduction/#nested-pages)的引用。否则，对当前页面的引用。

`Position`
:   （[`text.Position`](https://gohugo.io/quick-reference/data-types/#source-position)）表格在页面内容中的位置。计算位置可能开销较大，因此只在记录错误或警告时调用此方法。

`TBody`
:   （`slice`）表体行的切片，其中每行是表格单元格的切片。

`THead`
:   （`slice`）表头行的切片，其中每行是表格单元格的切片。

可对 `THead` 和 `TBody` 切片中的每个表格单元格使用以下方法：

`Alignment`
:   （`string`）返回表格单元格中文本的对齐方式，为 `left`、`center` 或 `right` 之一。

`Text`
:   （`template.HTML`）返回表格单元格中的文本。

## 模板选择

Hugo 使用[模板查找顺序](https://gohugo.io/templates/lookup-order/)从 `_markup` 目录中选择表格渲染钩子模板。把模板命名为 `render-table.html`，可选择在文件名中包含页面种类、自定义布局、输出格式和语言标识符，如 `render-table.rss.xml`。把 `_markup` 目录放在 `layouts` 目录的任意层级，可以把模板限制在给定章节的页面上。

## 示例

在默认配置下，Hugo 按照 [GitHub Flavored Markdown 规范](https://github.github.com/gfm/#tables-extension-)渲染 Markdown 表格。要创建一个做同样事情的渲染钩子：

layouts/\_markup/render-table.html

```
<table
  {{- range $k, $v := .Attributes }}
    {{- if $v }}
      {{- printf " %s=%q" $k $v | safeHTMLAttr }}
    {{- end }}
  {{- end }}>
  <thead>
    {{- range .THead }}
      <tr>
        {{- range . }}
          <th
            {{- with .Alignment }}
              {{- printf " style=%q" (printf "text-align: %s" .) | safeHTMLAttr }}
            {{- end -}}
          >
            {{- .Text -}}
          </th>
        {{- end }}
      </tr>
    {{- end }}
  </thead>
  <tbody>
    {{- range .TBody }}
      <tr>
        {{- range . }}
          <td
            {{- with .Alignment }}
              {{- printf " style=%q" (printf "text-align: %s" .) | safeHTMLAttr }}
            {{- end -}}
          >
            {{- .Text -}}
          </td>
        {{- end }}
      </tr>
    {{- end }}
  </tbody>
</table>
```
