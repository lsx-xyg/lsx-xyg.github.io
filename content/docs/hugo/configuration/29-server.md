---
title: "服务器"
weight: 29
---

# 配置服务器

配置开发服务器。

这些设置专用于 Hugo 的开发服务器，推荐的做法是为开发创建一个专用的[配置目录](https://gohugo.io/configuration/introduction/#configuration-directory)，在其中相应配置服务器。

```
project/
└── config/
    ├── _default/
    │   └── hugo.toml
    └── development/
        └── server.toml
```

## 默认设置

开发服务器默认把对不存在 URL 的请求重定向到 `/404.html`。详情参见下面的[404 错误](https://gohugo.io/configuration/server/#404-errors)一节。

hugo.

yaml

toml

json

```
server:
  headers: null
  redirects:
  - force: false
    from: /**
    fromHeaders: null
    fromRe: ''
    status: 404
    to: /404.html
```

```
[server]
  [[server.redirects]]
    force = false
    from = '/**'
    fromRe = ''
    status = 404
    to = '/404.html'
```

```
{
   "server": {
      "headers": null,
      "redirects": [
         {
            "force": false,
            "from": "/**",
            "fromHeaders": null,
            "fromRe": "",
            "status": 404,
            "to": "/404.html"
         }
      ]
   }
}
```

`force`
:   （`bool`）即使路径中已有内容，是否强制重定向。

`from`
:   （`string`）匹配请求 URL 的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。设置 `from`、`fromRe` 或两者都设置。

`fromHeaders`
:   [v0.144.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.144.0)
:   （`map[string]string`）从请求头名称到其值[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)的映射。请求 URL 和每个列出的头值都必须匹配规则。空映射接受任何请求头。

`fromRe`
:   [v0.144.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.144.0)
:   （`string`）用于匹配请求 URL 的[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)。如果你同时设置了 `from` 和 `fromRe`，URL 可以匹配任一模式。正则表达式的捕获组在 `to` 字段中以 `$1`、`$2` 等形式访问。

`status`
:   （`string`）用于重定向的 HTTP 状态码。状态码 200 会触发 URL 重写。

`to`
:   （`string`）把请求转发到的 URL。

## 响应头

在每个服务器响应中包含响应头，以方便测试，特别是对于[内容安全策略](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)等功能。

config/development/server.toml

yaml

toml

json

```
headers:
- for: /**
  values:
    Content-Security-Policy: script-src localhost:1313
    Referrer-Policy: strict-origin-when-cross-origin
    X-Content-Type-Options: nosniff
    X-Frame-Options: DENY
    X-XSS-Protection: 1; mode=block
```

```
[[headers]]
  for = '/**'
  [headers.values]
    Content-Security-Policy = 'script-src localhost:1313'
    Referrer-Policy = 'strict-origin-when-cross-origin'
    X-Content-Type-Options = 'nosniff'
    X-Frame-Options = 'DENY'
    X-XSS-Protection = '1; mode=block'
```

```
{
   "headers": [
      {
         "for": "/**",
         "values": {
            "Content-Security-Policy": "script-src localhost:1313",
            "Referrer-Policy": "strict-origin-when-cross-origin",
            "X-Content-Type-Options": "nosniff",
            "X-Frame-Options": "DENY",
            "X-XSS-Protection": "1; mode=block"
         }
      }
   ]
}
```

## 重定向

你可以定义简单的重定向规则。

config/development/server.toml

yaml

toml

json

```
redirects:
- force: false
  from: /myspa/**
  status: 200
  to: /myspa/
```

```
[[redirects]]
  force = false
  from = '/myspa/**'
  status = 200
  to = '/myspa/'
```

```
{
   "redirects": [
      {
         "force": false,
         "from": "/myspa/**",
         "status": 200,
         "to": "/myspa/"
      }
   ]
}
```

本例中的 `200` 状态码会触发 URL 重写，这通常是[单页应用](https://en.wikipedia.org/wiki/Single-page_application)所期望的行为。

## 404 错误

开发服务器默认把对不存在 URL 的请求重定向到 /404.html。

hugo.

yaml

toml

json

```
server:
  headers: null
  redirects:
  - force: false
    from: /**
    fromHeaders: null
    fromRe: ''
    status: 404
    to: /404.html
```

```
[server]
  [[server.redirects]]
    force = false
    from = '/**'
    fromRe = ''
    status = 404
    to = '/404.html'
```

```
{
   "server": {
      "headers": null,
      "redirects": [
         {
            "force": false,
            "from": "/**",
            "fromHeaders": null,
            "fromRe": "",
            "status": 404,
            "to": "/404.html"
         }
      ]
   }
}
```

如果你已经定义了其他重定向，必须显式添加 404 重定向。

config/development/server.toml

yaml

toml

json

```
redirects:
- force: false
  from: /**
  status: 404
  to: /404.html
```

```
[[redirects]]
  force = false
  from = '/**'
  status = 404
  to = '/404.html'
```

```
{
   "redirects": [
      {
         "force": false,
         "from": "/**",
         "status": 404,
         "to": "/404.html"
      }
   ]
}
```

对于多语言项目，确保默认语言的 404 重定向定义在最后：

config/development/server.toml

yaml

toml

json

```
defaultContentLanguage: en
defaultContentLanguageInSubdir: false
redirects:
- from: /fr/**
  status: 404
  to: /fr/404.html
- from: /**
  status: 404
  to: /404.html
```

```
defaultContentLanguage = 'en'
defaultContentLanguageInSubdir = false
[[redirects]]
  from = '/fr/**'
  status = 404
  to = '/fr/404.html'
[[redirects]]
  from = '/**'
  status = 404
  to = '/404.html'
```

```
{
   "defaultContentLanguage": "en",
   "defaultContentLanguageInSubdir": false,
   "redirects": [
      {
         "from": "/fr/**",
         "status": 404,
         "to": "/fr/404.html"
      },
      {
         "from": "/**",
         "status": 404,
         "to": "/404.html"
      }
   ]
}
```

当默认语言从子目录提供时：

config/development/server.toml

yaml

toml

json

```
defaultContentLanguage: en
defaultContentLanguageInSubdir: true
redirects:
- from: /fr/**
  status: 404
  to: /fr/404.html
- from: /**
  status: 404
  to: /en/404.html
```

```
defaultContentLanguage = 'en'
defaultContentLanguageInSubdir = true
[[redirects]]
  from = '/fr/**'
  status = 404
  to = '/fr/404.html'
[[redirects]]
  from = '/**'
  status = 404
  to = '/en/404.html'
```

```
{
   "defaultContentLanguage": "en",
   "defaultContentLanguageInSubdir": true,
   "redirects": [
      {
         "from": "/fr/**",
         "status": 404,
         "to": "/fr/404.html"
      },
      {
         "from": "/**",
         "status": 404,
         "to": "/en/404.html"
      }
   ]
}
```
