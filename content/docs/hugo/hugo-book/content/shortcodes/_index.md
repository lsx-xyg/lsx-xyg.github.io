---
title: "短代码"
bookCollapseSection: true
weight: 1
---

# 短代码

Hugo Book 内置了面向常见文档场景的短代码（shortcode）。所有交互式短代码都基于纯 CSS 技术，无需 JavaScript 即可工作。

Hugo 短代码使用两种定界符风格：

- `{{</* shortcode >*/>}}`：把内部内容作为**纯 HTML** 渲染，用于不含 markdown 的短代码。
- `{{%/* shortcode */%}}`：把内部内容作为 **markdown** 处理，用于短代码体中包含 markdown 格式的情况。

> 当内容体中含有需要渲染的 markdown 时使用 `{{%/* shortcode */%}}`；`{{</* shortcode >*/>}}` 会原样传递内容，不做 markdown 处理。
> 嵌套短代码时（例如分栏中放标签页），外层短代码必须使用 `{{%/* shortcode */%}}`，以便内部的短代码和 markdown 得到处理。


## 短代码列表

- [Asciinema](01-asciinema/)
- [按钮 Buttons](02-buttons/)
- [分栏 Columns](03-columns/)
- [折叠面板 Details](04-details/)
- [图片 Images](05-images/)
- [提示 Hints](06-hints/)
- [Mermaid 图表](07-mermaid/)
- [步骤 Steps](08-steps/)
- [标签页 Tabs](09-tabs/)
- [KaTeX 数学公式](10-katex/)
