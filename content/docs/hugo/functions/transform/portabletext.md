---
title: "transform.PortableText"
weight: 10
---

# transform.PortableText

返回转换为 Markdown 的给定 Portable Text。

语法
:   transform.PortableText MAP

返回值
:   string

## 用法

`transform.PortableText` 函数返回转换为 Markdown 的给定 Portable Text。[Portable Text](https://www.portabletext.org/) 是一种以 JSON 结构表示富文本内容的格式，常用于 [Sanity](https://www.sanity.io/) CMS。本函数通常在[内容适配器](https://gohugo.io/content-management/content-adapters/)中使用，用于从 Sanity 数据创建页面。

本函数支持以下 Portable Text 类型：

- `block` 与 `span`
- `image`：函数会链接到 `asset.url`，把 `asset.altText` 作为图片替代文本、`asset.title` 作为标题。图片处理较为基础；如需更多控制，请在[图像渲染钩子](https://gohugo.io/render-hooks/images/)中处理图片。
- `code`：函数把代码渲染为围栏代码块，并把文件名作为 Markdown 属性传入。参见 [code-input](https://www.sanity.io/plugins/code-input) 插件。

由于 Hugo 会先把 Portable Text 转换为 Markdown 再渲染，你可以通过[渲染钩子](https://gohugo.io/render-hooks/)控制链接、标题、图片和代码块的渲染方式。

## 示例

以下示例使用内容适配器从 Sanity 数据创建页面。

### 内容适配器

`content/_content.gotmpl`

```
{{ $projectID := "mysanityprojectid" }}
{{ $useCached := true }}
{{ $api := "api" }}
{{ if $useCached }}
  {{/* See https://www.sanity.io/docs/api-cdn */}}
  {{ $api = "apicdn" }}
{{ end }}
{{ $url := printf "https://%s.%s.sanity.io/v2021-06-07/data/query/production" $projectID $api }}

{{ $q := `*[_type == 'post']{
  title, publishedAt, summary, slug, body[]{
    ...,
    _type == "image" => {
      ...,
      asset->{
        _id,
        path,
        url,
        altText,
        title,
        description,
        metadata {
          dimensions {
            aspectRatio,
            width,
            height
          }
        }
      }
    }
  },
  }`
}}
{{ $body := dict "query" $q | jsonify }}
{{ $opts := dict "method" "post" "body" $body }}
{{ $r := resources.GetRemote $url $opts }}
{{ $m := $r | unmarshal }}
{{ $result := $m.result }}
{{ range $result }}
  {{ if not .slug }}
    {{ continue }}
  {{ end }}
  {{ $markdown := transform.PortableText .body }}
  {{ $content := dict
    "mediaType" "text/markdown"
    "value" $markdown
  }}
  {{ $params := dict
    "portabletext" (.body | jsonify (dict "indent" " "))
  }}
  {{ $page := dict
    "content" $content
    "kind" "page"
    "params" $params
    "path" .slug.current
    "title" .title
  }}
  {{ $.AddPage $page }}
{{ end }}
```
