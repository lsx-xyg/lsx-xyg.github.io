---
title: "Data"
---

# Data

返回 `resources.GetRemote`、`css.Build` 与 `js.Build` 所生成资源的补充信息。

语法
:   RESOURCE.Data

返回值
:   map

`Data` 方法返回由 [`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/)、[`css.Build`](https://gohugo.io/functions/css/build/) 和 [`js.Build`](https://gohugo.io/functions/js/build/) 函数生成的资源的补充信息。

## 示例

```
{{ $url := "https://example.org/images/a.jpg" }}
{{ $opts := dict "responseHeaders" (slice "Server") }}
{{ with try (resources.GetRemote $url) }}
  {{ with .Err }}
    {{ errorf "%s" . }}
  {{ else with .Value }}
    {{ with .Data }}
      {{ .ContentLength }} → 42764
      {{ .ContentType }} → image/jpeg
      {{ .Headers }} → map[Server:[Netlify]]
      {{ .Status }} → 200 OK
      {{ .StatusCode }} → 200
      {{ .TransferEncoding }} → []
    {{ end }}
  {{ else }}
    {{ errorf "Unable to get remote resource %q" $url }}
  {{ end }}
{{ end }}
```

## 方法

在 `Data` 对象上使用这些方法。除非另有说明，这些方法适用于 `resources.GetRemote` 函数返回的资源。

`Artifacts`
:   [v0.165.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.165.0)
:   (`slice`) 适用于 `css.Build` 和 `js.Build` 函数返回的资源，是作为构建一部分发布的额外输出文件（如 source map 和 esbuild 的 `file` 加载器发出的文件）组成的切片。切片中每个元素提供 `MediaType`、`Permalink` 和 `RelPermalink` 方法。参见 [`css.Build`](https://gohugo.io/functions/css/build/#artifacts) 和 [`js.Build`](https://gohugo.io/functions/js/build/#artifacts) 文档的 Artifacts 小节。

`ContentLength`
:   (`int`) 内容长度，单位为字节。

`ContentType`
:   (`string`) 内容类型。

`Headers`
:   (`map[string][]string`) 一个响应头 map，与传给 `resources.GetRemote` 函数的 [`responseHeaders`](https://gohugo.io/functions/resources/getremote/#responseheaders) 选项中所请求的头相匹配。头名称匹配不区分大小写。大多数情况下每个头键有一个值。

`Status`
:   (`string`) HTTP 状态文本。

`StatusCode`
:   (`int`) HTTP 状态码。

`TransferEncoding`
:   (`string`) 传输编码。
