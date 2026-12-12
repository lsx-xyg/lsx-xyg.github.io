---
title: "故障排查"
bookCollapseSection: true
weight: 70
---

# 故障排查

本分类一比一翻译自 Hugo 官方文档 Troubleshooting 章节。

Hugo 在构建时能发现绝大多数问题，但有些问题只在浏览器中才暴露。本分类介绍如何检查数据、开启日志、执行站点审计，以及理解废弃（deprecation）机制。

- [站点审计](01-audit/) —— 上线前用一条命令找出构建期检测不到的问题
- [废弃策略](02-deprecation/) —— Hugo 如何分阶段废弃函数、方法和配置项
- [常见问题](03-faq/) —— 高频问题与解决办法
- [数据检查](04-inspection/) —— 用 `debug.Dump`、`fmt.Printf` 检查数据结构
- [日志](05-logging/) —— 日志级别与模板日志函数
- [性能](06-performance/) —— 构建性能分析与优化
