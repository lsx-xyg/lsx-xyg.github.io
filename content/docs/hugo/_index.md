---
title: "Hugo 中文文档"
bookCollapseSection: true
weight: 1
---

# Hugo 中文文档

本目录是 [Hugo 官方文档](https://gohugo.io/documentation/) 的中文翻译，按官方原始目录结构组织，逐页对应翻译。

Hugo 是一个用 Go 编写的静态站点生成器，为速度而优化，为灵活性而设计。

## 文档分类

已完成翻译并收录的分类（点击可进入）：

| 分类 | 内容 | 页数 |
| --- | --- | --- |
| [关于 Hugo](about/) | 简介、特性、安全模型、许可证 | 4 |
| [入门](getting-started/) | 安装后的快速开始、目录结构、基本用法 | 3 |
| [安装](installation/) | macOS、Linux、Windows、BSD | 4 |
| [配置](configuration/) | 配置文件与目录、全部配置项、标记、媒体类型、模块、输出格式、缓存、永久链接等 | 34 |
| [模板](templates/) | 模板类型、查找顺序、上下文、变量、函数、局部模板、分页等 | 12 |
| [渲染钩子](render-hooks/) | 引用块、代码块、标题、图片、链接、表格、短代码等 | 8 |
| [内容管理](content-management/) | 内容组织、Front Matter、页面包、多语言、分类法、原型、摘要等 | 20 |
| [短代码](shortcodes/) | Hugo 内置短代码的完整参考 | 11 |
| [函数](functions/) | 模板函数参考：30 个命名空间，共 284 个函数 | 284 |
| [方法](methods/) | 对象方法参考：`Page`、`Site`、`Resource`、`Time`、`Taxonomy`、`Shortcode` 等 | 267 |
| [命令行](commands/) | Hugo CLI 全部命令：`hugo build`、`server`、`mod`、`new`、`list` 等 | 44 |
| [Hugo 模块](hugo-modules/) | 导入、更新、主题组件、Node 依赖 | 4 |
| [Hugo Pipes](hugo-pipes/) | 资源获取、拼接、压缩、Sass、PostCSS、Babel 等 | 9 |
| [托管与部署](host-and-deploy/) | GitHub Pages、Netlify、Cloudflare、Vercel、rsync 等 15 种方式 | 15 |
| [故障排查](troubleshooting/) | 站点审计、废弃机制、常见问题、日志、性能 | 6 |
| [快速参考](quick-reference/) | 数据类型、Emoji、函数索引、方法索引、术语表、页面集合、高亮样式 | 8 |
| [Hugo Book 文档](hugo-book/) | 主题配置、内容组织、定制、内置短代码 | 20 |

合计 **754 个内容页**（另有各类 `_index.md` 索引页）。官方参考区的函数、方法、命令行三大部分均已逐页译完。

## 阅读建议

- 想快速建站：从[入门](getting-started/)开始，再看[内容管理](content-management/)。
- 想改模板：先读[模板](templates/)的模板查找顺序，再按需查[快速参考](quick-reference/)的函数与方法索引。
- 想调配置：直接看[配置](configuration/)下的[全部配置项](configuration/02-all/)，那里按分类列出了每个键。

> 说明：`functions`（315 页）、`methods`（269 页）、`commands`（45 页）三大官方参考区均已逐页译完。译文中的链接指向 Hugo 英文官方原文，以便对照查阅最新内容。若发现译文与原文有出入，以英文原文为准。
