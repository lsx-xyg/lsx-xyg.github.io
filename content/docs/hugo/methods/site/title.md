---
title: "Title"
---

# Title

返回项目配置中定义的标题。

语法
:   SITE.Title

返回值
:   string

项目配置：

hugo.

yaml

toml

json

```
title: My Documentation Site
```

```
title = 'My Documentation Site'
```

```
{
   "title": "My Documentation Site"
}
```

Template:

```
{{ site.Title }} → My Documentation Site
```
