---
title: "hugo.IsServer"
weight: 14
---

# hugo.IsServer

报告内置开发服务器是否正在运行。

语法
:   hugo.IsServer

返回值
:   bool

## 用法

`hugo.IsServer` 函数报告内置开发服务器是否正在运行，例如在你运行 `hugo server` 命令时。

## 示例

```
{{ hugo.IsServer }} → true/false
```
