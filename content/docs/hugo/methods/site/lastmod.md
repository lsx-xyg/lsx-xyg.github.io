---
title: "Lastmod"
---

# Lastmod

返回站点内容的最后修改日期。

语法
:   SITE.Lastmod

返回值
:   time.Time

`Site` 对象上的 `Lastmod` 方法返回一个 [`time.Time`](https://gohugo.io/quick-reference/data-types/#dates-and-times) 值。可将其与时间[函数](https://gohugo.io/functions/time/)和[方法](https://gohugo.io/methods/time/)一起使用。例如：

```
{{ site.Lastmod | time.Format ":date_long" }} → January 31, 2024
```
