---
title: "PublishDate"
---

# PublishDate

返回给定页面的发布日期。

语法
:   PAGE.PublishDate

返回值
:   time.Time

默认情况下，Hugo 在构建项目时排除发布日期在未来的页面。要包含未来页面，请使用 `--buildFuture` 命令行标志。

在 front matter 中设置发布日期：

content/news/article-1.md

yaml

toml

json

```
---
publishDate: 2023-10-19T00:40:04-07:00
title: Article 1
---
```

```
+++
publishDate = 2023-10-19T00:40:04-07:00
title = 'Article 1'
+++
```

```
{
   "publishDate": "2023-10-19T00:40:04-07:00",
   "title": "Article 1"
}
```

发布日期是一个 [`time.Time`](https://gohugo.io/quick-reference/data-types/#dates-and-times) 值。用 [`time.Format`](https://gohugo.io/functions/time/format/) 函数格式化并本地化该值，或将其与任何[时间方法](https://gohugo.io/methods/time/)一起使用。

```
{{ .PublishDate | time.Format ":date_medium" }} → Oct 19, 2023
```

在上面的示例中，我们在 front matter 中显式设置了发布日期。在 Hugo 的默认配置下，`PublishDate` 方法返回 front matter 的值。此行为是可配置的，允许你在 front matter 中未定义发布日期时设置回退值。参见[详情](https://gohugo.io/configuration/front-matter/#dates)。
