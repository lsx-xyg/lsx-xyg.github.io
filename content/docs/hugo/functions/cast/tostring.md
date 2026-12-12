---
title: "cast.ToString"
weight: 3
---

# cast.ToString

把给定值转换为字符串。

语法
:   cast.ToString INPUT

返回值
:   string

别名
:   string

## 用法

`cast.ToString` 函数把给定值转换为字符串。函数会把二进制、八进制、十六进制写法的数字转为对应的十进制（基 10）字符串表示，而字符串则原样返回。

## 示例

```
{{ cast.ToString 11 }} → 11 (string)
{{ cast.ToString "11" }} → 11 (string)

{{ cast.ToString 11.1 }} → 11.1 (string)
{{ cast.ToString "11.1" }} → 11.1 (string)

{{ cast.ToString 11.9 }} → 11.9 (string)
{{ cast.ToString "11.9" }} → 11.9 (string)
```

二进制（基 2）输入：

```
{{ cast.ToString 0b11 }} → 3 (string)
{{ cast.ToString "0b11" }} → 0b11 (string)
```

八进制（基 8）输入：

```
{{ cast.ToString 011 }} → 9 (string)
{{ cast.ToString "011" }} → 011 (string)

{{ cast.ToString 0o11 }} → 9 (string)
{{ cast.ToString "0o11" }} → 0o11 (string)
```

十六进制（基 16）输入：

```
{{ cast.ToString 0x11 }} → 17 (string)
{{ cast.ToString "0x11" }} → 0x11 (string)
```
