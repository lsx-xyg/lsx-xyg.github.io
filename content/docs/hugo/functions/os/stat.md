---
title: "os.Stat"
weight: 5
---

# os.Stat

返回描述给定路径上文件或目录的 `FileInfo` 对象。

语法
:   os.Stat PATH

返回值
:   os.FileInfo

## 用法

`os.Stat` 函数返回描述给定 `PATH` 上文件或目录的 `FileInfo` 对象。函数先相对于[项目](https://gohugo.io/quick-reference/glossary/#project)根目录解析路径，再依次相对于每个[模块](https://gohugo.io/quick-reference/glossary/#module)的根目录解析。如果都没有匹配的文件或目录，则相对于[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)的 `content` 目录解析。路径开头的分隔符（`/`）可省略。

`FileInfo` 对象有 `IsDir`、`ModTime`、`Name`、`Size` 等方法，详见 [Go 文档](https://pkg.go.dev/io/fs#FileInfo)。如果文件或目录不存在，函数返回 `nil`。

该函数会把[符号链接](https://gohugo.io/getting-started/directory-structure/#symbolic-links)本身，以及位于符号链接目录之下的路径，视为不存在的路径。

## 示例

```
{{ $f := os.Stat "README.md" }}
{{ $f.IsDir }}    → false (bool)
{{ $f.ModTime }}  → 2021-11-25 10:06:49.315429236 -0800 PST (time.Time)
{{ $f.Name }}     → README.md (string)
{{ $f.Size }}     → 241 (int64)

{{ $d := os.Stat "content" }}
{{ $d.IsDir }}    → true (bool)
```

先确认文件存在，再调用其方法：

```
{{ with os.Stat "README.md" }}
  {{ .Size }} → 241
{{ end }}
```
