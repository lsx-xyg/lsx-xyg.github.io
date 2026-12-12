---
title: "短代码"
bookCollapseSection: true
weight: 40
---

# 短代码

本分类一比一翻译自 Hugo 官方文档 Shortcodes 章节。

Hugo 内置了一批短代码，用于在内容中插入无法用纯 Markdown 表达的富内容（表单控件、图表、社交嵌入、条件引用等）。

| 短代码 | 用途 |
| --- | --- |
| [details](01-details/) | 插入可折叠的 `details` 元素 |
| [figure](02-figure/) | 插入带图注、署名、链接的图片 `figure` 元素 |
| [highlight](03-highlight/) | 渲染带语法高亮的代码块 |
| [instagram](04-instagram/) | 嵌入 Instagram 帖子 |
| [param](05-param/) | 插入 front matter 或站点配置中的参数值 |
| [qr](06-qr/) | 生成二维码图片 |
| [ref](07-ref/) | 生成指向站内页面的绝对链接 |
| [relref](08-relref/) | 生成指向站内页面的相对链接 |
| [vimeo](09-vimeo/) | 嵌入 Vimeo 视频 |
| [x](10-x/) | 嵌入 X（原 Twitter）帖子 |
| [youtube](11-youtube/) | 嵌入 YouTube 视频 |

> 说明：本分类中展示短代码用法的代码块，统一使用 Go 模板注释语法转义（`{{</* … */>}}` / `{{%/* … */%}}`），这样既能通过 Hugo 构建，又能在页面上正确显示字面的短代码语法。
