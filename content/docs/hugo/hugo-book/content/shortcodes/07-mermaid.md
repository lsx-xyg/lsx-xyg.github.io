---
title: "Mermaid 图表"
weight: 7
---

# Mermaid 图表

用 [Mermaid](https://mermaid.js.org/) 渲染图表和图形。库在首次使用时自动加载；默认图表配色跟随站点主题。

> 可在项目中创建 `assets/mermaid.json` 覆盖 Mermaid 初始化配置，其中设置的 `theme` 优先于 CSS 变量。

**语法**

推荐使用围栏代码块，也可用短代码：

````markdown
```mermaid
graph LR
    A --> B
```
````

```
&#123;&#123;< mermaid [class="..."] >&#125;&#125;
graph LR
    A --> B
&#123;&#123;< /mermaid >&#125;&#125;
```

示例（流程图、时序图、饼图、Git 图等）：

````markdown
```mermaid
flowchart TD
    A[内容文件] --> B[Hugo 构建]
    B --> C[HTML 输出]
    B --> D[搜索索引]
    B --> E[RSS 订阅]
```
````

更多图表类型参见 [Mermaid 文档](https://mermaid.js.org/syntax/flowchart.html)。
