---
title: "reflect.IsMap"
weight: 4
---

# reflect.IsMap

报告给定值是否为映射。

语法
:   reflect.IsMap INPUT

返回值
:   bool

## 用法

`reflect.IsMap` 函数报告给定值是否为[映射](https://gohugo.io/quick-reference/glossary/#map)。

## 示例

```
{{ reflect.IsMap (dict "key" "value") }} → true
{{ reflect.IsMap (slice 1 2 3) }} → false
{{ reflect.IsMap "yo" }} → false
```

检查项目的自定义参数：

```
{{ reflect.IsMap site.Params }} → true
```
