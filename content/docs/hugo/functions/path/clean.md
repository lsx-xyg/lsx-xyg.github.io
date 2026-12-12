---
title: "path.Clean"
weight: 3
---

# path.Clean

返回与给定路径等价的最短路径名。

语法
:   path.Clean PATH

返回值
:   string

## 用法

`path.Clean` 函数返回与给定路径等价的最短路径名。函数把路径当作文本处理，不访问文件系统。它会反复应用下列规则，直到无法再简化：

1. 把连续多个斜杠替换为单个斜杠。
2. 去掉每个 `.` 元素（表示当前目录）。
3. 去掉每个 `..` 元素（表示上级目录）及其前面的那个元素。
4. 去掉位于根路径开头的 `..` 元素，把 `/..` 替换为 `/`。

返回的路径只有在是根目录（`/`）时才以斜杠结尾。

在 Windows 上，函数先把参数中的每个反斜杠（`\`）替换为正斜杠（`/`）。

## 示例

```
{{ path.Clean "foo/bar" }} → foo/bar
{{ path.Clean "/foo/bar" }} → /foo/bar
{{ path.Clean "/foo/bar/" }} → /foo/bar
{{ path.Clean "/foo//bar/" }} → /foo/bar
{{ path.Clean "/foo/./bar/" }} → /foo/bar
{{ path.Clean "/foo/../bar/" }} → /bar
{{ path.Clean "/../foo/../bar/" }} → /bar
```

以 `..` 元素开头的相对路径：

```
{{ path.Clean "../foo" }} → ../foo
{{ path.Clean "../foo/../bar" }} → ../bar
```

空路径与根目录：

```
{{ path.Clean "" }} → .
{{ path.Clean "/" }} → /
```
