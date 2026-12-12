---
title: "折叠面板 Details"
weight: 4
---

# 折叠面板 Details

使用 HTML5 `<details>` 元素实现可折叠内容。

**语法**

位置参数：

```
&#123;&#123;% details "标题" [open] %&#125;&#125;
Markdown 内容
&#123;&#123;% /details %&#125;&#125;
```

命名参数：

```
&#123;&#123;% details title="标题" open=true %&#125;&#125;
Markdown 内容
&#123;&#123;% /details %&#125;&#125;
```

**参数**

- `title`（或第一个位置参数）：折叠时显示的摘要文字。
- `open`（或第二个位置参数）：初始为展开状态，默认折叠。
