---
title: "math.Counter"
weight: 9
---

# math.Counter

返回全局计数器值，每次调用函数时递增。

语法
:   math.Counter

返回值
:   uint64

## 用法

`math.Counter` 函数返回全局计数器值，每次调用函数时递增。单语项目和多语言项目共用全局计数器，每次构建的初始值为 1。

可用本函数创建唯一值，例如：

- 传给 [`fmt.Warnf`](https://gohugo.io/functions/fmt/warnf/) 函数的消息；否则该函数会抑制重复消息。
- 传给 [`resources.ExecuteAsTemplate`](https://gohugo.io/functions/resources/executeastemplate/) 函数的目标路径；否则以不同上下文调用时，该函数会返回缓存的资源。

由于 Hugo 并发渲染页面，给定页面模板中返回的值会在不同构建之间变化。不能用本函数为每个页面分配静态标识符。

## 示例

layouts/page.html

```
{{ warnf "page.html called %d times" math.Counter }}
```

控制台输出结果：

```
WARN  page.html called 1 times
WARN  page.html called 2 times
WARN  page.html called 3 times
```
