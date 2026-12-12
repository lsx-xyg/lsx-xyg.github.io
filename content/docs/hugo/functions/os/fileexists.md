---
title: "os.FileExists"
weight: 1
---

# os.FileExists

报告给定路径上的文件或目录是否存在。

语法
:   os.FileExists PATH

返回值
:   bool

别名
:   fileExists

## 用法

`os.FileExists` 函数报告给定 `PATH` 上的文件或目录是否存在。函数先相对于[项目](https://gohugo.io/quick-reference/glossary/#project)根目录解析路径，再依次相对于每个[模块](https://gohugo.io/quick-reference/glossary/#module)的根目录解析。如果都没有匹配的文件或目录，则相对于[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)的 `content` 目录解析。路径开头的分隔符（`/`）可省略。

该函数会把[符号链接](https://gohugo.io/getting-started/directory-structure/#symbolic-links)本身，以及位于符号链接目录之下的路径，视为不存在的路径。

## 示例

下列示例使用这个内容结构：

```
content/
├── about.md
├── contact.md
└── news/
    ├── article-1.md
    └── article-2.md
```

相对于项目目录的路径：

```
{{ os.FileExists "content" }} → true
{{ os.FileExists "content/news" }} → true
{{ os.FileExists "content/news/article-1" }} → false
{{ os.FileExists "content/news/article-1.md" }} → true
```

相对于 `content` 目录的路径：

```
{{ os.FileExists "news" }} → true
{{ os.FileExists "news/article-1" }} → false
{{ os.FileExists "news/article-1.md" }} → true
```
