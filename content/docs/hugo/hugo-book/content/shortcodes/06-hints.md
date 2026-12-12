---
title: "提示 Hints"
weight: 6
---

# 提示 Hints

用于注释、警告及其他上下文消息的提示块（callout），同时支持标准的 GitHub markdown 警报语法。

**语法**

```
&#123;&#123;% hint [info|success|warning|danger] %&#125;&#125;
Markdown 内容
&#123;&#123;% /hint %&#125;&#125;
```

或使用 markdown 警报：

```
> [!NOTE|TIP|IMPORTANT|WARNING|CAUTION]
> Markdown 内容
```

四种提示类型的用途：

- **Default（默认）**：未指定类型时的提示。
- **Info（信息）**：用于帮助读者的补充信息。
- **Success（成功）**：用于强调推荐做法或正面结果。
- **Warning（警告）**：用于重要提醒或潜在问题。
- **Danger（危险）**：用于关于破坏性变更或数据丢失的严重警告。

**Markdown 警报**

同时支持标准 GitHub markdown 警报语法：

```
> 在配置中设置 disablePathToLower = true 以保留 URL 大小写。
> Mermaid 和 KaTeX 短代码需要 unsafe = true 的 goldmark 设置。
> Service Worker 支持属于实验性功能，未来版本可能变更。
> 启用 BookPortableLinks = 'error' 后，任何缺失的 markdown 链接目标都会导致构建失败。
```
