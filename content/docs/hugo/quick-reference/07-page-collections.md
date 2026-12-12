---
title: "页面集合"
weight: 7
---

# 页面集合

查阅用于返回、过滤、排序和分组页面集合的方法与函数。

*页面集合*（page collection）是一个 `Page` 对象的切片。

`Page` 和 `Site` 对象上的方法会返回页面集合，其它方法和函数则对它们进行过滤、排序和分组。

## Page

在 [section 页面](/docs/hugo/quick-reference/05-glossary/#section-page)、[分类法页面](/docs/hugo/quick-reference/05-glossary/#taxonomy-page)、[term 页面](/docs/hugo/quick-reference/05-glossary/#term-page)和首页上渲染列表时，使用这些 `Page` 方法。

[`PAGE.Pages`](/docs/hugo/methods/page/pages/)
:   返回当前 section 内的常规页面集合，以及直接下级 section 的 section 页面。

[`PAGE.RegularPages`](/docs/hugo/methods/page/regularpages/)
:   返回当前 section 内的常规页面集合。

[`PAGE.RegularPagesRecursive`](/docs/hugo/methods/page/regularpagesrecursive/)
:   返回当前 section 内的常规页面集合，以及所有下级 section 内的常规页面。

[`PAGE.Sections`](/docs/hugo/methods/page/sections/)
:   返回 section 页面集合，给定页面的每个直接下级 section 对应一个。

## Site

在任意页面上渲染列表时，使用这些 `Site` 方法。

[`SITE.AllPages`](/docs/hugo/methods/site/allpages/)
:   返回所有语言中所有页面的集合。

[`SITE.Pages`](/docs/hugo/methods/site/pages/)
:   返回所有页面的集合。

[`SITE.RegularPages`](/docs/hugo/methods/site/regularpages/)
:   返回所有常规页面的集合。

[`SITE.Sections`](/docs/hugo/methods/site/sections/)
:   返回顶层 section 页面的集合。

## 过滤

使用 [`where`](/docs/hugo/functions/collections/where/) 函数过滤页面集合。

## 排序

[页面集合](/docs/hugo/quick-reference/05-glossary/#page-collection)的**默认排序顺序**（在没有设置其它判据时使用）遵循以下优先级：

1. [`weight`](/docs/hugo/content-management/03-front-matter/#weight)（升序）
2. [`date`](/docs/hugo/content-management/03-front-matter/#date)（降序）
3. [`linkTitle`](/docs/hugo/content-management/03-front-matter/#linktitle)，找不到时回退到 [`title`](/docs/hugo/content-management/03-front-matter/#title)（升序）
4. 相对于 `content` 目录的路径（含文件扩展名和任意语言标识符），转小写并把空格替换为连字符（升序）

使用这些方法按不同判据排序页面集合。

[`PAGES.ByDate`](/docs/hugo/methods/pages/bydate/)
:   返回按日期升序排序的给定页面集合。

[`PAGES.ByExpiryDate`](/docs/hugo/methods/pages/byexpirydate/)
:   返回按过期日期升序排序的给定页面集合。

[`PAGES.ByLanguage`](/docs/hugo/methods/pages/bylanguage/)
:   返回按语言排序的给定页面集合。

[`PAGES.ByLastmod`](/docs/hugo/methods/pages/bylastmod/)
:   返回按最后修改日期升序排序的给定页面集合。

[`PAGES.ByLength`](/docs/hugo/methods/pages/bylength/)
:   返回按内容长度升序排序的给定页面集合。

[`PAGES.ByLinkTitle`](/docs/hugo/methods/pages/bylinktitle/)
:   返回按链接标题升序排序的给定页面集合，若未定义链接标题则回退到标题。

[`PAGES.ByParam`](/docs/hugo/methods/pages/byparam/)
:   返回按给定参数升序排序的给定页面集合。

[`PAGES.ByPublishDate`](/docs/hugo/methods/pages/bypublishdate/)
:   返回按发布日期升序排序的给定页面集合。

[`PAGES.ByTitle`](/docs/hugo/methods/pages/bytitle/)
:   返回按标题升序排序的给定页面集合。

[`PAGES.ByWeight`](/docs/hugo/methods/pages/byweight/)
:   返回按权重升序排序的给定页面集合。

[`PAGES.Reverse`](/docs/hugo/methods/pages/reverse/)
:   返回逆序的给定页面集合。

## 分组

使用这些方法对页面集合分组。

[`PAGES.GroupBy`](/docs/hugo/methods/pages/groupby/)
:   返回按给定字段升序分组的给定页面集合。

[`PAGES.GroupByDate`](/docs/hugo/methods/pages/groupbydate/)
:   返回按日期降序分组的给定页面集合。

[`PAGES.GroupByExpiryDate`](/docs/hugo/methods/pages/groupbyexpirydate/)
:   返回按过期日期降序分组的给定页面集合。

[`PAGES.GroupByLastmod`](/docs/hugo/methods/pages/groupbylastmod/)
:   返回按最后修改日期降序分组的给定页面集合。

[`PAGES.GroupByParam`](/docs/hugo/methods/pages/groupbyparam/)
:   返回按给定参数升序分组的给定页面集合。

[`PAGES.GroupByParamDate`](/docs/hugo/methods/pages/groupbyparamdate/)
:   返回按给定日期参数降序分组的给定页面集合。

[`PAGES.GroupByPublishDate`](/docs/hugo/methods/pages/groupbypublishdate/)
:   返回按发布日期降序分组的给定页面集合。
