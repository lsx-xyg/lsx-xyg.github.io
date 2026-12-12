---
title: "Lastmod"
---

# Lastmod

返回站点内容的最后修改日期。

语法
:   SITE.Lastmod

返回值
:   time.Time

`Site` 对象上的 `Lastmod` 方法返回一个 [`time.Time`](/docs/hugo/quick-reference/01-data-types/#dates-and-times) 值。可将其与时间[函数](/docs/hugo/functions/time/)和[方法](/docs/hugo/methods/time/)一起使用。例如：

```
{{ site.Lastmod | time.Format ":date_long" }} → January 31, 2024
```
