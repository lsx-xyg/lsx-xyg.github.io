---
title: "Pages"
---

# Pages

返回全部页面的集合。

语法
:   SITE.Pages

返回值
:   page.Pages

此方法按[默认排序顺序](https://gohugo.io/quick-reference/glossary/#default-sort-order)返回当前语言中的所有页面[类型](https://gohugo.io/quick-reference/glossary/#kind)，包括首页、section 页面、分类法页面、术语页面和常规页面。

在大多数情况下，你应改用 [`RegularPages`](https://gohugo.io/methods/site/regularpages/) 方法。

```
{{ range site.Pages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
