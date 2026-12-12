---
title: "注入局部模板"
weight: 2
---

# 注入局部模板

主题在页面布局的关键位置提供了空的局部模板（partial）。覆盖这些文件即可注入自定义 HTML，而无需修改基础模板。

在项目的 `layouts/_partials/docs/inject/` 目录中创建对应文件：

| 局部模板 | 位置 |
| --- | --- |
| `inject/head.html` | `<head>` 内，例如 meta 标签、样式表、脚本 |
| `inject/body.html` | `</body>` 之前，例如统计、聊天组件、脚本 |
| `inject/menu-before.html` | 侧边栏菜单之前 |
| `inject/menu-after.html` | 侧边栏菜单之后 |
| `inject/content-before.html` | 页面内容之前 |
| `inject/content-after.html` | 页面内容之后 |
| `inject/toc-before.html` | 目录之前 |
| `inject/toc-after.html` | 目录之后 |
| `inject/footer.html` | 页面页脚内 |

### 示例

要添加 Google Analytics 脚本，创建 `layouts/_partials/docs/inject/head.html`：

```
&#123;&#123; with .Site.Params.googleAnalytics &#125;&#125;
<script async src="https://www.googletagmanager.com/gtag/js?id=&#123;&#123; . &#125;&#125;"></script>
&#123;&#123; end &#125;&#125;
```

要在每个页面上方添加自定义横幅，创建 `layouts/_partials/docs/inject/content-before.html`：

```html
<div class="my-banner">
  本文档适用于 2.0 版本。参见 <a href="/v1/">1.0 版本文档</a>。
</div>
```

---
