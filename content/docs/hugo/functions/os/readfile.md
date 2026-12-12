---
title: "os.ReadFile"
weight: 4
---

# os.ReadFile

返回给定路径上文件的内容。

语法
:   os.ReadFile PATH

返回值
:   string

别名
:   readFile

## 用法

`os.ReadFile` 函数返回给定 `PATH` 上文件的内容。函数先相对于[项目](https://gohugo.io/quick-reference/glossary/#project)根目录解析路径，再依次相对于每个[模块](https://gohugo.io/quick-reference/glossary/#module)的根目录解析。如果都没有匹配的文件，则相对于[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)的 `content` 目录解析。路径开头的分隔符（`/`）可省略。

函数返回文件的原始内容，不做渲染；文件不存在时返回空字符串。

该函数会把[符号链接](https://gohugo.io/getting-started/directory-structure/#symbolic-links)本身，以及位于符号链接目录之下的路径，视为不存在的路径。

## 示例

下列示例使用项目根目录中的 `README.md` 文件：

README.md

```
This is **bold** text.
```

读取该文件：

```
{{ os.ReadFile "README.md" }} → This is **bold** text.
```

用 [`transform.Markdownify`](https://gohugo.io/functions/transform/markdownify/) 函数渲染内容：

```
{{ os.ReadFile "README.md" | markdownify }} → This is <strong>bold</strong> text.
```
