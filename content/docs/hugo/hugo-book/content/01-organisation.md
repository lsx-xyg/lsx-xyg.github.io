---
title: "内容组织"
weight: 1
---

# 内容组织

Hugo Book 把某个章节（section）中的页面渲染为侧边栏菜单，默认是 `docs/` 目录。

### 示例目录结构

```
content/
├── docs/
│   ├── _index.md
│   ├── getting-started.md
│   ├── guide/
│   │   ├── _index.md
│   │   ├── install.md
│   │   └── configure.md
│   └── reference/
│       └── _index.md
├── posts/
│   ├── _index.md
│   └── my-post.md
└── _index.md
```

页面先按 `weight` front matter 排序，再按字母顺序排序。章节的 `_index.md` 文件定义了该章节在菜单中的条目。

### 更改菜单章节

默认情况下，`docs/` 下的页面渲染为侧边栏菜单。可通过[配置](#配置)中的 `BookSection` 参数更改；设为 `'/'` 则渲染所有顶层章节。

### 页面布局

主题提供以下几种布局：

| 布局        | 用法                | 说明                |
| --------- | ----------------- | ----------------- |
| （默认）      | 文档页面              | 侧边栏菜单 + 内容 + 可选目录 |
| `landing` | `layout: landing` | 全宽、无侧边栏，用于首页      |
| `book`    | `layout: book`    | 单页视图，列出所有子章节      |
| `posts`   | `posts/` 下的页面     | 博客风格，含日期、标签、分页    |

在 front matter 中设置布局：

`_index.md`

```yaml
---
layout: landing
---
```

front matter 参考见[页面前置元数据](#页面前置元数据)，导航控制见[菜单系统](#菜单系统)。

---
