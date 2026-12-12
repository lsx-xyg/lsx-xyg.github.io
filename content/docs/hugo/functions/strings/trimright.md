---
title: "strings.TrimRight"
weight: 29
---

# strings.TrimRight

返回给定字符串，删除 cutset 中指定的结尾字符。

语法
:   strings.TrimRight CUTSET STRING

返回值
:   string

## 用法

`strings.TrimRight` 函数返回给定字符串，删除 cutset 中指定的结尾字符。函数会尽可能把参数转换为字符串。

## 示例

```
{{ strings.TrimRight "a" "abba" }} → abb
```

转换非字符串参数：

```
{{ strings.TrimRight 54 12345 }} → 123 (string)
{{ strings.TrimRight "eu" true }} → tr
```
