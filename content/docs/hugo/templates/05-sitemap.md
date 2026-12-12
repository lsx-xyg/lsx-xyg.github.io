---
title: "Sitemap 模板"
weight: 5
---

# Sitemap 模板

Hugo 提供内置的站点地图（sitemap）模板。

## 概述

Hugo 的内置站点地图模板符合[站点地图协议](https://www.sitemaps.org/protocol.html) v0.9。

对于单语言项目，Hugo 使用[内置站点地图模板](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/sitemap.xml)在 `public` 目录根部生成一个 sitemap.xml 文件。

对于多语言项目，Hugo 生成这些文件：

- 使用内置站点地图模板在每个站点（语言）的根部生成一个 sitemap.xml 文件
- 使用[内置站点地图索引模板](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/sitemapindex.xml)在 `public` 目录根部生成一个 sitemap.xml 文件

## 配置

在[站点地图配置](https://gohugo.io/configuration/sitemap/)中为所有页面设置默认值。

## 覆盖默认值

在 front matter 中覆盖给定页面的默认值：

news.md

yaml

toml

json

```
---
sitemap:
  changefreq: weekly
  disable: true
  priority: 0.8
title: News
---
```

```
+++
title = 'News'
[sitemap]
  changefreq = 'weekly'
  disable = true
  priority = 0.8
+++
```

```
{
   "sitemap": {
      "changefreq": "weekly",
      "disable": true,
      "priority": 0.8
   },
   "title": "News"
}
```

## 覆盖内置模板

要覆盖内置站点地图模板，在项目中或在[模块](https://gohugo.io/quick-reference/glossary/#module)中创建一个 `layouts/sitemap.xml` 文件。在遍历页面集合时，用 `.Sitemap.ChangeFreq` 和 `.Sitemap.Priority` 访问每个页面的更改频率和优先级。

要覆盖内置站点地图索引模板，创建一个 `layouts/sitemapindex.xml` 文件。

要为某种语言、角色或版本使用不同的站点地图模板，可在文件名中包含一个[标识符](https://gohugo.io/templates/lookup-order/#file-names)，如 `layouts/sitemap.de.xml` 或 `layouts/sitemap._role_member_.xml`。

## 禁用站点地图生成

要禁用站点地图生成，在项目配置中添加：

hugo.yaml

```
disableKinds:
- sitemap
```

hugo.toml

```
disableKinds = ['sitemap']
```

hugo.json

```
{
   "disableKinds": [
      "sitemap"
   ]
}
```
