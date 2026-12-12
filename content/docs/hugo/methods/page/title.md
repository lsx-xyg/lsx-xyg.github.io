---
title: "Title"
---

# Title

返回给定页面的标题。

语法
:   PAGE.Title

返回值
:   string

对于由文件支撑的页面，`Title` 方法返回 front matter 中定义的 `title` 字段：

content/about.md

yaml

toml

json

```
---
title: About us
---
```

```
+++
title = 'About us'
+++
```

```
{
   "title": "About us"
}
```

```
{{ .Title }} → About us
```

当页面并非由文件支撑时，`Title` 方法的返回值取决于页面[类型](https://gohugo.io/quick-reference/glossary/#kind)。

| 页面类型 | 页面非文件支撑时的标题 |
| --- | --- |
| home | 站点标题 |
| section | section 名称（首字母大写并复数化） |
| taxonomy | 分类法名称（首字母大写） |
| term | 术语名称（首字母大写） |

你可以在项目配置中禁用自动首字母大写和复数化：

hugo.

yaml

toml

json

```
capitalizeListTitles: false
pluralizeListTitles: false
```

```
capitalizeListTitles = false
pluralizeListTitles = false
```

```
{
   "capitalizeListTitles": false,
   "pluralizeListTitles": false
}
```

你可以在项目配置中把首字母大写样式改为 `ap`、`chicago`、`go`、`firstupper` 或 `none` 之一。例如：

hugo.

yaml

toml

json

```
titleCaseStyle: firstupper
```

```
titleCaseStyle = 'firstupper'
```

```
{
   "titleCaseStyle": "firstupper"
}
```

参见[详情](https://gohugo.io/configuration/all/#title-case-style)。
