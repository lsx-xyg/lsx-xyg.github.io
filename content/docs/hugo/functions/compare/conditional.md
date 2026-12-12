---
title: "compare.Conditional"
weight: 1
---

# compare.Conditional

根据控制参数的值返回两个参数之一。

语法
:   compare.Conditional CONTROL ARG1 ARG2

返回值
:   any

别名
:   cond

## 用法

`compare.Conditional` 函数根据控制参数的值返回两个参数之一：`CONTROL` 为真值时返回 `ARG1`，否则返回 `ARG2`。

与其他语言中的[三元运算符](https://en.wikipedia.org/wiki/Ternary_conditional_operator)不同，`compare.Conditional` 函数不做[短路求值](https://en.wikipedia.org/wiki/Short-circuit_evaluation)：无论 `CONTROL` 取值如何，`ARG1` 与 `ARG2` 都会被求值。

## 示例

```
{{ $qty := 42 }}
{{ compare.Conditional (le $qty 3) "few" "many" }} → many
```

由于没有短路求值，下面的例子会报错：

```
{{ compare.Conditional true "true" (div 1 0) }}
{{ compare.Conditional false (div 1 0) "false" }}
```
