---
title: "os.ReadDir"
weight: 3
---

# os.ReadDir

返回给定目录中各条目的 `FileInfo` 对象切片，按文件名排序。

语法
:   os.ReadDir PATH

返回值
:   []os.FileInfo

别名
:   readDir

## 用法

`os.ReadDir` 函数返回一个按文件名排序的 `FileInfo` 对象[切片](https://gohugo.io/quick-reference/glossary/#slice)，给定目录中的每个条目对应一个。函数相对于[项目](https://gohugo.io/quick-reference/glossary/#project)根目录解析 `PATH`，路径开头的分隔符（`/`）可省略。函数不递归，目录不存在时返回空切片。

如果目录本身是[符号链接](https://gohugo.io/getting-started/directory-structure/#symbolic-links)，或位于符号链接目录之下，函数同样返回空切片。其他情况下，切片会包含目录内符号链接的条目，但其他 `os` 函数会把这些条目视为不存在的路径。

每个 `FileInfo` 对象都有 `IsDir`、`ModTime`、`Name`、`Size` 等方法，详见 [Go 文档](https://pkg.go.dev/io/fs#FileInfo)。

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

列出 `content` 目录中的条目：

```
{{ range os.ReadDir "content" }}
  {{ .Name }} → {{ .IsDir }}
{{ end }}
```

渲染结果：

```
about.md → false
contact.md → false
news → true
```
