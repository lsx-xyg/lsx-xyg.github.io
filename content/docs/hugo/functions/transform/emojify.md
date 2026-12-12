---
title: "transform.Emojify"
weight: 2
---

# transform.Emojify

返回把 emoji 短代码替换为对应 emoji 字符后的输入。

语法
:   transform.Emojify INPUT

返回值
:   any

别名
:   emojify

## 用法

`transform.Emojify` 函数返回把 emoji 短代码替换为对应 emoji 字符后的输入。可用的 emoji 见 [emoji 短代码](https://gohugo.io/quick-reference/emojis/)列表。

返回类型取决于 `INPUT` 的类型。如果 `INPUT` 是 `template.HTML` 类型，函数返回 `template.HTML`；否则返回 `string`。

在 HTML 模板中打印 `string` 结果时，Hugo 会转义结果中的 HTML 元素。要避免转义，请把 `template.HTML` 值作为 `INPUT` 传入，例如 [`safe.HTML`](https://gohugo.io/functions/safe/html/) 函数的返回值。详见[安全类型](https://gohugo.io/quick-reference/data-types/#safe-types)。

本函数用于模板。若要替换内容文件中的 emoji 短代码，请在项目配置中把 [`enableEmoji`](https://gohugo.io/configuration/all/#enableemoji) 设为 `true`。

## 示例

```
{{ transform.Emojify "I :heart: Hugo" }} → I ❤️ Hugo
```

对比 `string` 与 `template.HTML` 输入，展示原始 HTML 输出：

```
{{ "I :heart: <b>Hugo</b>" | transform.Emojify }} → I ❤️ &lt;b&gt;Hugo&lt;/b&gt;
{{ "I :heart: <b>Hugo</b>" | safeHTML | transform.Emojify }} → I ❤️ <b>Hugo</b>
```
