---
title: "缓存"
weight: 4
---

# 配置文件缓存

配置文件缓存。

这是默认配置：

hugo.

yaml

toml

json

```
caches:
  assets:
    dir: :resourceDir/_gen
    maxAge: -1
  getresource:
    dir: :cacheDir/:project
    maxAge: -1
  images:
    dir: :resourceDir/_gen
    maxAge: -1
  misc:
    dir: :cacheDir/:project
    maxAge: -1
  modulegitinfo:
    dir: :cacheDir/modules
    maxAge: 24h
  modulequeries:
    dir: :cacheDir/modules
    maxAge: 24h
  modules:
    dir: :cacheDir/modules
    maxAge: -1
```

```
[caches]
  [caches.assets]
    dir = ':resourceDir/_gen'
    maxAge = -1
  [caches.getresource]
    dir = ':cacheDir/:project'
    maxAge = -1
  [caches.images]
    dir = ':resourceDir/_gen'
    maxAge = -1
  [caches.misc]
    dir = ':cacheDir/:project'
    maxAge = -1
  [caches.modulegitinfo]
    dir = ':cacheDir/modules'
    maxAge = '24h'
  [caches.modulequeries]
    dir = ':cacheDir/modules'
    maxAge = '24h'
  [caches.modules]
    dir = ':cacheDir/modules'
    maxAge = -1
```

```
{
   "caches": {
      "assets": {
         "dir": ":resourceDir/_gen",
         "maxAge": -1
      },
      "getresource": {
         "dir": ":cacheDir/:project",
         "maxAge": -1
      },
      "images": {
         "dir": ":resourceDir/_gen",
         "maxAge": -1
      },
      "misc": {
         "dir": ":cacheDir/:project",
         "maxAge": -1
      },
      "modulegitinfo": {
         "dir": ":cacheDir/modules",
         "maxAge": "24h"
      },
      "modulequeries": {
         "dir": ":cacheDir/modules",
         "maxAge": "24h"
      },
      "modules": {
         "dir": ":cacheDir/modules",
         "maxAge": -1
      }
   }
}
```

## 用途

Hugo 使用文件缓存把数据存储在磁盘上，避免在同一次构建中重复操作，并把数据从一次构建持久化到下一次构建。

`assets`
:   缓存处理后的 CSS 和 Sass 资源。

`getresource`
:   缓存通过 [`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/) 函数从远程 URL 获取的文件。

`images`
:   缓存处理后的图片。

`misc`
:   缓存杂项数据，例如 [`transform.ToMath`](https://gohugo.io/functions/transform/tomath/) 函数的结果。

`modulegitinfo`
:   缓存模块的 Git 信息。

`modulequeries`
:   缓存模块解析查询的结果。

`modules`
:   缓存下载的模块。

## 键

`dir`
:   （`string`）Hugo 存储缓存文件的绝对文件系统路径。你可以用 `:cacheDir` 或 `:resourceDir` [标记](https://gohugo.io/configuration/caches/#tokens)作为路径开头，把缓存锚定到特定的系统或项目位置。

`maxAge`
:   （`string`）缓存条目在被清除之前保持有效的时间，以[时长](https://gohugo.io/quick-reference/glossary/#duration)表示。值为 `0` 会禁用该键的缓存，值为 `-1` 表示缓存条目永不过期。默认为 `-1`。

## 标记

`:cacheDir`
:   （`string`）指定的缓存目录。参见[详情](https://gohugo.io/configuration/all/#cachedir)。

`:project`
:   （`string`）当前 Hugo 项目的基本目录名。这确保每个项目都有独立的文件缓存，防止 `hugo build --gc` 命令影响同一台机器上的其他项目。

`:resourceDir`
:   （`string`）用于缓存[资源管线](https://gohugo.io/quick-reference/glossary/#asset-pipeline)输出的指定目录。参见[详情](https://gohugo.io/configuration/all/#resourcedir)。

## 垃圾回收

当你修改站点或更改配置时，以前构建留下的缓存文件可能仍停留在磁盘上，占用不必要的空间。用 `hugo build --gc` 命令从文件缓存中移除这些过期或未使用的条目。
