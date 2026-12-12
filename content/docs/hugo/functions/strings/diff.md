---
title: "strings.Diff"
weight: 8
---

# strings.Diff

以统一差异格式返回两段文本的锚定差异。

语法
:   strings.Diff OLDNAME OLD NEWNAME NEW

返回值
:   string

## 用法

`strings.Diff` 函数以统一差异格式返回文本 `OLD` 与 `NEW` 的锚定差异，并用 `OLDNAME`、`NEWNAME` 作为差异头中的标签。若 `OLD` 与 `NEW` 完全相同，函数返回空字符串。

## 示例

下面的例子比较两段 HTML 片段，再把差异交给 [`transform.Highlight`](https://gohugo.io/functions/transform/highlight/) 函数做语法高亮渲染：

```
{{ $want := `
<p>The product of 6 and 7 is 42.</p>
<p>The product of 7 and 6 is 42.</p>
` }}

{{ $got := `
<p>The product of 6 and 7 is 42.</p>
<p>The product of 7 and 6 is 13.</p>
` }}

{{ $diff := strings.Diff "want" $want "got" $got }}
{{ transform.Highlight $diff "diff" }}
```

渲染结果：

![屏幕截图](https://gohugo.io/functions/strings/diff/diff-screen-capture.png)
