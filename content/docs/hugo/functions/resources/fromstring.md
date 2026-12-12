---
title: "resources.FromString"
weight: 6
---

# resources.FromString

返回由字符串创建的资源。

语法
:   resources.FromString TARGETPATH STRING

返回值
:   resource.Resource

## 用法

`resources.FromString` 函数返回由给定 `STRING` 创建的资源。`TARGETPATH` 是发布资源的路径，相对于[站点根目录](https://gohugo.io/quick-reference/glossary/#site-root)。Hugo 根据目标路径中的文件扩展名判断资源的[媒体类型](https://gohugo.io/quick-reference/glossary/#media-type)。

调用资源的 [`Publish`](https://gohugo.io/methods/resource/publish/)、[`Permalink`](https://gohugo.io/methods/resource/permalink/) 或 [`RelPermalink`](https://gohugo.io/methods/resource/relpermalink/) 方法，或把资源传给 [`resources.Publish`](https://gohugo.io/functions/resources/publish/) 函数时，Hugo 会把资源发布到目标路径。

Hugo 会以目标路径和内容为键在内存中缓存结果。若以相同目标路径和相同字符串再次调用本函数，会返回缓存中的资源。

如果字符串中包含模板动作，请把资源传给 [`resources.ExecuteAsTemplate`](https://gohugo.io/functions/resources/executeastemplate/) 函数来执行它们。

## 示例

下面的示例用项目配置中的值创建并发布一个 `security.txt` 文件：

`layouts/baseof.html`

```
{{ $content := printf "Contact: mailto:%s\n" site.Params.email }}
{{ with resources.FromString ".well-known/security.txt" $content }}
  {{ .Publish }}
{{ end }}
```

在流水线中用 `resources.Publish` 函数发布，并把返回的资源赋给变量，以免模板输出它的 URL：

`layouts/baseof.html`

```
{{ $content := printf "Contact: mailto:%s\n" site.Params.email }}
{{ $r := resources.FromString ".well-known/security.txt" $content | resources.Publish }}
```

用 `resources.ExecuteAsTemplate` 函数执行字符串中的模板动作：

`layouts/baseof.html`

```
{{ $string := `Contact: mailto:{{ site.Params.email }}
Expires: {{ (now.AddDate 1 0 0).UTC.Format "2006-01-02T15:04:05Z" }}
` }}
{{ $r := resources.FromString "" $string }}
{{ $r = $r | resources.ExecuteAsTemplate ".well-known/security.txt" . }}
{{ $r.Publish }}
```
