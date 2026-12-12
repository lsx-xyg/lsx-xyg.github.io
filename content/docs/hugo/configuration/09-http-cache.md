---
title: "HTTP 缓存"
weight: 9
---

# 配置 HTTP 缓存

配置 HTTP 缓存。

此配置仅在使用 [`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/) 函数时相关。

## 分层缓存

Hugo 采用分层缓存系统。

动态缓存（Dynacache）
:   采用最近最少使用（LRU）淘汰策略的内存缓存。当发生变化、匹配[缓存清除](https://gohugo.io/configuration/build/#cache-busters)模式，或内存不足时，条目会从缓存中移除。

HTTP 缓存（HTTP Cache）
:   用于远程资源的 HTTP 缓存，遵循 [RFC 9111](https://datatracker.ietf.org/doc/html/rfc9111)。当资源包含适当的 HTTP 缓存头时，可获得最佳性能。HTTP 缓存利用文件缓存来存储和检索缓存的资源。

文件缓存（File cache）
:   参见[配置文件缓存](https://gohugo.io/configuration/caches/)。

HTTP 缓存涉及两个关键方面：确定缓存哪些内容（缓存过程本身），以及定义检查更新的频率（轮询策略）。

## HTTP 缓存

HTTP 缓存行为针对一组配置的资源定义。过期资源会从文件缓存中刷新，即使其配置的有效期（TTL）尚未到期。如果某个资源禁用了 HTTP 缓存，Hugo 会绕过缓存直接访问文件。

以下是 HTTP 缓存的默认配置：

hugo.

yaml

toml

json

```
HTTPCache:
  cache:
    for:
      excludes:
      - '**'
      includes: null
  polls:
  - disable: true
    for:
      excludes: null
      includes:
      - '**'
    high: 0s
    low: 0s
  respectCacheControlNoStoreInRequest: true
  respectCacheControlNoStoreInResponse: false
```

```
[HTTPCache]
  respectCacheControlNoStoreInRequest = true
  respectCacheControlNoStoreInResponse = false
  [HTTPCache.cache]
    [HTTPCache.cache.for]
      excludes = ['**']
  [[HTTPCache.polls]]
    disable = true
    high = '0s'
    low = '0s'
    [HTTPCache.polls.for]
      includes = ['**']
```

```
{
   "HTTPCache": {
      "cache": {
         "for": {
            "excludes": [
               "**"
            ],
            "includes": null
         }
      },
      "polls": [
         {
            "disable": true,
            "for": {
               "excludes": null,
               "includes": [
                  "**"
               ]
            },
            "high": "0s",
            "low": "0s"
         }
      ],
      "respectCacheControlNoStoreInRequest": true,
      "respectCacheControlNoStoreInResponse": false
   }
}
```

`respectCacheControlNoStoreInRequest`
:   [v0.151.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.151.0)
:   （`bool`）通过 [`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/) 函数获取远程资源时，是否遵守服务器 `Cache-Control` 请求头中的 `no-store` 指令。默认为 `true`。

`respectCacheControlNoStoreInResponse`
:   [v0.151.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.151.0)
:   （`bool`）通过 [`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/) 函数获取远程资源时，是否遵守服务器 `Cache-Control` 响应头中的 `no-store` 指令。默认为 `false`。

`cache.for.excludes`
:   （`[]string`）要从缓存中排除的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)切片。在默认配置中，HTTP 缓存排除所有文件。

`cache.for.includes`
:   （`[]string`）要缓存的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)切片。

`polls`
:   （`[]PollConfig`）轮询配置切片。

`polls.disable`
:   （`bool`）是否禁用此配置的轮询。默认为 `true`。

`polls.high`
:   （`string`）最大轮询间隔，以[时长](https://gohugo.io/quick-reference/glossary/#duration)表示。当资源被认为是稳定时使用。默认为 `0s`。

`polls.low`
:   （`string`）最小轮询间隔，以[时长](https://gohugo.io/quick-reference/glossary/#duration)表示。在最近发生变化后使用，并逐渐增加到 `polls.high`。默认为 `0s`。

`polls.for.excludes`
:   （`[]string`）此配置中要从轮询中排除的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)切片。

`polls.for.includes`
:   （`[]string`）此配置中要包含在轮询中的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)切片。

## HTTP 轮询

轮询用于监视模式（如 `hugo server`）以检测远程资源的变化。即使 HTTP 缓存被禁用，也可以启用轮询。检测到的变化会触发使用受影响资源的页面重建。可以对特定资源禁用轮询，通常是那些已知为静态的资源。

默认配置禁用一切：

hugo.

yaml

toml

json

```
HTTPCache:
  polls:
  - disable: true
    for:
      excludes: []
      includes:
      - '**'
    high: 0s
    low: 0s
```

```
[HTTPCache]
  [[HTTPCache.polls]]
    disable = true
    high = '0s'
    low = '0s'
    [HTTPCache.polls.for]
      excludes = []
      includes = ['**']
```

```
{
   "HTTPCache": {
      "polls": [
         {
            "disable": true,
            "for": {
               "excludes": [],
               "includes": [
                  "**"
               ]
            },
            "high": "0s",
            "low": "0s"
         }
      ]
   }
}
```

`polls`
:   （`[]PollConfig`）轮询配置切片。

`polls.disable`
:   （`bool`）是否禁用此配置的轮询。默认为 `true`。

`polls.high`
:   （`string`）最大轮询间隔，以[时长](https://gohugo.io/quick-reference/glossary/#duration)表示。当资源被认为是稳定时使用。默认为 `0s`。

`polls.low`
:   （`string`）最小轮询间隔，以[时长](https://gohugo.io/quick-reference/glossary/#duration)表示。在最近发生变化后使用，并逐渐增加到 `polls.high`。默认为 `0s`。

`polls.for.excludes`
:   （`[]string`）此配置中要从轮询中排除的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)列表。

`polls.for.includes`
:   （`[]string`）此配置中要包含在轮询中的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)列表。

## 行为

轮询和 HTTP 缓存的交互如下：

- 启用轮询时，重建仅由通过 `eTag` 变化（如果服务器未提供，Hugo 会生成 MD5 哈希）检测到的实际变化触发。
- 如果启用轮询但禁用 HTTP 缓存，则仅在文件缓存的 TTL 过期后才检查远程是否有变化（例如 `maxAge` 为 `10h` 而轮询间隔为 `1s` 是低效的）。
- 如果同时启用轮询和 HTTP 缓存，则即使在文件缓存的 TTL 过期前也会检查变化。缓存的 `eTag` 和 `last-modified` 值分别在 `if-none-match` 和 `if-modified-since` 头中发送，HTTP [304](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304) 时返回缓存的响应。

## 示例

考虑一个渲染通过 [`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/) 函数获取的远程数据的站点。在默认配置下，Hugo 对每个远程资源都绕过 HTTP 缓存，且轮询被禁用。因此，在运行 `hugo server` 时，你直到重启服务器才会检测到远程数据的变化。

以下配置为远程 JSON 资源启用 HTTP 缓存，并在监视时轮询其变化。Hugo 在最近变化后最快每 10 秒检查一次，然后在资源稳定后逐渐退避到每 5 分钟一次：

hugo.

yaml

toml

json

```
HTTPCache:
  cache:
    for:
      excludes: &excludes
      []
      includes:
      - '**.json'
  polls:
  - disable: false
    for:
      excludes: &excludes *excludes
      includes:
      - '**.json'
    high: 5m
    low: 10s
```

```
[HTTPCache]
  [HTTPCache.cache]
    [HTTPCache.cache.for]
      excludes = []
      includes = ['**.json']
  [[HTTPCache.polls]]
    disable = false
    high = '5m'
    low = '10s'
    [HTTPCache.polls.for]
      excludes = []
      includes = ['**.json']
```

```
{
   "HTTPCache": {
      "cache": {
         "for": {
            "excludes": [],
            "includes": [
               "**.json"
            ]
         }
      },
      "polls": [
         {
            "disable": false,
            "for": {
               "excludes": [],
               "includes": [
                  "**.json"
               ]
            },
            "high": "5m",
            "low": "10s"
         }
      ]
   }
}
```

glob 模式与完整的远程 URL 匹配，使用 `/` 作为路径分隔符。使用此配置，Hugo 会：

- 在[文件缓存](https://gohugo.io/configuration/caches/)中缓存远程 JSON 资源的响应，遵守服务器返回的 `ETag` 和 `Last-Modified` 头。
- 在监视时检测这些资源的变化，触发依赖它们的每个页面的重建。
