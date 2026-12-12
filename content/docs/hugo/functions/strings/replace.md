---
title: "strings.Replace"
weight: 16
---

# strings.Replace

返回给定字符串，把所有 OLD 替换为 NEW。

语法
:   strings.Replace STRING OLD NEW [LIMIT]

返回值
:   string

别名
:   replace

## 用法

`strings.Replace` 函数返回给定字符串，把其中所有 `OLD` 替换为 `NEW`。要限制替换次数，传入可选的 `LIMIT` 参数。

## 示例

```
{{ $s := "Batman and Robin" }}
{{ strings.Replace $s "Robin" "Catwoman" }} → Batman and Catwoman
```

限制替换次数：

```
{{ strings.Replace "aabbaabb" "a" "z" 2 }} → zzbbaabb
```
