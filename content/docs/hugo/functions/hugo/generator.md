---
title: "hugo.Generator"
weight: 7
---

# hugo.Generator

返回一个 HTML meta 元素，用于标识生成本站点的软件。

语法
:   hugo.Generator

返回值
:   template.HTML

## 用法

`hugo.Generator` 函数返回一个 HTML `meta` 元素，标识生成站点的软件，其中包含 Hugo 版本。

除非首页已包含 generator `meta` 元素，或者你在项目配置中把 [`disableHugoGeneratorInject`](https://gohugo.io/configuration/all/#disablehugogeneratorinject) 设为 `true`，否则 Hugo 会把该元素注入首页的 `head` 元素。

## 示例

```
{{ hugo.Generator }} → <meta name="generator" content="Hugo 0.172.0">
```
