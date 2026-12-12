---
title: "样式定制"
weight: 1
---

# 样式定制

### 内置主题

主题自带一组预定义的配色方案，在站点配置中使用 `BookTheme` 参数：

`hugo.toml`

```toml
[params]
  BookTheme = 'light'  # 或 'dark'、'auto'
```

| 主题 | 说明 |
| --- | --- |
| `light` | 默认。浅色背景配深色文字 |
| `dark` | 深色背景（Nord 配色）配浅色文字 |
| `auto` | 根据操作系统在浅色/深色间切换 |
| `contrast-light` | 高对比度浅色版本 |
| `contrast-dark` | 高对比度深色版本 |
| `contrast-auto` | 高对比度、自动切换 |
| `catppuccin-light` | [Catppuccin](https://catppuccin.com/) Latte 配色 |
| `catppuccin-dark` | Catppuccin Frappe 配色 |
| `catppuccin-auto` | Catppuccin，自动切换 |
| `ayu-light` | [Ayu](https://github.com/ayu-theme) 浅色配色 |
| `ayu-dark` | Ayu mirage 深色配色 |
| `ayu-auto` | Ayu，自动切换 |

除 `light`、`dark`、`auto` 之外的主题列表并非一成不变，未来可能调整。

### 自定义主题

主题本质上就是一组由 `data-theme` 选择的 CSS 变量。你可以在 `assets/styles/custom.css` 中定义自己的主题：

`assets/styles/custom.css`

```css
:root[data-theme="mytheme"] {
  --body-background: #fafafa;
  --body-font-color: #333;
  ...
}
```

然后设置 `BookTheme = 'mytheme'`。

### 自定义样式

`assets/styles/custom.css` 最后加载，因此会覆盖所有主题样式——你可以在不修改主题源码的情况下定制样式：

`assets/styles/custom.css`

```css
.book-page {
  max-width: 60rem;
}

.book-menu nav {
  font-size: 0.9rem;
}
```

### CSS 变量

主题由 CSS 变量驱动：

- 各主题配色：[`assets/styles/themes.css`](https://github.com/alex-shpak/hugo-book/blob/main/assets/styles/themes.css)
- 基础 token（字号、间距等）：[`assets/styles/variables.css`](https://github.com/alex-shpak/hugo-book/blob/main/assets/styles/variables.css)

在 `assets/styles/custom.css` 中覆盖任意变量即可。要调整当前主题而不论激活的是哪一个，可用 `:root` 选择器：

`assets/styles/custom.css`

```css
:root {
  --menu-width: 18rem;
}
```

### 文件覆盖

Hugo 的[查找顺序（lookup order）](https://gohugo.io/templates/lookup-order/)允许你通过在项目中创建同名文件来覆盖任意主题文件：

- `layouts/`：覆盖模板和局部模板
- `assets/`：覆盖 CSS 和 JavaScript
- `static/`：覆盖静态文件（favicon、图片）
- `i18n/`：覆盖或新增翻译

---
