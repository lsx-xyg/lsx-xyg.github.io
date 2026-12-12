---
title: "strings.TrimLeft"
weight: 27
---

# strings.TrimLeft

返回给定字符串，删除 cutset 中指定的开头字符。

语法
:   strings.TrimLeft CUTSET STRING

返回值
:   string

## 用法

`strings.TrimLeft` 函数返回给定字符串，删除 cutset 中指定的开头字符。函数会尽可能把参数转换为字符串。

## 示例

```
{{ strings.TrimLeft "a" "abba" }} → bba
```

转换非字符串参数：

```
{{ strings.TrimLeft 21 12345 }} → 345 (string)
{{ strings.TrimLeft "rt" true }} → ue
```
