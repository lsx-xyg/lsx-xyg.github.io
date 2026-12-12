---
title: "collections.Dictionary"
weight: 7
---

# collections.Dictionary

根据给定的键值对创建映射。

语法
:   collections.Dictionary [VALUE...]

返回值
:   map[string]any

别名
:   dict

## 用法

`collections.Dictionary` 函数根据给定的键值对创建[映射](https://gohugo.io/quick-reference/glossary/#map)。键值对需作为独立参数传入，键与值交替出现。参数个数为奇数时函数报错。

每个键必须是字符串或字符串切片。使用字符串切片可以创建嵌套映射，切片中的每个元素分别是下一级的键。

不传参数调用函数可创建空映射。

## 示例

```
{{ $m := collections.Dictionary "a" 1 "b" 2 }}
{{ $m }} → map[a:1 b:2]
```

创建嵌套映射：

```
{{ $m := collections.Dictionary (slice "a" "b" "c") "value" }}
{{ $m }} → map[a:map[b:map[c:value]]]
{{ $m.a.b.c }} → value
```

创建空映射：

```
{{ $m := collections.Dictionary }}
{{ $m }} → map[]
```
