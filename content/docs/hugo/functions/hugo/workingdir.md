---
title: "hugo.WorkingDir"
weight: 18
---

# hugo.WorkingDir

返回项目工作目录。

语法
:   hugo.WorkingDir

返回值
:   string

## 用法

`hugo.WorkingDir` 函数返回[项目](https://gohugo.io/quick-reference/glossary/#project)工作目录的绝对路径。默认是运行 `hugo` 命令时所在的目录，可用 `--source` 命令行参数改变。

## 示例

```
{{ hugo.WorkingDir }} → /home/user/projects/my-hugo-site
```
