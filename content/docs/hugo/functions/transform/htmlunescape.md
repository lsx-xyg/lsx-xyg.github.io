---
title: "transform.HTMLUnescape"
weight: 7
---

# transform.HTMLUnescape

返回把每个 HTML 实体替换为对应字符后的给定字符串。

语法
:   transform.HTMLUnescape INPUT

返回值
:   string

别名
:   htmlUnescape

## 用法

`transform.HTMLUnescape` 函数返回把每个 [HTML 实体](https://developer.mozilla.org/en-US/docs/Glossary/Entity)替换为对应字符后的给定字符串。

## 示例

```
{{ transform.HTMLUnescape "Lilo &amp; Stitch" }} → Lilo & Stitch
{{ transform.HTMLUnescape "7 &gt; 6" }} → 7 > 6
```
