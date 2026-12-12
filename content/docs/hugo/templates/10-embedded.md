---
title: "内置 Partial 模板"
weight: 10
---

# 内置 Partial 模板

Hugo 为常见用例提供内置的 partial 模板。

## Disqus

要覆盖 Hugo 内置的 Disqus 模板，把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_partials/disqus.html)复制到 `layouts/_partials` 目录中同名文件里，然后在模板中用 [`partial`](https://gohugo.io/functions/partials/include/) 函数调用它：

`{{ partial "disqus.html" . }}`

Hugo 包含一个用于 [Disqus](https://disqus.com) 的内置模板，Disqus 是一个适用于静态和动态网站的评论系统。要使用该模板，你必须先通过[注册](https://disqus.com/profile/signup/)免费服务获得 Disqus shortname。

要引入该内置模板：

```
{{ partial "disqus.html" . }}
```

### 配置

要使用 Hugo 的 Disqus 模板，先设置一个配置值：

hugo.yaml

```
services:
  disqus:
    shortname: your-disqus-shortname
```

hugo.toml

```
[services]
  [services.disqus]
    shortname = 'your-disqus-shortname'
```

hugo.json

```
{
   "services": {
      "disqus": {
         "shortname": "your-disqus-shortname"
      }
   }
}
```

你也可以在给定页面的 [front matter](https://gohugo.io/content-management/front-matter/) 中设置以下内容：

`disqus_identifier`
:   （`string`）页面讨论帖的唯一标识符。设置它可以在 URL 变化时保留评论线程。

`disqus_title`
:   （`string`）讨论帖的标题。

`disqus_url`
:   （`string`）讨论帖的规范 URL。用它覆盖 Disqus 用于识别帖子的 URL，例如当相同内容在多个 URL 提供时。

content/blog/my-post.md

```
---
params:
  disqus_identifier: unique-identifier
  disqus_title: Post title
  disqus_url: https://example.org/blog/my-post/
---
```

```
+++
[params]
  disqus_identifier = 'unique-identifier'
  disqus_title = 'Post title'
  disqus_url = 'https://example.org/blog/my-post/'
+++
```

```
{
   "params": {
      "disqus_identifier": "unique-identifier",
      "disqus_title": "Post title",
      "disqus_url": "https://example.org/blog/my-post/"
   }
}
```

在本地预览站点时，Hugo 会把 Disqus 组件替换为消息 “Disqus comments not available by default when the website is previewed locally.”。

### 隐私

在项目配置中调整相关的隐私设置。

hugo.yaml

```
privacy:
  disqus:
    disable: false
```

hugo.toml

```
[privacy]
  [privacy.disqus]
    disable = false
```

hugo.json

```
{
   "privacy": {
      "disqus": {
         "disable": false
      }
   }
}
```

`disable`
:   （`bool`）是否禁用该模板。默认为 `false`。

## Google Analytics

要覆盖 Hugo 内置的 Google Analytics 模板，把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_partials/google_analytics.html)复制到 `layouts/_partials` 目录中同名文件里，然后在模板中用 [`partial`](https://gohugo.io/functions/partials/include/) 函数调用它：

`{{ partial "google_analytics.html" . }}`

Hugo 包含一个用于 [Google Analytics 4](https://support.google.com/analytics/answer/10089681) 的内置模板。

要引入该内置模板：

```
{{ partial "google_analytics.html" . }}
```

### 配置

在配置文件中提供你的跟踪 ID：

hugo.yaml

```
services:
  googleAnalytics:
    id: G-MEASUREMENT_ID
```

hugo.toml

```
[services]
  [services.googleAnalytics]
    id = 'G-MEASUREMENT_ID'
```

hugo.json

```
{
   "services": {
      "googleAnalytics": {
         "id": "G-MEASUREMENT_ID"
      }
   }
}
```

### 隐私

在项目配置中调整相关的隐私设置。

hugo.yaml

```
privacy:
  googleAnalytics:
    disable: false
    respectDoNotTrack: true
```

hugo.toml

```
[privacy]
  [privacy.googleAnalytics]
    disable = false
    respectDoNotTrack = true
```

hugo.json

```
{
   "privacy": {
      "googleAnalytics": {
         "disable": false,
         "respectDoNotTrack": true
      }
   }
}
```

`disable`
:   （`bool`）是否禁用该模板。默认为 `false`。

`respectDoNotTrack`
:   （`bool`）是否尊重浏览器的"do not track"（请勿跟踪）设置。默认为 `true`。

## Open Graph

要覆盖 Hugo 内置的 Open Graph 模板，把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_partials/opengraph.html)复制到 `layouts/_partials` 目录中同名文件里，然后在模板中用 [`partial`](https://gohugo.io/functions/partials/include/) 函数调用它：

`{{ partial "opengraph.html" . }}`

Hugo 包含一个用于 [Open Graph 协议](https://ogp.me/)的内置模板。这些元数据会在页面被分享到主流社交媒体和消息平台时，把你的页面转换成丰富的对象。

要引入该内置模板：

```
{{ partial "opengraph.html" . }}
```

### 配置

Hugo 的 Open Graph 模板通过配置设置与各页面上的 [front matter](https://gohugo.io/content-management/front-matter/) 值混合配置。

hugo.yaml

```
params:
  description: Text about my cool site
  images:
  - site-feature-image.jpg
  social:
    facebook_app_id: '12345678'
taxonomies:
  series: series
title: My cool site
```

hugo.toml

```
title = 'My cool site'
[params]
  description = 'Text about my cool site'
  images = ['site-feature-image.jpg']
  [params.social]
    facebook_app_id = '12345678'
[taxonomies]
  series = 'series'
```

hugo.json

```
{
   "params": {
      "description": "Text about my cool site",
      "images": [
         "site-feature-image.jpg"
      ],
      "social": {
         "facebook_app_id": "12345678"
      }
   },
   "taxonomies": {
      "series": "series"
   },
   "title": "My cool site"
}
```

content/blog/my-post.md

```
---
audio: &tags
[]
date: 2024-03-08T08:18:11-08:00
description: Text about this post
images:
- post-cover.png
locale: en-US
series: &audio *audio
tags: &series *series
title: Post title
videos: &tags *tags
---
```

```
+++
audio = []
date = 2024-03-08T08:18:11-08:00
description = 'Text about this post'
images = ['post-cover.png']
locale = 'en-US'
series = []
tags = []
title = 'Post title'
videos = []
+++
```

```
{
   "audio": [],
   "date": "2024-03-08T08:18:11-08:00",
   "description": "Text about this post",
   "images": [
      "post-cover.png"
   ],
   "locale": "en-US",
   "series": [],
   "tags": [],
   "title": "Post title",
   "videos": []
}
```

### 元数据

Hugo 输出以下元数据：

`og:url`
:   页面永久链接。

`og:site_name`
:   站点标题，回退到站点配置的 `params.title` 值。

`og:title`
:   页面标题，回退到站点标题，再回退到站点配置的 `params.title` 值。

`og:description`
:   页面描述，回退到页面摘要，再回退到站点配置的 `params.description` 值。

`og:locale`
:   `locale` front matter 值，回退到站点语言的 `locale`；连字符会替换为下划线（如 `en-US` → `en_US`）。

`og:type`
:   对于页面值为 `article`，对于列表页和首页值为 `website`。

对于文章页面，Hugo 还输出：

`article:section`
:   页面的顶层章节。

`article:published_time`
:   页面的发布日期。

`article:modified_time`
:   页面的最后修改日期。

`article:tag`
:   前 6 个标签。

对于图片元数据，Hugo 最多输出 6 个 `og:image` 标签。

当设置了 `images` front matter 参数时，Hugo 会处理每个值。对于内部路径，它先搜索页面资源，再搜索全局资源，找到则使用资源永久链接，否则把路径转换为绝对 URL。外部 URL 按原样使用。

当未设置 `images` 时，Hugo 在页面资源中搜索名称匹配 `*feature*` 的资源，找不到则回退到 `*cover*` 或 `*thumbnail*`。如果仍未找到图片，Hugo 使用站点配置 `params.images` 数组中的第一项（如果存在），并按上述方式处理。

`audio` 和 `videos` 是 `[]string` 类型的 front matter 参数。Hugo 最多输出 6 个 `og:audio` 和 `og:video` 标签，把每个值传入 `absURL`，后者把相对路径转换为绝对 URL。与 `images` 不同，Hugo 不会为这些值搜索页面资源或全局资源。

`series` 分类法用于填充 `og:see_also` 元数据。Hugo 最多输出 7 个 `og:see_also` 标签，使用与当前页面同一系列中的前 7 个页面，不包括当前页面本身。

对于 Facebook 元数据，如果站点配置的 `params.social.facebook_app_id` 值已设置，Hugo 输出 `fb:app_id`。否则，如果站点配置的 `params.social.facebook_admin` 值已设置，Hugo 输出 `fb:admins`。

## 分页

要覆盖 Hugo 内置的分页模板，把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_partials/pagination.html)复制到 `layouts/_partials` 目录中同名文件里，然后在模板中用 [`partial`](https://gohugo.io/functions/partials/include/) 函数调用它：

`{{ partial "pagination.html" . }}`

Hugo 包含一个内置模板，用于渲染分页器之间的导航链接。要引入该内置模板：

```
{{ partial "pagination.html" . }}
```

内置分页模板有两种格式：`default` 和 `terse`。`terse` 格式的控件和页码槽更少，在样式化为水平列表时占用空间更少。详情参见[分页](https://gohugo.io/templates/pagination/)。

## Schema

要覆盖 Hugo 内置的 Schema 模板，把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_partials/schema.html)复制到 `layouts/_partials` 目录中同名文件里，然后在模板中用 [`partial`](https://gohugo.io/functions/partials/include/) 函数调用它：

`{{ partial "schema.html" . }}`

Hugo 包含一个内置模板，用于在你模板的 `head` 元素内渲染 [微数据](https://html.spec.whatwg.org/multipage/microdata.html#microdata) `meta` 元素。

要引入该内置模板：

```
{{ partial "schema.html" . }}
```

### 配置

Hugo 的 Schema 模板混合使用页面数据和各页面上的 [front matter](https://gohugo.io/content-management/front-matter/) 值。

hugo.yaml

```
params:
  description: Text about my cool site
title: My cool site
```

hugo.toml

```
title = 'My cool site'
[params]
  description = 'Text about my cool site'
```

hugo.json

```
{
   "params": {
      "description": "Text about my cool site"
   },
   "title": "My cool site"
}
```

content/blog/my-post.md

```
---
date: 2024-03-08T08:18:11-08:00
description: Text about this post
images:
- post-cover.png
keywords:
- ssg
- hugo
lastmod: 2024-03-09T12:00:00-08:00
title: Post title
---
```

```
+++
date = 2024-03-08T08:18:11-08:00
description = 'Text about this post'
images = ['post-cover.png']
keywords = ['ssg', 'hugo']
lastmod = 2024-03-09T12:00:00-08:00
title = 'Post title'
+++
```

```
{
   "date": "2024-03-08T08:18:11-08:00",
   "description": "Text about this post",
   "images": [
      "post-cover.png"
   ],
   "keywords": [
      "ssg",
      "hugo"
   ],
   "lastmod": "2024-03-09T12:00:00-08:00",
   "title": "Post title"
}
```

### 元数据

Hugo 输出以下微数据：

`name`
:   页面标题，回退到站点标题。

`description`
:   页面描述，回退到页面摘要，再回退到站点配置的 `params.description` 值。

`datePublished`
:   页面的发布日期。

`dateModified`
:   页面的最后修改日期。

`wordCount`
:   页面的字数。

对于图片元数据，Hugo 最多输出 6 个 `image` 标签。

当设置了 `images` front matter 参数时，Hugo 会处理每个值。对于内部路径，它先搜索页面资源，再搜索全局资源，找到则使用资源永久链接，否则把路径转换为绝对 URL。外部 URL 按原样使用。

当未设置 `images` 时，Hugo 在页面资源中搜索名称匹配 `*feature*` 的资源，找不到则回退到 `*cover*` 或 `*thumbnail*`。如果仍未找到图片，Hugo 使用站点配置 `params.images` 数组中的第一项（如果存在），并按上述方式处理。

对于关键词元数据，Hugo 使用以下优先顺序：

1. `keywords` 分类法术语的标题，如果 `keywords` 被定义为分类法
2. `keywords` front matter 值，如果 `keywords` 不是分类法
3. `tags` 分类法术语的标题
4. 所有分类法术语的标题

## X (Twitter) Cards

要覆盖 Hugo 内置的 Twitter Cards 模板，把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_partials/twitter_cards.html)复制到 `layouts/_partials` 目录中同名文件里，然后在模板中用 [`partial`](https://gohugo.io/functions/partials/include/) 函数调用它：

`{{ partial "twitter_cards.html" . }}`

Hugo 包含一个用于 [X (Twitter) Cards](https://developer.x.com/en/docs/twitter-for-websites/cards/overview/abouts-cards) 的内置模板，这是一种用于给链接到你站点的推文附加富媒体的元数据。

要引入该内置模板：

```
{{ partial "twitter_cards.html" . }}
```

### 配置

Hugo 的 X (Twitter) Card 模板通过配置设置与各页面上的 [front matter](https://gohugo.io/content-management/front-matter/) 值混合配置。

hugo.yaml

```
params:
  description: Text about my cool site
  images:
  - site-feature-image.jpg
  social:
    twitter: GoHugoIO
```

hugo.toml

```
[params]
  description = 'Text about my cool site'
  images = ['site-feature-image.jpg']
  [params.social]
    twitter = 'GoHugoIO'
```

hugo.json

```
{
   "params": {
      "description": "Text about my cool site",
      "images": [
         "site-feature-image.jpg"
      ],
      "social": {
         "twitter": "GoHugoIO"
      }
   }
}
```

content/blog/my-post.md

```
---
description: Text about this post
images:
- post-cover.png
title: Post title
---
```

```
+++
description = 'Text about this post'
images = ['post-cover.png']
title = 'Post title'
+++
```

```
{
   "description": "Text about this post",
   "images": [
      "post-cover.png"
   ],
   "title": "Post title"
}
```

### 元数据

如果找到图片，Hugo 把 `twitter:card` 设为 `summary_large_image`，并用找到的第一张图片输出 `twitter:image` 标签。如果没找到图片，Hugo 把 `twitter:card` 设为 `summary` 并省略图片标签。

当设置了 `images` front matter 参数时，Hugo 会处理每个值。对于内部路径，它先搜索页面资源，再搜索全局资源，找到则使用资源永久链接，否则把路径转换为绝对 URL。外部 URL 按原样使用。

当未设置 `images` 时，Hugo 在页面资源中搜索名称匹配 `*feature*` 的资源，找不到则回退到 `*cover*` 或 `*thumbnail*`。如果仍未找到图片，Hugo 使用站点配置 `params.images` 数组中的第一项（如果存在），并按上述方式处理。

Hugo 还输出以下元数据：

`twitter:title`
:   页面标题，回退到站点标题，再回退到站点配置的 `params.title` 值。

`twitter:description`
:   页面描述，回退到页面摘要，再回退到站点配置的 `params.description` 值。

`twitter:site`
:   站点配置的 `params.social.twitter` 值。如果尚未包含 `@` 前缀，会自动添加。例如，配置中 `twitter = 'GoHugoIO'` 时，Hugo 渲染为：

```
<meta name="twitter:site" content="@GoHugoIO"/>
```
