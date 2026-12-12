---
title: "站点地图"
weight: 31
---

# 配置站点地图

配置站点地图（sitemap）。

这些是默认的站点地图配置值。除非在 front matter 中覆盖，它们适用于所有页面。

hugo.

yaml

toml

json

```
sitemap:
  changeFreq: ''
  disable: false
  filename: sitemap.xml
  priority: -1
```

```
[sitemap]
  changeFreq = ''
  disable = false
  filename = 'sitemap.xml'
  priority = -1
```

```
{
   "sitemap": {
      "changeFreq": "",
      "disable": false,
      "filename": "sitemap.xml",
      "priority": -1
   }
}
```

`changefreq`
:   （`string`）页面可能更改的频率。有效值为 `always`、`hourly`、`daily`、`weekly`、`monthly`、`yearly` 和 `never`。使用默认值 `""` 时，Hugo 会在站点地图中省略此字段。参见[详情](https://www.sitemaps.org/protocol.html#changefreqdef)。

`disable`
:   （`bool`）是否禁用页面包含。默认为 `false`。在 front matter 中设为 `true` 可排除该页面。

`filename`
:   （`string`）生成的文件名。默认为 `sitemap.xml`。

`priority`
:   （`float`）某页面相对于站点中其他任何页面的优先级。有效值范围为 0.0 到 1.0。使用默认值 `-1` 时，Hugo 会在站点地图中省略此字段。参见[详情](https://www.sitemaps.org/protocol.html#prioritydef)。
