---
title: "按钮 Buttons"
weight: 2
---

# 按钮 Buttons

带样式的链接，可指向本地页面或外部 URL，外链会自动在新标签页打开。

**语法**

```
&#123;&#123;< button relref="/" [class="..."] >&#125;&#125;返回首页&#123;&#123;< /button >&#125;&#125;
&#123;&#123;< button href="https://github.com/alex-shpak/hugo-book" >&#125;&#125;Github&#123;&#123;< /button >&#125;&#125;
```

**参数**

- `href`：外部链接的 URL。
- `relref`：内部链接的 Hugo 页面引用。
- `class`：额外的 CSS 类。
