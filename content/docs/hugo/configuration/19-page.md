---
title: "页面"
weight: 19
---

# 配置页面

配置页面行为。

[*页面集合*](/docs/hugo/quick-reference/05-glossary/#page-collection)的*默认排序顺序*（未设置其他条件时使用）遵循以下优先级：

1. [`weight`](/docs/hugo/content-management/03-front-matter/#weight)（升序）
2. [`date`](/docs/hugo/content-management/03-front-matter/#date)（降序）
3. [`linkTitle`](/docs/hugo/content-management/03-front-matter/#linktitle) 回退到 [`title`](/docs/hugo/content-management/03-front-matter/#title)（升序）
4. 相对于 `content` 目录的路径，包括文件扩展名和任何语言标识符，转换为小写并把空格替换为连字符（升序）

当你在 `Page` 对象上调用以下方法时，Hugo 使用默认排序顺序来确定相对于当前页面的*下一个*和*上一个*页面：

- [`Next`](/docs/hugo/methods/page/next/) 和 [`Prev`](/docs/hugo/methods/page/prev/)
- [`NextInSection`](/docs/hugo/methods/page/nextinsection/) 和 [`PrevInSection`](/docs/hugo/methods/page/previnsection/)

这基于如下默认项目配置：

hugo.

yaml

toml

json

```
page:
  nextPrevInSectionSortOrder: desc
  nextPrevSortOrder: desc
```

```
[page]
  nextPrevInSectionSortOrder = 'desc'
  nextPrevSortOrder = 'desc'
```

```
{
   "page": {
      "nextPrevInSectionSortOrder": "desc",
      "nextPrevSortOrder": "desc"
   }
}
```

`nextPrevInSectionSortOrder`
:   （`string`）当在 `Page` 对象上调用 [`NextInSection`](/docs/hugo/methods/page/nextinsection/) 或 [`PrevInSection`](/docs/hugo/methods/page/previnsection/) 时，用于确定同一 section 内*下一个*和*上一个*页面的排序顺序。有效值为 `asc`（升序）或 `desc`（降序）。默认为 `desc`。

`nextPrevSortOrder`
:   （`string`）当在 `Page` 对象上调用 [`Next`](/docs/hugo/methods/page/next/) 或 [`Prev`](/docs/hugo/methods/page/prev/) 时，用于确定*下一个*和*上一个*页面的排序顺序。有效值为 `asc`（升序）或 `desc`（降序）。默认为 `desc`。

要反转*下一个*和*上一个*的含义：

hugo.

yaml

toml

json

```
page:
  nextPrevInSectionSortOrder: asc
  nextPrevSortOrder: asc
```

```
[page]
  nextPrevInSectionSortOrder = 'asc'
  nextPrevSortOrder = 'asc'
```

```
{
   "page": {
      "nextPrevInSectionSortOrder": "asc",
      "nextPrevSortOrder": "asc"
   }
}
```

这些设置不适用于 `Pages` 对象上的 [`Next`](/docs/hugo/methods/pages/next/) 或 [`Prev`](/docs/hugo/methods/pages/prev/) 方法。
