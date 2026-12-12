---
title: "Fragments"
---

# Fragments

返回给定页面内各个片段（标题锚点）构成的数据结构。

语法
:   PAGE.Fragments

返回值
:   tableofcontents.Fragments

在 URL（无论绝对还是相对）中，[片段](https://gohugo.io/quick-reference/glossary/#fragment)链接到页面上某个 HTML 元素的 `id` 属性。

```
/articles/article-1#section-2
------------------- ---------
       path         fragment
```

Hugo 为页面内容中每个 Markdown [ATX](https://spec.commonmark.org/current/#atx-headings) 和 [setext](https://spec.commonmark.org/current/#setext-headings) 标题分配一个 `id` 属性。你可以根据需要用[Markdown 属性](https://gohugo.io/quick-reference/glossary/#markdown-attribute)覆盖 `id`。这在[目录](https://gohugo.io/methods/page/tableofcontents/)（TOC）中的条目与页面上的标题之间建立了关联。

使用 `Page` 对象上的 `Fragments` 方法，可通过 `Fragments.ToHTML` 方法或[遍历](https://gohugo.io/quick-reference/glossary/#walk) `Fragments.Map` 数据结构来创建目录。使用下面的方法检查、校验和渲染页面片段。

要获取在命名作用域中渲染的内容片段，请在 `Page` 对象上调用 [`Markup.Fragments`](https://gohugo.io/methods/page/markup/#fragments)。

## 方法

在 `Fragments` 对象上使用这些方法。

`Headings`
:   (`slice`) 页面上所有标题的 map 切片，每个标题对应一个一级键。每个 map 包含以下键：`ID`、`Level`、`Title` 和 `Headings`。要检查数据结构：

    ```
    <pre>{{ debug.Dump .Fragments.Headings }}</pre>
    ```

`HeadingsMap`
:   (`map`) 页面上所有标题的嵌套 map。每个 map 包含以下键：`ID`、`Level`、`Title` 和 `Headings`。要检查数据结构：

    ```
    <pre>{{ debug.Dump .Fragments.HeadingsMap }}</pre>
    ```

`Identifiers`
:   (`slice`) 一个切片，包含页面上每个标题的 `id` 属性。若如此配置，还会包含页面上每个描述术语（即 `dt` 元素）的 `id` 属性。

    参见[配置 Markup](https://gohugo.io/configuration/markup/#parserautodefinitiontermid)。

    检查数据结构：

    ```
    <pre>{{ debug.Dump .Fragments.Identifiers }}</pre>
    ```

`Identifiers.Contains ID`
:   (`bool`) 报告页面上是否有一个或多个标题具有给定 `id` 属性，可用于验证链接中的片段[渲染钩子](https://gohugo.io/quick-reference/glossary/#render-hook)。

    ```
    {{ .Fragments.Identifiers.Contains "section-2" }} → true
    ```

`Identifiers.Count ID`
:   (`int`) 页面上具有给定 `id` 属性的标题数量，可用于检测重复。

    ```
    {{ .Fragments.Identifiers.Count "section-2" }} → 1
    ```

`ToHTML`
:   (`template.HTML`) 以嵌套列表形式返回目录，有序或无序，与 [`TableOfContents`](https://gohugo.io/methods/page/tableofcontents/) 方法返回的 HTML 相同。此方法接受三个参数：起始层级（`int`）、结束层级（`int`）和一个布尔值（`true` 返回有序列表，`false` 返回无序列表）。

    当你想要独立于项目配置中的目录设置来控制起始层级、结束层级或列表类型时，请使用此方法。

    ```
    {{ $startLevel := 2 }}
    {{ $endLevel := 3 }}
    {{ $ordered := true }}
    {{ .Fragments.ToHTML $startLevel $endLevel $ordered }}
    ```

    Hugo 渲染结果为：

    ```
    <nav id="TableOfContents">
      <ol>
        <li><a href="#section-1">Section 1</a>
          <ol>
            <li><a href="#section-11">Section 1.1</a></li>
            <li><a href="#section-12">Section 1.2</a></li>
          </ol>
        </li>
        <li><a href="#section-2">Section 2</a></li>
      </ol>
    </nav>
    ```

## 注释

在渲染钩子中使用 `Fragments` 方法是安全的，即使对当前页面也是如此。

在短代码中使用 `Fragments` 方法时，请使用[标准记法](https://gohugo.io/content-management/shortcodes/#notation)调用短代码。如果使用[Markdown 记法](https://gohugo.io/content-management/shortcodes/#notation)，渲染后的短代码会被纳入片段 map 的创建，导致循环依赖。
