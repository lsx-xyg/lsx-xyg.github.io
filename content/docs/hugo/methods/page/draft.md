---
title: "Draft"
---

# Draft

报告给定页面在 front matter 中是否被标记为草稿。

语法
:   PAGE.Draft

返回值
:   bool

默认情况下，构建项目时 Hugo 不发布草稿页面。要在构建时包含草稿页面，请使用 `--buildDrafts` 命令行标志。

content/posts/post-1.md

yaml

toml

json

```
---
draft: true
title: Post 1
---
```

```
+++
draft = true
title = 'Post 1'
+++
```

```
{
   "draft": true,
   "title": "Post 1"
}
```

```
{{ .Draft }} → true
```
