---
title: "reflect.IsResource"
weight: 6
---

# reflect.IsResource

报告给定值是否为 Resource 对象。

[v0.154.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.154.0)

语法
:   reflect.IsResource INPUT

返回值
:   bool

## 用法

`reflect.IsResource` 函数报告给定值是否为 `Resource` 对象。对任何[资源](https://gohugo.io/quick-reference/glossary/#resource)（不论其[资源类型](https://gohugo.io/quick-reference/glossary/#resource-type)）以及任何 `Page` 对象，函数都返回 `true`。

## 示例

以下示例使用这个项目结构：

```
project/
├── assets/
│   ├── a.json
│   ├── b.avif
│   └── c.jpg
└── content/
    └── example/
        ├── index.md
        ├── d.json
        ├── e.avif
        └── f.jpg
```

全局资源：

`layouts/page.html`

```
{{ with resources.Get "a.json" }}
  {{ reflect.IsResource . }} → true
{{ end }}

{{ with resources.Get "b.avif" }}
  {{ reflect.IsResource . }} → true
{{ end }}

{{ with resources.Get "c.jpg" }}
  {{ reflect.IsResource . }} → true
{{ end }}
```

页面资源：

`layouts/page.html`

```
{{ with .Resources.Get "d.json" }}
  {{ reflect.IsResource . }} → true
{{ end }}

{{ with .Resources.Get "e.avif" }}
  {{ reflect.IsResource . }} → true
{{ end }}

{{ with .Resources.Get "f.jpg" }}
  {{ reflect.IsResource . }} → true
{{ end }}
```

页面：

`layouts/page.html`

```
{{ with site.GetPage "/example" }}
  {{ reflect.IsResource . }} → true
{{ end }}
```
