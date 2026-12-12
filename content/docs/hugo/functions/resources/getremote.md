---
title: "resources.GetRemote"
weight: 9
---

# resources.GetRemote

返回给定 URL 的远程资源，找不到时返回 nil。

语法
:   resources.GetRemote URL [OPTIONS]

返回值
:   resource.Resource

## 用法

`resources.GetRemote` 函数返回给定 `URL` 的[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)，找不到时返回 `nil`。传入 `OPTIONS` 映射可以设置请求方法、请求头、请求体、缓存键和超时时间，详见[选项](#选项)。

通过调用远程资源的 [`Permalink`](https://gohugo.io/methods/resource/permalink/)、[`RelPermalink`](https://gohugo.io/methods/resource/relpermalink/) 或 [`Publish`](https://gohugo.io/methods/resource/publish/) 方法，或把它传给 [`resources.Publish`](https://gohugo.io/functions/resources/publish/) 函数来发布时，Hugo 会把生成的文件放在 `public` 目录根部，文件名取自 URL 的最后一段。为保证缓存键唯一，Hugo 会在原文件名后追加一个哈希值。

返回资源上的 [`Data`](https://gohugo.io/methods/resource/data/) 方法可获取 HTTP 响应中的信息，例如状态码和内容长度。

以下各节分别说明错误处理、远程数据、缓存和安全。

### 错误处理

用 [`try`](https://gohugo.io/functions/go-template/try/) 语句捕获 HTTP 请求错误。若不处理错误，Hugo 会中止构建。

Hugo 不把状态码为 404 的 HTTP 响应当作错误。此时 `resources.GetRemote` 函数返回 `nil`。

### 远程数据

获取远程数据时，请用 [`transform.Unmarshal`](https://gohugo.io/functions/transform/unmarshal/) 函数对响应进行[解析](https://gohugo.io/quick-reference/glossary/#unmarshal)，参见[示例](#示例)。

配置不当的服务器可能返回错误的 [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) 响应头。例如服务器把 `Content-Type` 设为 `application/octet-stream` 而不是 `application/json`。此时把资源传给 `transform.Unmarshal` 函数时要设置 [`format`](https://gohugo.io/functions/transform/unmarshal/#format) 选项：

`{{ $data = . | transform.Unmarshal (dict "format" "json") }}`

### 缓存

Hugo 把远程资源缓存到磁盘上的 [`getresource`](https://gohugo.io/configuration/caches/#getresource) 文件缓存中。

默认情况下，Hugo 从 URL 和选项映射推导缓存键。要覆盖缓存键，请设置 [`key`](#key) 选项。可用这种方式控制 Hugo 获取远程资源的频率。

### 安全

为防止恶意内容，`resources.GetRemote` 函数会检查服务器响应，包括：

- 响应头中的 `Content-Type`
- 文件扩展名（如果有）
- 内容本身

如果 Hugo 无法把媒体类型解析为允许列表中的条目，函数会返回错误。例如尝试下载可执行文件时，Hugo 会返回这个错误：

```
ERROR error calling resources.GetRemote: failed to resolve media type...
```

允许列表包含常见媒体类型的条目，但 Hugo 可能无法解析某个你确知安全的文件的媒体类型。此时请在项目配置的 [`security.http.mediaTypes`](https://gohugo.io/configuration/security/#httpmediatypes) 设置中加入匹配该媒体类型的[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)。每个条目都是在允许列表上追加，而不是替换。例如：

`hugo.yaml`

```
security:
  http:
    mediaTypes:
    - '^application/vnd\.api\+json$'
```

`hugo.toml`

```
[security]
  [security.http]
    mediaTypes = ['^application/vnd\.api\+json$']
```

`hugo.json`

```
{
   "security": {
      "http": {
         "mediaTypes": [
            "^application/vnd\\.api\\+json$"
         ]
      }
   }
}
```

## 选项

`resources.GetRemote` 函数接受一个选项映射。

`body`
:   （`string`）要发送给服务器的数据。

`headers`
:   （`map[string][]string`）请求头键值对集合，用于提供关于请求的附加信息。

`key`
:   （`string`）缓存键。Hugo 默认从 URL 和选项映射推导该值。参见[缓存](#缓存)。

`method`
:   （`string`）对目标资源执行的操作，通常为 `GET`、`POST` 或 `HEAD`。默认 `GET`。默认情况下 Hugo 只允许 `GET` 和 `POST` 方法；若要使用其他方法，请把它加入项目配置的 [`security.http.methods`](https://gohugo.io/configuration/security/#httpmethods) 设置。

`responseHeaders`
:   [v0.143.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.143.0)
:   （`[]string`）要从服务器响应中提取的响应头，可通过资源的 [`Data.Headers`](https://gohugo.io/methods/resource/data/#headers) 方法访问。响应头名称匹配不区分大小写。

`timeout`
:   [v0.157.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.157.0)
:   （`string`）请求未完成时 Hugo 取消请求的[时长](https://gohugo.io/quick-reference/glossary/#duration)。若不设置该选项，Hugo 会在 2 分钟后取消请求；如果 [`timeout`](https://gohugo.io/configuration/all/#timeout) 设置的值加 30 秒更长，则按后者处理。

## 示例

下面的示例获取一张图片，用 `try` 语句处理错误，并渲染 `img` 元素：

```
{{ $url := "https://example.org/images/a.jpg" }}
{{ with try (resources.GetRemote $url) }}
  {{ with .Err }}
    {{ errorf "%s" . }}
  {{ else with .Value }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ else }}
    {{ errorf "Unable to get remote resource %q" $url }}
  {{ end }}
{{ end }}
```

把错误记录为警告而不是错误：

```
{{ $url := "https://example.org/images/a.jpg" }}
{{ with try (resources.GetRemote $url) }}
  {{ with .Err }}
    {{ warnf "%s" . }}
  {{ else with .Value }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ else }}
    {{ warnf "Unable to get remote resource %q" $url }}
  {{ end }}
{{ end }}
```

解析远程数据：

```
{{ $data := dict }}
{{ $url := "https://example.org/books.json" }}
{{ with try (resources.GetRemote $url) }}
  {{ with .Err }}
    {{ errorf "%s" . }}
  {{ else with .Value }}
    {{ $data = . | transform.Unmarshal }}
  {{ else }}
    {{ errorf "Unable to get remote resource %q" $url }}
  {{ end }}
{{ end }}
```

为简洁起见不处理错误，只添加一个请求头：

```
{{ $url := "https://example.org/api" }}
{{ $opts := dict
  "headers" (dict "Authorization" "Bearer abcd")
}}
{{ $resource := resources.GetRemote $url $opts }}
```

为同一个请求头键指定多个值：

```
{{ $url := "https://example.org/api" }}
{{ $opts := dict
  "headers" (dict "X-List" (slice "a" "b" "c"))
}}
{{ $resource := resources.GetRemote $url $opts }}
```

提交数据：

```
{{ $url := "https://example.org/api" }}
{{ $opts := dict
  "method" "post"
  "body" `{"complete": true}`
  "headers" (dict "Content-Type" "application/json")
}}
{{ $resource := resources.GetRemote $url $opts }}
```

覆盖默认缓存键，让 Hugo 每天重新获取一次资源：

```
{{ $url := "https://example.org/images/a.jpg" }}
{{ $opts := dict
  "key" (print $url (now.Format "2006-01-02"))
}}
{{ $resource := resources.GetRemote $url $opts }}
```

从服务器响应中提取指定的响应头：

```
{{ $url := "https://example.org/images/a.jpg" }}
{{ $opts := dict
  "method" "HEAD"
  "responseHeaders" (slice "X-Frame-Options" "Server")
}}
{{ $resource := resources.GetRemote $url $opts }}
```

设置超时，避免慢速服务器拖住构建：

```
{{ $url := "https://example.org/feed.rss" }}
{{ $opts := dict "timeout" "10s" }}
{{ $resource := resources.GetRemote $url $opts }}
```
