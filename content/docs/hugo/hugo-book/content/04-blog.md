---
title: "博客"
weight: 4
---

# 博客

Hugo Book 内置了博客风格文章的模板，支持日期、标签和分页。博客功能非常基础。

### 设置

在内容目录中创建 `posts/` 章节：

```
content/
└── posts/
    ├── _index.md
    └── my-first-post.md
```

把博客章节加入菜单，方便读者找到：

```yaml
---
title: Blog
menu:
  after:
    weight: 5
---
```

### 文章前置元数据

```yaml
---
title: "My First Post"
date: 2025-01-15
tags: ["hugo", "documentation"]
categories: ["Guides"]
---
```

### 缩略图

文章可显示缩略图。默认主题会在文章的页面包中查找名为 `thumbnail.*` 的文件。可按文章覆盖该模式：

```yaml
---
bookPostThumbnail: "cover.*"
---
```

### 日期格式

日期显示格式通过 `BookDateFormat` 全站配置，详见[配置](#配置)。

---
