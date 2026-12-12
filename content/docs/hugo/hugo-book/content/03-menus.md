---
title: "菜单系统"
weight: 3
---

# 菜单系统

Hugo Book 支持两类菜单：由内容结构自动生成的**文件树菜单**，以及用于额外导航的 Hugo **标准菜单系统**。

### 文件树菜单

侧边栏菜单由 `BookSection` 目录（默认 `docs/`）中的页面自动生成，层级结构与目录结构一一对应。

可通过[页面 front matter](#页面前置元数据)控制章节的显示方式。

### Hugo 菜单

主题渲染三个 Hugo 菜单位置：

| 菜单            | 位置                                        |
| ------------- | ----------------------------------------- |
| `menu.before` | 渲染在文件树菜单**上方**                            |
| `menu.after`  | 渲染在文件树菜单**下方**                            |
| `menu.home`   | 渲染在落地页（landing）头部（仅 `layout: landing` 页面） |

**配置**

在站点配置中定义菜单：

`hugo.toml`

```toml
[[menu.before]]
  name = 'Overview'
  url = '/overview/'
  weight = 1

[[menu.after]]
  name = 'Github'
  url = 'https://github.com/user/repo'
  weight = 10

[[menu.after]]
  name = 'Hugo Themes'
  url = 'https://themes.gohugo.io/themes/hugo-book/'
  weight = 20
```

或通过 front matter 把页面加入菜单：

```yaml
---
title: Blog
menu:
  after:
    weight: 5
---
```

**菜单项参数**

菜单项在 `[params]` 下支持以下参数：

`hugo.toml`

```toml
[[menu.after]]
  name = 'Example'
  url = '/example/'
  weight = 10
  [menu.after.params]
    class = 'custom-class'     # 添加到菜单项的 CSS 类
    bookIcon = 'star'          # 菜单项旁显示的图标名
    bookNewTab = true          # 在新标签页打开链接
    bookCollapseSection = true # 折叠子项
```

---
