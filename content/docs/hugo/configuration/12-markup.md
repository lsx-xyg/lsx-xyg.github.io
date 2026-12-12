---
title: "标记（markup）"
weight: 12
---

# 配置标记（markup）

配置标记（markup）渲染。

## 默认处理器

在默认配置下，Hugo 使用 [Goldmark](https://github.com/yuin/goldmark/) 把 Markdown 渲染为 HTML。

hugo.

yaml

toml

json

```
markup:
  defaultMarkdownHandler: goldmark
```

```
[markup]
  defaultMarkdownHandler = 'goldmark'
```

```
{
   "markup": {
      "defaultMarkdownHandler": "goldmark"
   }
}
```

以 `.md`、`.mdown` 或 `.markdown` 结尾的文件会作为 Markdown 处理，除非你在 front matter 中用 `markup` 字段显式设置了不同的格式。

要为 Markdown 文件使用其它渲染器，请在项目配置中指定 `asciidocext`、`org`、`pandoc` 或 `rst` 之一。

| `defaultMarkdownHandler` | 渲染器 |
| --- | --- |
| `asciidocext` | [AsciiDoc](https://asciidoc.org/) |
| `goldmark` | [Goldmark](https://github.com/yuin/goldmark/) |
| `org` | [Emacs Org Mode](https://orgmode.org/) |
| `pandoc` | [Pandoc](https://pandoc.org/) |
| `rst` | [reStructuredText](https://docutils.sourceforge.io/rst.html) |

要使用 AsciiDoc、Pandoc 或 reStructuredText，你必须安装相应的渲染器并更新[安全策略](https://gohugo.io/configuration/security/)。

除非你需要某个替代 Markdown 处理器提供的独特能力，否则我们强烈建议使用默认设置。Goldmark 快速、维护良好、符合 [CommonMark](https://spec.commonmark.org/current/) 规范，并且兼容 [GitHub Flavored Markdown](https://github.github.com/gfm/)（GFM）。

## Goldmark

以下是 Goldmark Markdown 渲染器的默认配置：

hugo.

yaml

toml

json

```
markup:
  goldmark:
    duplicateResourceFiles: false
    extensions:
      cjk:
        eastAsianLineBreaks: false
        eastAsianLineBreaksStyle: simple
        enable: false
        escapedSpace: false
      definitionList: true
      extras:
        delete:
          enable: false
        insert:
          enable: false
        mark:
          enable: false
        subscript:
          enable: false
        superscript:
          enable: false
      footnote:
        backlinkHTML: '&#x21a9;&#xfe0e;'
        enable: true
        enableAutoIDPrefix: false
      linkify: true
      linkifyProtocol: https
      passthrough:
        delimiters:
          block: &block
[]
          inline: &block *block
        enable: false
      strikethrough: true
      table: true
      taskList: true
      typographer:
        apostrophe: '&rsquo;'
        disable: false
        ellipsis: '&hellip;'
        emDash: '&mdash;'
        enDash: '&ndash;'
        leftAngleQuote: '&laquo;'
        leftDoubleQuote: '&ldquo;'
        leftSingleQuote: '&lsquo;'
        rightAngleQuote: '&raquo;'
        rightDoubleQuote: '&rdquo;'
        rightSingleQuote: '&rsquo;'
    parser:
      attribute:
        block: false
        title: true
      autoDefinitionTermID: false
      autoHeadingID: true
      autoIDType: github
      wrapStandAloneImageWithinParagraph: true
    renderHooks:
      image:
        useEmbedded: fallback
      link:
        useEmbedded: fallback
    renderer:
      hardWraps: false
      unsafe: false
      xhtml: false
```

```
[markup]
  [markup.goldmark]
    duplicateResourceFiles = false
    [markup.goldmark.extensions]
      definitionList = true
      linkify = true
      linkifyProtocol = 'https'
      strikethrough = true
      table = true
      taskList = true
      [markup.goldmark.extensions.cjk]
        eastAsianLineBreaks = false
        eastAsianLineBreaksStyle = 'simple'
        enable = false
        escapedSpace = false
      [markup.goldmark.extensions.extras]
        [markup.goldmark.extensions.extras.delete]
          enable = false
        [markup.goldmark.extensions.extras.insert]
          enable = false
        [markup.goldmark.extensions.extras.mark]
          enable = false
        [markup.goldmark.extensions.extras.subscript]
          enable = false
        [markup.goldmark.extensions.extras.superscript]
          enable = false
      [markup.goldmark.extensions.footnote]
        backlinkHTML = '&#x21a9;&#xfe0e;'
        enable = true
        enableAutoIDPrefix = false
      [markup.goldmark.extensions.passthrough]
        enable = false
        [markup.goldmark.extensions.passthrough.delimiters]
          block = []
          inline = []
      [markup.goldmark.extensions.typographer]
        apostrophe = '&rsquo;'
        disable = false
        ellipsis = '&hellip;'
        emDash = '&mdash;'
        enDash = '&ndash;'
        leftAngleQuote = '&laquo;'
        leftDoubleQuote = '&ldquo;'
        leftSingleQuote = '&lsquo;'
        rightAngleQuote = '&raquo;'
        rightDoubleQuote = '&rdquo;'
        rightSingleQuote = '&rsquo;'
    [markup.goldmark.parser]
      autoDefinitionTermID = false
      autoHeadingID = true
      autoIDType = 'github'
      wrapStandAloneImageWithinParagraph = true
      [markup.goldmark.parser.attribute]
        block = false
        title = true
    [markup.goldmark.renderHooks]
      [markup.goldmark.renderHooks.image]
        useEmbedded = 'fallback'
      [markup.goldmark.renderHooks.link]
        useEmbedded = 'fallback'
    [markup.goldmark.renderer]
      hardWraps = false
      unsafe = false
      xhtml = false
```

```
{
   "markup": {
      "goldmark": {
         "duplicateResourceFiles": false,
         "extensions": {
            "cjk": {
               "eastAsianLineBreaks": false,
               "eastAsianLineBreaksStyle": "simple",
               "enable": false,
               "escapedSpace": false
            },
            "definitionList": true,
            "extras": {
               "delete": {
                  "enable": false
               },
               "insert": {
                  "enable": false
               },
               "mark": {
                  "enable": false
               },
               "subscript": {
                  "enable": false
               },
               "superscript": {
                  "enable": false
               }
            },
            "footnote": {
               "backlinkHTML": "\u0026#x21a9;\u0026#xfe0e;",
               "enable": true,
               "enableAutoIDPrefix": false
            },
            "linkify": true,
            "linkifyProtocol": "https",
            "passthrough": {
               "delimiters": {
                  "block": [],
                  "inline": []
               },
               "enable": false
            },
            "strikethrough": true,
            "table": true,
            "taskList": true,
            "typographer": {
               "apostrophe": "\u0026rsquo;",
               "disable": false,
               "ellipsis": "\u0026hellip;",
               "emDash": "\u0026mdash;",
               "enDash": "\u0026ndash;",
               "leftAngleQuote": "\u0026laquo;",
               "leftDoubleQuote": "\u0026ldquo;",
               "leftSingleQuote": "\u0026lsquo;",
               "rightAngleQuote": "\u0026raquo;",
               "rightDoubleQuote": "\u0026rdquo;",
               "rightSingleQuote": "\u0026rsquo;"
            }
         },
         "parser": {
            "attribute": {
               "block": false,
               "title": true
            },
            "autoDefinitionTermID": false,
            "autoHeadingID": true,
            "autoIDType": "github",
            "wrapStandAloneImageWithinParagraph": true
         },
         "renderHooks": {
            "image": {
               "useEmbedded": "fallback"
            },
            "link": {
               "useEmbedded": "fallback"
            }
         },
         "renderer": {
            "hardWraps": false,
            "unsafe": false,
            "xhtml": false
         }
      }
   }
}
```

### 扩展

下面的扩展（Extras 和 Passthrough 除外）默认启用。

| 扩展 | 文档 | 已启用 |
| --- | --- | --- |
| `cjk` | [Goldmark Extensions: CJK](https://github.com/yuin/goldmark?tab=readme-ov-file#cjk-extension) | ✔️ |
| `definitionList` | [PHP Markdown Extra: Definition lists](https://michelf.ca/projects/php-markdown/extra/#def-list) | ✔️ |
| `extras` | [Hugo Goldmark Extensions: Extras](https://github.com/gohugoio/hugo-goldmark-extensions?tab=readme-ov-file#extras-extension) |  |
| `footnote` | [PHP Markdown Extra: Footnotes](https://michelf.ca/projects/php-markdown/extra/#footnotes) | ✔️ |
| `linkify` | [GitHub Flavored Markdown: Autolinks](https://github.github.com/gfm/#autolinks-extension-) | ✔️ |
| `passthrough` | [Hugo Goldmark Extensions: Passthrough](https://github.com/gohugoio/hugo-goldmark-extensions?tab=readme-ov-file#passthrough-extension) |  |
| `strikethrough` | [GitHub Flavored Markdown: Strikethrough](https://github.github.com/gfm/#strikethrough-extension-) | ✔️ |
| `table` | [GitHub Flavored Markdown: Tables](https://github.github.com/gfm/#tables-extension-) | ✔️ |
| `taskList` | [GitHub Flavored Markdown: Task list items](https://github.github.com/gfm/#task-list-items-extension-) | ✔️ |
| `typographer` | [Goldmark Extensions: Typographer](https://github.com/yuin/goldmark?tab=readme-ov-file#typographer-extension) | ✔️ |

#### Extras

在 Markdown 中启用[删除文本](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/del)、[插入文本](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ins)、[标记文本](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/mark)、[下标](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/sub)和[上标](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/sup)元素。

| 元素 | Markdown | 渲染结果 |
| --- | --- | --- |
| 删除文本 | `~~foo~~` | `<del>foo</del>` |
| 插入文本 | `++bar++` | `<ins>bar</ins>` |
| 标记文本 | `==baz==` | `<mark>baz</mark>` |
| 下标 | `H~2~O` | `H<sub>2</sub>O` |
| 上标 | `1^st^` | `1<sup>st</sup>` |

为避免冲突[1](#fn:1)，如果你启用了 Extras 扩展的"下标"功能，就必须禁用 Strikethrough 扩展：

hugo.

yaml

toml

json

```
markup:
  goldmark:
    extensions:
      extras:
        subscript:
          enable: true
      strikethrough: false
```

```
[markup]
  [markup.goldmark]
    [markup.goldmark.extensions]
      strikethrough = false
      [markup.goldmark.extensions.extras]
        [markup.goldmark.extensions.extras.subscript]
          enable = true
```

```
{
   "markup": {
      "goldmark": {
         "extensions": {
            "extras": {
               "subscript": {
                  "enable": true
               }
            },
            "strikethrough": false
         }
      }
   }
}
```

如果禁用 Strikethrough 扩展后你仍然需要显示删除文本，请启用 Extras 扩展的"删除文本"功能：

hugo.

yaml

toml

json

```
markup:
  goldmark:
    extensions:
      extras:
        delete:
          enable: true
      strikethrough: false
```

```
[markup]
  [markup.goldmark]
    [markup.goldmark.extensions]
      strikethrough = false
      [markup.goldmark.extensions.extras]
        [markup.goldmark.extensions.extras.delete]
          enable = true
```

```
{
   "markup": {
      "goldmark": {
         "extensions": {
            "extras": {
               "delete": {
                  "enable": true
               }
            },
            "strikethrough": false
         }
      }
   }
}
```

使用该配置时，要把文本格式化为删除线，请用双波浪线把它包起来。

#### 脚注

脚注扩展默认启用，它允许在 Markdown 中包含脚注。

`enable`
:   **v0.151.0 新增**
:   （`bool`）是否启用脚注扩展。默认为 `true`。

`backlinkHTML`
:   **v0.151.0 新增**
:   （`string`）显示在脚注末尾、把用户链接回正文对应引用处的 HTML。默认是 ↩︎（一个返回箭头符号）。

`enableAutoIDPrefix`
:   **v0.151.0 新增**
:   （`bool`）是否给脚注 ID 加一个唯一前缀，以防止多个文档一起渲染时发生冲突。该前缀对每个[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)唯一，这意味着该前缀在语言等内容维度之间并不唯一。默认为 `false`。

#### Passthrough

启用 Passthrough 扩展，可以用 LaTeX 标记在 Markdown 中包含数学公式和表达式。详见 [Markdown 中的数学](https://gohugo.io/content-management/mathematics/)。

#### Typographer

Typographer 扩展会按下表把某些字符组合替换为 HTML 实体：

| Markdown | 替换为 | 说明 |
| --- | --- | --- |
| `...` | `&hellip;` | 水平省略号 |
| `'` | `&rsquo;` | 撇号 |
| `--` | `&ndash;` | 短破折号（en dash） |
| `---` | `&mdash;` | 长破折号（em dash） |
| `«` | `&laquo;` | 左尖引号 |
| `“` | `&ldquo;` | 左双引号 |
| `‘` | `&lsquo;` | 左单引号 |
| `»` | `&raquo;` | 右尖引号 |
| `”` | `&rdquo;` | 右双引号 |
| `’` | `&rsquo;` | 右单引号 |

### 设置

上面这些 Goldmark 设置大多不言自明，但有些需要解释。

`duplicateResourceFiles`
:   （`bool`）在多语言单主机项目中，是否为每种语言复制共享的页面资源。详见[多语言页面资源](https://gohugo.io/content-management/page-resources/#multilingual)。默认为 `false`。

`parser.wrapStandAloneImageWithinParagraph`
:   （`bool`）渲染时，是否把周围没有相邻内容的图片元素包裹在 `p` 元素中。这是 Markdown 的默认行为。使用[图片渲染钩子](https://gohugo.io/render-hooks/images/)把独立图片渲染为 `figure` 元素时，请设为 `false`。默认为 `true`。

`parser.autoDefinitionTermID`
:   **v0.144.0 新增**
:   （`bool`）是否自动为描述列表项（即 `dt` 元素）添加 `id` 属性。为 `true` 时，每个 `dt` 元素的 `id` 属性可通过 `Page` 对象上的 [`Fragments.Identifiers`](https://gohugo.io/methods/page/fragments/#identifiers) 方法访问。

`parser.autoHeadingID`
:   （`bool`）是否自动为标题（即 `h1`、`h2`、`h3`、`h4`、`h5`、`h6` 元素）添加 `id` 属性。

`parser.autoIDType`
:   （`string`）自动生成 `id` 属性所用的策略，取 `github`、`github-ascii` 或 `blackfriday` 之一。默认为 `github`。

    - `github`：生成与 GitHub 兼容的 `id` 属性
    - `github-ascii`：在重音规范化之后丢弃任何非 ASCII 字符
    - `blackfriday`：生成与 Blackfriday Markdown 渲染器兼容的 `id` 属性

    这也是 [`urls.Anchorize`](https://gohugo.io/functions/urls/anchorize/) 函数使用的策略。

`parser.attribute.block`
:   （`bool`）是否为块级元素启用 [Markdown 属性](https://gohugo.io/content-management/markdown-attributes/)。默认为 `false`。

`parser.attribute.title`
:   （`bool`）是否为标题启用 [Markdown 属性](https://gohugo.io/content-management/markdown-attributes/)。默认为 `true`。

`renderHooks.image.enableDefault`
:   **v0.148.0 已废弃**
:   请改用 `renderHooks.image.useEmbedded` 设置。

`renderHooks.image.useEmbedded`
:   **v0.148.0 新增**
:   （`string`）何时使用[内嵌图片渲染钩子](https://gohugo.io/render-hooks/images/#embedded-render-hook)。取 `fallback`、`always` 或 `never` 之一。默认为 `fallback`。

    **v0.171.0 新增**

    默认值从 `auto` 改为 `fallback`。`auto` 值是 `fallback` 的别名，为向后兼容而保留。

    - `fallback`：仅当你的项目及其模块没有定义自定义图片渲染钩子时，才使用内嵌图片渲染钩子。否则 Hugo 使用自定义图片渲染钩子。
    - `always`：始终使用内嵌图片渲染钩子，即使你的项目或其模块定义了自定义图片渲染钩子。
    - `never`：从不使用内嵌图片渲染钩子。如果你的项目或其模块定义了自定义图片渲染钩子，Hugo 会改用它们。

`renderHooks.link.enableDefault`
:   **v0.148.0 已废弃**
:   请改用 `renderHooks.link.useEmbedded` 设置。

`renderHooks.link.useEmbedded`
:   （`string`）何时使用[内嵌链接渲染钩子](https://gohugo.io/render-hooks/links/#embedded-render-hook)。取 `fallback`、`always` 或 `never` 之一。默认为 `fallback`。

    **v0.171.0 新增**

    默认值从 `auto` 改为 `fallback`。`auto` 值是 `fallback` 的别名，为向后兼容而保留。

    - `fallback`：仅当你的项目及其模块没有定义自定义链接渲染钩子时，才使用内嵌链接渲染钩子。否则 Hugo 使用自定义链接渲染钩子。
    - `always`：始终使用内嵌链接渲染钩子，即使你的项目或其模块定义了自定义链接渲染钩子。
    - `never`：从不使用内嵌链接渲染钩子。如果你的项目或其模块定义了自定义链接渲染钩子，Hugo 会改用它们。

`renderer.hardWraps`
:   （`bool`）是否把段落内的换行符替换为 `br` 元素。默认为 `false`。

`renderer.unsafe`
:   （`bool`）是否渲染 Markdown 中混入的原始 HTML。除非内容由你掌控，否则这并不安全。默认为 `false`。

## AsciiDoc

以下是 AsciiDoc 渲染器的默认配置：

hugo.

yaml

toml

json

```
markup:
  asciiDocExt:
    attributes: {}
    backend: html5
    extensions: []
    failureLevel: fatal
    noHeaderOrFooter: true
    preserveTOC: false
    safeMode: unsafe
    sectionNumbers: false
    trace: false
    verbose: false
    workingFolderCurrent: false
```

```
[markup]
  [markup.asciiDocExt]
    backend = 'html5'
    extensions = []
    failureLevel = 'fatal'
    noHeaderOrFooter = true
    preserveTOC = false
    safeMode = 'unsafe'
    sectionNumbers = false
    trace = false
    verbose = false
    workingFolderCurrent = false
    [markup.asciiDocExt.attributes]
```

```
{
   "markup": {
      "asciiDocExt": {
         "attributes": {},
         "backend": "html5",
         "extensions": [],
         "failureLevel": "fatal",
         "noHeaderOrFooter": true,
         "preserveTOC": false,
         "safeMode": "unsafe",
         "sectionNumbers": false,
         "trace": false,
         "verbose": false,
         "workingFolderCurrent": false
      }
   }
}
```

### 设置

`attributes`
:   （`map`）键值对映射，每一对都是一个文档属性。参见 Asciidoctor 的[属性](https://asciidoctor.org/docs/asciidoc-syntax-quick-reference/#attributes-and-substitutions)。

`backend`
:   （`string`）后端输出文件格式。默认为 `html5`。

`extensions`
:   （`[]string`）已启用扩展的数组，例如 `asciidoctor-html5s`、`asciidoctor-bibtex` 或 `asciidoctor-diagram`。

    为降低安全风险，扩展数组中的条目不能包含正斜杠（`/`）、反斜杠（`\`）或句点。由于这一限制，扩展必须位于 Ruby 的 `$LOAD_PATH` 中。

`failureLevel`
:   （`string`）触发非零退出码（失败）的最低日志级别。默认为 `fatal`。

`noHeaderOrFooter`
:   （`bool`）是否输出可嵌入的文档，即排除页眉、页脚以及文档正文之外的一切内容。默认为 `true`。

`preserveTOC`
:   （`bool`）是否保留 Asciidoctor 渲染的目录（TOC）。默认情况下，为使 TOC 与现有主题兼容，Hugo 会移除 Asciidoctor 渲染的 TOC。要渲染 TOC，请在模板中使用 `Page` 对象上的 [`TableOfContents`](https://gohugo.io/methods/page/tableofcontents/) 方法。默认为 `false`。

`safeMode`
:   （`string`）安全模式级别，取 `unsafe`、`safe`、`server` 或 `secure` 之一。默认为 `unsafe`。

`sectionNumbers`
:   （`bool`）是否为每个 section 标题编号。默认为 `false`。

`trace`
:   （`bool`）是否在错误中包含回溯信息。默认为 `false`。

`verbose`
:   （`bool`）是否把处理信息和配置文件检查详细信息冗余输出到 stderr。默认为 `false`。

`workingFolderCurrent`
:   （`bool`）是否把工作目录设为正在处理的 AsciiDoc 文件所在目录，以便[包含文件（includes）](https://docs.asciidoctor.org/asciidoc/latest/syntax-quick-reference/#includes)能使用相对路径。设为 `true` 可用 [asciidoctor-diagram](https://asciidoctor.org/docs/asciidoctor-diagram/) 扩展渲染图表。默认为 `false`。

### 配置示例

hugo.

yaml

toml

json

```
markup:
  asciidocExt:
    attributes:
      my-attribute-name: my value
      my-base-url: https://example.org/
    backend: html5s
    extensions:
    - asciidoctor-html5s
    - asciidoctor-diagram
    workingFolderCurrent: true
```

```
[markup]
  [markup.asciidocExt]
    backend = 'html5s'
    extensions = ['asciidoctor-html5s', 'asciidoctor-diagram']
    workingFolderCurrent = true
    [markup.asciidocExt.attributes]
      my-attribute-name = 'my value'
      my-base-url = 'https://example.org/'
```

```
{
   "markup": {
      "asciidocExt": {
         "attributes": {
            "my-attribute-name": "my value",
            "my-base-url": "https://example.org/"
         },
         "backend": "html5s",
         "extensions": [
            "asciidoctor-html5s",
            "asciidoctor-diagram"
         ],
         "workingFolderCurrent": true
      }
   }
}
```

### 语法高亮

按以下步骤启用语法高亮。

Step 1
:   在项目配置中设置 `source-highlighter` 属性。例如：

    hugo.

    yaml

    toml

    json

```
markup:
  asciidocExt:
    attributes:
      source-highlighter: rouge
```

```
[markup]
  [markup.asciidocExt]
    [markup.asciidocExt.attributes]
      source-highlighter = 'rouge'
```

```
{
   "markup": {
      "asciidocExt": {
         "attributes": {
            "source-highlighter": "rouge"
         }
      }
   }
}
```

Step 2
:   生成高亮器的 CSS。例如：

```
rougify style monokai.sublime > assets/css/highlight.css
```

Step 3
:   在你的 *base* 模板中添加指向该 CSS 文件的链接：

    layouts/baseof.html

```
<head>
  {{ with resources.Get "css/highlight.css" }}
    <link rel="stylesheet" href="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous">
  {{ end }}
</head>
```

Step 4
:   把要高亮的代码添加到你的标记中：

```
[#hello,go]
----
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
----
```

### 故障排查

运行 `hugo build --logLevel debug` 来检查 Hugo 对 `asciidoctor` 可执行文件的调用：

```
INFO 2019/12/22 09:08:48 Rendering book-as-pdf.adoc with C:\Ruby26-x64\bin\asciidoctor.bat using asciidoc args [--no-header-footer -r asciidoctor-html5s -b html5s -r asciidoctor-diagram --base-dir D:\prototypes\hugo_asciidoc_ddd\docs -a outdir=D:\prototypes\hugo_asciidoc_ddd\build -] ...
```

## reStructuredText

以下是 reStructuredText 渲染器的默认配置：

hugo.

yaml

toml

json

```
markup:
  rst:
    syntaxHighlight: long
```

```
[markup]
  [markup.rst]
    syntaxHighlight = 'long'
```

```
{
   "markup": {
      "rst": {
         "syntaxHighlight": "long"
      }
   }
}
```

### 设置

`syntaxHighlight`
:   （`string`）用 Pygments 解析代码时设置的 token 名称，取 `long`、`short` 或 `none` 之一。默认为 `long`。

### 语法高亮

按以下步骤启用语法高亮。

Step 1
:   在项目配置中把 `syntaxHighlight` 设为 `short`。

    hugo.

    yaml

    toml

    json

```
markup:
  rst:
    syntaxHighlight: short
```

```
[markup]
  [markup.rst]
    syntaxHighlight = 'short'
```

```
{
   "markup": {
      "rst": {
         "syntaxHighlight": "short"
      }
   }
}
```

Step 2
:   生成高亮器的 CSS。例如：

```
pygmentize -S monokai -f html > assets/css/highlight.css
```

Step 3
:   在你的 *base* 模板中添加指向该 CSS 文件的链接：

    layouts/baseof.html

```
<head>
  {{ with resources.Get "css/highlight.css" }}
    <link rel="stylesheet" href="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous">
  {{ end }}
</head>
```

Step 4
:   把要高亮的代码添加到你的标记中：

```
.. code-block:: go

  package main

  import "fmt"

  func main() {
      fmt.Println("Hello, World!")
  }
```

## 高亮

这些设置适用于 Markdown 中的围栏代码块、内嵌的 [`highlight`](https://gohugo.io/shortcodes/highlight/) 短代码、[`transform.Highlight`](https://gohugo.io/functions/transform/highlight/) 函数以及 [`transform.HighlightCodeBlock`](https://gohugo.io/functions/transform/highlightcodeblock/) 函数。默认配置如下所示。

hugo.

yaml

toml

json

```
markup:
  highlight:
    anchorLineNos: false
    codeFences: true
    guessSyntax: false
    hl_Lines: ''
    hl_inline: false
    lineAnchors: ''
    lineNoStart: 1
    lineNos: false
    lineNumbersInTable: true
    noClasses: true
    style: monokai
    tabWidth: 4
    wrapperClass: highlight
```

```
[markup]
  [markup.highlight]
    anchorLineNos = false
    codeFences = true
    guessSyntax = false
    hl_Lines = ''
    hl_inline = false
    lineAnchors = ''
    lineNoStart = 1
    lineNos = false
    lineNumbersInTable = true
    noClasses = true
    style = 'monokai'
    tabWidth = 4
    wrapperClass = 'highlight'
```

```
{
   "markup": {
      "highlight": {
         "anchorLineNos": false,
         "codeFences": true,
         "guessSyntax": false,
         "hl_Lines": "",
         "hl_inline": false,
         "lineAnchors": "",
         "lineNoStart": 1,
         "lineNos": false,
         "lineNumbersInTable": true,
         "noClasses": true,
         "style": "monokai",
         "tabWidth": 4,
         "wrapperClass": "highlight"
      }
   }
}
```

`anchorLineNos`
:   （`bool`）是否把每个行号渲染为 HTML 锚点元素，把外层 `span` 元素的 `id` 属性设为行号。若 `lineNos` 为 `false` 则不相关。默认为 `false`。

`codeFences`
:   （`bool`）是否高亮围栏代码块。默认为 `true`。

`guessSyntax`
:   （`bool`）当 `LANG` 参数为空，或设为一个没有对应[词法分析器](https://gohugo.io/quick-reference/glossary/#lexer)的语言时，是否自动检测语言。如果无法自动检测语言，则回退到纯文本词法分析器。默认为 `false`。

    语法高亮器包含约 300 种语言的词法分析器，但其中只有 5 种实现了自动语言检测。

`hl_Lines`
:   （`string`）要在高亮代码中强调的行的空格分隔列表。要强调第 2、3、4 和 7 行，把该值设为 `2-4 7`。该选项与 `lineNoStart` 选项无关。

`hl_inline`
:   （`bool`）是否在不带包裹容器的情况下渲染高亮代码。默认为 `false`。

`lineAnchors`
:   （`string`）把行号渲染为 HTML 锚点元素时，把该值加在外层 `span` 元素 `id` 属性的前面。当页面包含两个或更多代码块时，这可保证 `id` 属性唯一。若 `lineNos` 或 `anchorLineNos` 为 `false` 则不相关。

`lineNoStart`
:   （`int`）第一行开头显示的数字。若 `lineNos` 为 `false` 则不相关。默认为 `1`。

`lineNos`
:   （`any`）控制行号的显示。默认为 `false`。

    - `true`：启用行号，由 `lineNumbersInTable` 控制。
    - `false`：禁用行号。
    - `inline`：启用内联行号（把 `lineNumbersInTable` 设为 `false`）。
    - `table`：启用基于表格的行号（把 `lineNumbersInTable` 设为 `true`）。

`lineNumbersInTable`
:   （`bool`）是否把高亮代码渲染到含两个单元格的 HTML 表格中。左侧单元格包含行号，右侧单元格包含代码。若 `lineNos` 为 `false` 则不相关。默认为 `true`。

`noClasses`
:   （`bool`）是否使用内联 CSS 样式而不是外部 CSS 文件。默认为 `true`。要使用外部 CSS 文件，请把该值设为 `false`，并用 [`hugo gen chromastyles`](https://gohugo.io/commands/hugo_gen_chromastyles/) 命令生成 CSS 文件：

```
hugo gen chromastyles --style=github > assets/css/highlight.css
```

    **v0.164.0 新增**

    某些样式提供了独立的浅色与深色配色。用 `--mode` 标志为特定模式生成样式表，用 `--modeSelector` 标志把每个选择器限定在顶层模式类之下（例如 `.dark .chroma`）：

```
hugo gen chromastyles --style=monokai --mode=light > assets/css/highlight.css
hugo gen chromastyles --style=monokai --mode=dark --modeSelector > assets/css/highlight-dark.css
```

    通过在根元素上添加或移除 `dark` 类来切换深色模式。如果省略 `--mode`，Hugo 会使用该样式的默认模式生成样式表。

    或者，在模板中使用 [`css.ChromaStyles`](https://gohugo.io/functions/css/chromastyles/) 函数生成样式表。

`style`
:   （`string`）应用于高亮代码的 CSS 样式。该值不区分大小写。默认为 `monokai`。参见[语法高亮样式](https://gohugo.io/quick-reference/syntax-highlighting-styles/)。

`tabWidth`
:   （`int`）在高亮代码中，用这个数量的空格替换每个制表符。若 `noClasses` 为 `false` 则不相关。默认为 `4`。

`wrapperClass`
:   （`string`）用于高亮代码最外层元素的类（可多个）。默认为 `highlight`。

## 目录

以下是目录（table of contents）的默认配置，适用于 Goldmark 和 Asciidoctor：

hugo.

yaml

toml

json

```
markup:
  tableOfContents:
    endLevel: 3
    ordered: false
    startLevel: 2
```

```
[markup]
  [markup.tableOfContents]
    endLevel = 3
    ordered = false
    startLevel = 2
```

```
{
   "markup": {
      "tableOfContents": {
         "endLevel": 3,
         "ordered": false,
         "startLevel": 2
      }
   }
}
```

`startLevel`
:   （`int`）小于此值的标题级别将被排除在目录之外。例如，要从目录中排除 `h1` 元素，把该值设为 `2`。默认为 `2`。

`endLevel`
:   （`int`）大于此值的标题级别将被排除在目录之外。例如，要从目录中排除 `h4`、`h5`、`h6` 元素，把该值设为 `3`。默认为 `3`。

`ordered`
:   （`bool`）是否生成有序列表而不是无序列表。默认为 `false`。

---

1. 参见[详细说明](https://github.com/gohugoio/hugo-goldmark-extensions/commit/4d4fcd022fe45a9b51483df001c9e5f4e632d5a9)。[↩︎](#fnref:1)
