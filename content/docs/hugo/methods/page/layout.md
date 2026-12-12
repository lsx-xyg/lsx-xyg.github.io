---
title: "Layout"
---

# Layout

返回给定页面在 front matter 中定义的布局。

语法
:   PAGE.Layout

返回值
:   string

## 用法

`Page` 对象上的 `Layout` 方法返回由 front matter 中 [`layout`](/docs/hugo/content-management/03-front-matter/#layout) 字段定义的给定页面的布局。如果未定义 `layout` 字段，该方法返回空字符串。

在 front matter 中设置 `layout` 字段以[指定特定模板](/docs/hugo/templates/02-lookup-order/#target-a-template)。模板中很少使用此方法。

## 示例

此示例使用这份 front matter：

content/contact.md

yaml

toml

json

```
---
layout: contact
title: Contact
---
```

```
+++
layout = 'contact'
title = 'Contact'
+++
```

```
{
   "layout": "contact",
   "title": "Contact"
}
```

```
{{ .Layout }} → contact
```
