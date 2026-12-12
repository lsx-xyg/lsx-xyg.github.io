---
title: "Date"
---

# Date

返回给定页面的日期。

语法
:   PAGE.Date

返回值
:   time.Time

在 front matter 中设置日期：

content/news/article-1.md

yaml

toml

json

```
---
date: 2023-10-19T00:40:04-07:00
title: Article 1
---
```

```
+++
date = 2023-10-19T00:40:04-07:00
title = 'Article 1'
+++
```

```
{
   "date": "2023-10-19T00:40:04-07:00",
   "title": "Article 1"
}
```

front matter 中的 date 字段通常被视为创建日期。你可以在项目配置中更改其含义及其对项目的影响。参见[详情](https://gohugo.io/configuration/front-matter/#dates)。

日期是一个 [`time.Time`](https://gohugo.io/quick-reference/data-types/#dates-and-times) 值。用 [`time.Format`](https://gohugo.io/functions/time/format/) 函数格式化并本地化该值，或将其与任何[时间方法](https://gohugo.io/methods/time/)一起使用。

```
{{ .Date | time.Format ":date_medium" }} → Oct 19, 2023
```

在上面的示例中，我们在 front matter 中显式设置了日期。在 Hugo 的默认配置下，`Date` 方法返回 front matter 的值。此行为是可配置的，允许你在 front matter 中未定义日期时设置回退值。参见[详情](https://gohugo.io/configuration/front-matter/#dates)。
