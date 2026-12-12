---
title: "BundleType"
---

# BundleType

返回给定页面的包类型；若该页面不是页面包，则返回空字符串。

语法
:   PAGE.BundleType

返回值
:   string

## 用法

`Page` 对象上的 `BundleType` 方法：如果页面是[branch bundle](https://gohugo.io/quick-reference/glossary/#branch-bundle) 返回 `branch`，如果是[leaf bundle](https://gohugo.io/quick-reference/glossary/#leaf-bundle) 返回 `leaf`，如果页面不是[页面包](https://gohugo.io/content-management/organization/#page-bundles) 则返回空字符串。

## 示例

考虑这个内容结构：

```
content/
├── films/
│   ├── film-1/
│   │   ├── a.jpg
│   │   └── index.md  <-- leaf bundle
│   ├── _index.md     <-- branch bundle
│   ├── b.jpg
│   ├── film-2.md
│   └── film-3.md
└── _index.md         <-- branch bundle
```

`BundleType` 方法返回以下值：

```
{{ with site.GetPage "/films" }}{{ .BundleType }}{{ end }} → branch
{{ with site.GetPage "/films/film-1" }}{{ .BundleType }}{{ end }} → leaf
{{ with site.GetPage "/films/film-2" }}{{ .BundleType }}{{ end }} → (empty string)
```
