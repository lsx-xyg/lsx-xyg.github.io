---
title: "标签页 Tabs"
weight: 9
---

# 标签页 Tabs

按场景组织内容，例如为各支持的平台分别展示安装说明。

**语法**

```
&#123;&#123;< tabs >&#125;&#125;
&#123;&#123;% tab "第一个" %&#125;&#125; Markdown 内容 &#123;&#123;% /tab %&#125;&#125;
&#123;&#123;% tab "第二个" %&#125;&#125; Markdown 内容 &#123;&#123;% /tab %&#125;&#125;
&#123;&#123;< /tabs >&#125;&#125;
```

示例：

- macOS：`brew install hugo`
- Linux：`sudo snap install hugo`
- Windows：`choco install hugo`
