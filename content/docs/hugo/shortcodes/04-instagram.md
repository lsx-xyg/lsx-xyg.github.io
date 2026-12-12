---
title: "Instagram 短代码"
weight: 4
---

# Instagram 短代码

使用 `instagram` 短代码把 Instagram 帖子嵌入到内容中。

## 用法

`instagram` 短代码嵌入具有给定 ID 的 Instagram 帖子。该 ID 是帖子 URL 的最后一段。例如，`https://www.instagram.com/p/CxOWiQNP2MO/` 处帖子的 ID 是 `CxOWiQNP2MO`。

在项目配置中调整该短代码的隐私设置。以下是默认设置：

```yaml
privacy:
  instagram:
    disable: false
    simple: false
```

```toml
[privacy]
  [privacy.instagram]
    disable = false
    simple = false
```

```json
{
   "privacy": {
      "instagram": {
         "disable": false,
         "simple": false
      }
   }
}
```

`disable`
:   （`bool`）是否禁用该短代码。默认为 `false`。

`simple`
:   （`bool`）是否启用图片卡片生成的简单模式。为 `true` 时，Hugo 会创建不带 JavaScript 的静态卡片。该模式仅支持图片卡片，浏览器直接从 Instagram 的服务器加载图片。默认为 `false`。

要覆盖 Hugo 内嵌的 `instagram` 短代码，请把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_shortcodes/instagram.html)复制到 `layouts/_shortcodes` 目录下的同名文件。

## 参数

`instagram` 短代码接受单个位置参数。

`ID`
:   （`string`）Instagram 帖子的 ID。

## 示例

`content/example.md`：

```text
{{</* instagram CxOWiQNP2MO */>}}
```

你的浏览器会显示为：

> [View this post on Instagram](https://www.instagram.com/p/CxOWiQNP2MO)
