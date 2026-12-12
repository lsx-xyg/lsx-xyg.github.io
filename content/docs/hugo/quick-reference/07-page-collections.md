---
title: "页面集合"
weight: 7
---

# 页面集合

查阅用于返回、过滤、排序和分组页面集合的方法与函数。

*页面集合*（page collection）是一个 `Page` 对象的切片。

`Page` 和 `Site` 对象上的方法会返回页面集合，其它方法和函数则对它们进行过滤、排序和分组。

## Page

在 [section 页面](https://gohugo.io/quick-reference/glossary/#section-page)、[分类法页面](https://gohugo.io/quick-reference/glossary/#taxonomy-page)、[term 页面](https://gohugo.io/quick-reference/glossary/#term-page)和首页上渲染列表时，使用这些 `Page` 方法。

[`PAGE.Pages`](https://gohugo.io/methods/page/pages/)
:   返回当前 section 内的常规页面集合，以及直接下级 section 的 section 页面。

[`PAGE.RegularPages`](https://gohugo.io/methods/page/regularpages/)
:   返回当前 section 内的常规页面集合。

[`PAGE.RegularPagesRecursive`](https://gohugo.io/methods/page/regularpagesrecursive/)
:   返回当前 section 内的常规页面集合，以及所有下级 section 内的常规页面。

[`PAGE.Sections`](https://gohugo.io/methods/page/sections/)
:   返回 section 页面集合，给定页面的每个直接下级 section 对应一个。

## Site

在任意页面上渲染列表时，使用这些 `Site` 方法。

[`SITE.AllPages`](https://gohugo.io/methods/site/allpages/)
:   返回所有语言中所有页面的集合。

[`SITE.Pages`](https://gohugo.io/methods/site/pages/)
:   返回所有页面的集合。

[`SITE.RegularPages`](https://gohugo.io/methods/site/regularpages/)
:   返回所有常规页面的集合。

[`SITE.Sections`](https://gohugo.io/methods/site/sections/)
:   返回顶层 section 页面的集合。

## 过滤

使用 [`where`](https://gohugo.io/functions/collections/where/) 函数过滤页面集合。

## 排序

[页面集合](https://gohugo.io/quick-reference/glossary/#page-collection)的**默认排序顺序**（在没有设置其它判据时使用）遵循以下优先级：

1. [`weight`](https://gohugo.io/content-management/front-matter/#weight)（升序）
2. [`date`](https://gohugo.io/content-management/front-matter/#date)（降序）
3. [`linkTitle`](https://gohugo.io/content-management/front-matter/#linktitle)，找不到时回退到 [`title`](https://gohugo.io/content-management/front-matter/#title)（升序）
4. 相对于 `content` 目录的路径（含文件扩展名和任意语言标识符），转小写并把空格替换为连字符（升序）

使用这些方法按不同判据排序页面集合。

[`PAGES.ByDate`](https://gohugo.io/methods/pages/bydate/)
:   返回按日期升序排序的给定页面集合。

[`PAGES.ByExpiryDate`](https://gohugo.io/methods/pages/byexpirydate/)
:   返回按过期日期升序排序的给定页面集合。

[`PAGES.ByLanguage`](https://gohugo.io/methods/pages/bylanguage/)
:   返回按语言排序的给定页面集合。

[`PAGES.ByLastmod`](https://gohugo.io/methods/pages/bylastmod/)
:   返回按最后修改日期升序排序的给定页面集合。

[`PAGES.ByLength`](https://gohugo.io/methods/pages/bylength/)
:   返回按内容长度升序排序的给定页面集合。

[`PAGES.ByLinkTitle`](https://gohugo.io/methods/pages/bylinktitle/)
:   返回按链接标题升序排序的给定页面集合，若未定义链接标题则回退到标题。

[`PAGES.ByParam`](https://gohugo.io/methods/pages/byparam/)
:   返回按给定参数升序排序的给定页面集合。

[`PAGES.ByPublishDate`](https://gohugo.io/methods/pages/bypublishdate/)
:   返回按发布日期升序排序的给定页面集合。

[`PAGES.ByTitle`](https://gohugo.io/methods/pages/bytitle/)
:   返回按标题升序排序的给定页面集合。

[`PAGES.ByWeight`](https://gohugo.io/methods/pages/byweight/)
:   返回按权重升序排序的给定页面集合。

[`PAGES.Reverse`](https://gohugo.io/methods/pages/reverse/)
:   返回逆序的给定页面集合。

## 分组

使用这些方法对页面集合分组。

[`PAGES.GroupBy`](https://gohugo.io/methods/pages/groupby/)
:   返回按给定字段升序分组的给定页面集合。

[`PAGES.GroupByDate`](https://gohugo.io/methods/pages/groupbydate/)
:   返回按日期降序分组的给定页面集合。

[`PAGES.GroupByExpiryDate`](https://gohugo.io/methods/pages/groupbyexpirydate/)
:   返回按过期日期降序分组的给定页面集合。

[`PAGES.GroupByLastmod`](https://gohugo.io/methods/pages/groupbylastmod/)
:   返回按最后修改日期降序分组的给定页面集合。

[`PAGES.GroupByParam`](https://gohugo.io/methods/pages/groupbyparam/)
:   返回按给定参数升序分组的给定页面集合。

[`PAGES.GroupByParamDate`](https://gohugo.io/methods/pages/groupbyparamdate/)
:   返回按给定日期参数降序分组的给定页面集合。

[`PAGES.GroupByPublishDate`](https://gohugo.io/methods/pages/groupbypublishdate/)
:   返回按发布日期降序分组的给定页面集合。
