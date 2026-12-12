---
title: "多语言支持"
weight: 5
---

# 多语言支持

Hugo Book 支持 Hugo 的[多语言模式](https://gohugo.io/content-management/multilingual/)，按目录区分内容翻译。


### 配置

在站点配置中定义语言：

`hugo.toml`

```toml
[languages]
[languages.en]
  label = 'English'
  contentDir = 'content.en'
  weight = 1

[languages.zh]
  label = 'Chinese'
  contentDir = 'content.zh'
  weight = 2

[languages.he]
  label = 'Hebrew'
  contentDir = 'content.he'
  direction = 'rtl'
  weight = 3
```

配置多种语言后，语言选择器下拉菜单会自动出现。

### RTL 支持

对某种语言设置 `direction = 'rtl'` 即可启用从右到左的布局，包括侧边栏菜单在内的整个页面布局都会自动镜像。

### 翻译下拉菜单

所有配置的语言都会出现在选择器中。若当前页面缺少某语言的译文，则该语言链接指向其首页。

---
