---
title: "ExpiryDate"
---

# ExpiryDate

返回给定页面的过期日期。

语法
:   PAGE.ExpiryDate

返回值
:   time.Time

默认情况下，Hugo 在构建项目时排除过期页面。要包含过期页面，请使用 `--buildExpired` 命令行标志。

在 front matter 中设置过期日期：

content/news/article-1.md

yaml

toml

json

```
---
expiryDate: 2024-10-19T00:32:13-07:00
title: Article 1
---
```

```
+++
expiryDate = 2024-10-19T00:32:13-07:00
title = 'Article 1'
+++
```

```
{
   "expiryDate": "2024-10-19T00:32:13-07:00",
   "title": "Article 1"
}
```

过期日期是一个 [`time.Time`](https://gohugo.io/quick-reference/data-types/#dates-and-times) 值。用 [`time.Format`](https://gohugo.io/functions/time/format/) 函数格式化并本地化该值，或将其与任何[时间方法](https://gohugo.io/methods/time/)一起使用。

```
{{ .ExpiryDate | time.Format ":date_medium" }} → Oct 19, 2024
```

在上面的示例中，我们在 front matter 中显式设置了过期日期。在 Hugo 的默认配置下，`ExpiryDate` 方法返回 front matter 的值。此行为是可配置的，允许你在 front matter 中未定义过期日期时设置回退值。参见[详情](https://gohugo.io/configuration/front-matter/#dates)。
