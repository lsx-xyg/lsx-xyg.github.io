---
title: "Sitemap"
---

# Sitemap

返回给定页面在 front matter 中定义的 sitemap 设置；未定义时退回项目配置中的 sitemap 设置。

语法
:   PAGE.Sitemap

返回值
:   config.SitemapConfig

对 `Page` 对象上 `Sitemap` 方法的访问仅限于[站点地图模板](https://gohugo.io/templates/sitemap/)。

## 方法

在 `Sitemap` 对象上使用这些方法。

`ChangeFreq`
:   (`string`) 页面可能更改的频率。有效值为 `always`、`hourly`、`daily`、`weekly`、`monthly`、`yearly` 和 `never`。默认值为 `""` 时，Hugo 会在站点地图中省略此字段。参见[详情](https://www.sitemaps.org/protocol.html#changefreqdef)。

    ```
    {{ .Sitemap.ChangeFreq }}
    ```

`Disable`
:   (`bool`) 是否禁用页面收录。默认为 `false`。在 front matter 中设为 `true` 可排除该页面。

    ```
    {{ .Sitemap.Disable }}
    ```

`Priority`
:   (`float`) 页面相对于站点上任何其他页面的优先级。有效值范围为 0.0 到 1.0。默认值为 `-1` 时，Hugo 会在站点地图中省略此字段。参见[详情](https://www.sitemaps.org/protocol.html#prioritydef)。

    ```
    {{ .Sitemap.Priority }}
    ```

## 示例

此示例使用这份项目配置：

hugo.

yaml

toml

json

```
sitemap:
  changeFreq: monthly
```

```
[sitemap]
  changeFreq = 'monthly'
```

```
{
   "sitemap": {
      "changeFreq": "monthly"
   }
}
```

以及这些内容：

content/news.md

yaml

toml

json

```
---
sitemap:
  changeFreq: hourly
title: News
---
```

```
+++
title = 'News'
[sitemap]
  changeFreq = 'hourly'
+++
```

```
{
   "sitemap": {
      "changeFreq": "hourly"
   },
   "title": "News"
}
```

以及这个简易站点地图模板：

layouts/sitemap.xml

```
{{ printf "<?xml version=\"1.0\" encoding=\"utf-8\" standalone=\"yes\"?>" | safeHTML }}
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
  xmlns:xhtml="http://www.w3.org/1999/xhtml">
  {{ range .Pages }}
    <url>
      <loc>{{ .Permalink }}</loc>
      {{ if not .Lastmod.IsZero }}
        <lastmod>{{ .Lastmod.Format "2006-01-02T15:04:05-07:00" | safeHTML }}</lastmod>
      {{ end }}
      {{ with .Sitemap.ChangeFreq }}
        <changefreq>{{ . }}</changefreq>
      {{ end }}
    </url>
  {{ end }}
</urlset>
```

news 页面的更改频率为 `hourly`，其他页面为 `monthly`。
