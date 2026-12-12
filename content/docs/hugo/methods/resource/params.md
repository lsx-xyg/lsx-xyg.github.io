---
title: "Params"
---

# Params

返回 front matter 中定义的资源参数映射。

语法
:   RESOURCE.Params

返回值
:   map

把 `Params` 方法与[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)一起使用。它不适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)或[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

使用这个内容结构：

```
content/
├── posts/
│   ├── cats/
│   │   ├── images/
│   │   │   └── a.jpg
│   │   └── index.md
│   └── _index.md
└── _index.md
```

以及这份 front matter：

content/posts/cats.md

yaml

toml

json

```
---
resources:
- params:
    alt: Photograph of black cat
    temperament: vicious
  src: images/a.jpg
  title: Felix the cat
title: Cats
---
```

```
+++
title = 'Cats'
[[resources]]
  src = 'images/a.jpg'
  title = 'Felix the cat'
  [resources.params]
    alt = 'Photograph of black cat'
    temperament = 'vicious'
+++
```

```
{
   "resources": [
      {
         "params": {
            "alt": "Photograph of black cat",
            "temperament": "vicious"
         },
         "src": "images/a.jpg",
         "title": "Felix the cat"
      }
   ],
   "title": "Cats"
}
```

以及这个模板：

```
{{ with .Resources.Get "images/a.jpg" }}
  <figure>
    <img alt="{{ .Params.alt }}" src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}">
    <figcaption>{{ .Title }} is {{ .Params.temperament }}</figcaption>
  </figure>
{{ end }}
```

Hugo 渲染结果：

```
<figure>
  <img alt="Photograph of black cat" src="https://gohugo.io/posts/post-1/images/a.jpg" width="600" height="400">
  <figcaption>Felix the cat is vicious</figcaption>
</figure>
```

更多信息参见[页面资源](https://gohugo.io/content-management/page-resources/)一节。
