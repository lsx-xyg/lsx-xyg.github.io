---
title: "Page"
---

# Page

返回调用该短代码的 `Page` 对象。

语法
:   SHORTCODE.Page

返回值
:   hugolib.pageForShortcode

使用这些内容：

content/books/les-miserables.md

yaml

toml

json

```
---
author: Victor Hugo
isbn: 978-0451419439
publication_year: 1862
title: Les Misérables
---
```

```
+++
author = 'Victor Hugo'
isbn = '978-0451419439'
publication_year = 1862
title = 'Les Misérables'
+++
```

```
{
   "author": "Victor Hugo",
   "isbn": "978-0451419439",
   "publication_year": 1862,
   "title": "Les Misérables"
}
```

调用这个短代码：

```
{{</* book-details */>}}
```

我们可以使用 `Page` 方法访问 front matter 值：

layouts/\_shortcodes/book-details.html

```
<ul>
  <li>Title: {{ .Page.Title }}</li>
  <li>Author: {{ .Page.Params.author }}</li>
  <li>Published: {{ .Page.Params.publication_year }}</li>
  <li>ISBN: {{ .Page.Params.isbn }}</li>
</ul>
```
