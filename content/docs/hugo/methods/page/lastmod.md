---
title: "Lastmod"
---

# Lastmod

返回给定页面的最后修改日期。

语法
:   PAGE.Lastmod

返回值
:   time.Time

在 front matter 中设置最后修改日期：

content/news/article-1.md

yaml

toml

json

```
---
lastmod: 2023-10-19T00:40:04-07:00
title: Article 1
---
```

```
+++
lastmod = 2023-10-19T00:40:04-07:00
title = 'Article 1'
+++
```

```
{
   "lastmod": "2023-10-19T00:40:04-07:00",
   "title": "Article 1"
}
```

最后修改日期是一个 [`time.Time`](https://gohugo.io/quick-reference/data-types/#dates-and-times) 值。用 [`time.Format`](https://gohugo.io/functions/time/format/) 函数格式化并本地化该值，或将其与任何[时间方法](https://gohugo.io/methods/time/)一起使用。

```
{{ .Lastmod | time.Format ":date_medium" }} → Oct 19, 2023
```

在上面的示例中，我们在 front matter 中显式设置了最后修改日期。在 Hugo 的默认配置下，`Lastmod` 方法返回 front matter 的值。此行为是可配置的，可让你：

- 把最后修改日期设为该文件最后一次 Git 提交的 Author Date。详情参见 [`GitInfo`](https://gohugo.io/methods/page/gitinfo/)。
- 如果 front matter 中未定义最后修改日期，则设置回退值。

进一步了解[日期配置](https://gohugo.io/configuration/front-matter/#dates)。
