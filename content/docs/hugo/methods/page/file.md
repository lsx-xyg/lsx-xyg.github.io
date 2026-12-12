---
title: "File"
---

# File

返回给定页面的文件信息；若该页面并非由文件支撑，则返回 nil。

语法
:   PAGE.File

返回值
:   hugolib.fileInfo

默认情况下，并非所有页面都由文件支撑，包括顶层[section 页面](https://gohugo.io/quick-reference/glossary/#section-page)、[分类法页面](https://gohugo.io/quick-reference/glossary/#taxonomy-page)和[术语页面](https://gohugo.io/quick-reference/glossary/#term-page)。按定义，当文件不存在时无法检索文件信息。

要用文件支撑上面某个页面，请在对应目录中创建一个 `_index.md` 文件。例如：

```
content/
└── books/
    ├── _index.md  <-- the top-slevel section page
    ├── book-1.md
    └── book-2.md
```

通过验证文件是否存在来编写防御性代码，如下例所示。

## 方法

在 `File` 对象上使用这些方法。

`Path`、`Dir` 和 `Filename` 中的路径分隔符（斜杠或反斜杠）取决于操作系统。

`BaseFileName`
:   (`string`) 文件名，不含扩展名。

    ```
    {{ with .File }}
      {{ .BaseFileName }}
    {{ end }}
    ```

`ContentBaseName`
:   (`string`) 若页面是 branch 或 leaf bundle，则为所在目录的名称，否则为 `TranslationBaseName`。

    ```
    {{ with .File }}
      {{ .ContentBaseName }}
    {{ end }}
    ```

`Dir`
:   (`string`) 文件路径，不含文件名，相对于 `content` 目录。

    ```
    {{ with .File }}
      {{ .Dir }}
    {{ end }}
    ```

`Ext`
:   (`string`) 文件扩展名。

    ```
    {{ with .File }}
      {{ .Ext }}
    {{ end }}
    ```

`Filename`
:   (`string`) 绝对文件路径。

    ```
    {{ with .File }}
      {{ .Filename }}
    {{ end }}
    ```

`IsContentAdapter`
:   (`bool`) 报告该文件是否为[内容适配器](https://gohugo.io/content-management/content-adapters/)。

    ```
    {{ with .File }}
      {{ .IsContentAdapter }}
    {{ end }}
    ```

`LogicalName`
:   (`string`) 文件名。

    ```
    {{ with .File }}
      {{ .LogicalName }}
    {{ end }}
    ```

`Path`
:   (`string`) 文件路径，相对于 `content` 目录。

    ```
    {{ with .File }}
      {{ .Path }}
    {{ end }}
    ```

`Section`
:   (`string`) 文件所在的顶层 section 的名称。

    ```
    {{ with .File }}
      {{ .Section }}
    {{ end }}
    ```

`TranslationBaseName`
:   (`string`) 文件名，不含扩展名和语言标识符。

    ```
    {{ with .File }}
      {{ .TranslationBaseName }}
    {{ end }}
    ```

`UniqueID`
:   (`string`) `.File.Path` 的 MD5 哈希。

    ```
    {{ with .File }}
      {{ .UniqueID }}
    {{ end }}
    ```

## 示例

在多语言项目中考虑这个内容结构：

```
content/
├── news/
│   ├── b/
│   │   ├── index.de.md   <-- leaf bundle
│   │   └── index.en.md   <-- leaf bundle
│   ├── a.de.md           <-- regular content
│   ├── a.en.md           <-- regular content
│   ├── _index.de.md      <-- branch bundle
│   └── _index.en.md      <-- branch bundle
├── _index.de.md
└── _index.en.md
```

使用英文语言站点：

|  | 常规内容 | leaf bundle | branch bundle |
| --- | --- | --- | --- |
| BaseFileName | a.en | index.en | \_index.en |
| ContentBaseName | a | b | news |
| Dir | news/ | news/b/ | news/ |
| Ext | md | md | md |
| Filename | /home/user/… | /home/user/… | /home/user/… |
| IsContentAdapter | false | false | false |
| LogicalName | a.en.md | index.en.md | \_index.en.md |
| Path | news/a.en.md | news/b/index.en.md | news/\_index.en.md |
| Section | news | news | news |
| TranslationBaseName | a | index | \_index |
| UniqueID | 15be14b… | 186868f… | 7d9159d… |

## 防御性编码

站点上的某些页面可能并非由文件支撑。例如：

- 顶层 section 页面
- 分类法页面
- 术语页面

没有支撑文件时，如果试图访问 `.File` 属性，Hugo 会抛出错误。要编写防御性代码，请先检查文件是否存在：

```
{{ with .File }}
  {{ .ContentBaseName }}
{{ end }}
```
