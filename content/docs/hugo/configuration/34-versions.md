---
title: "版本"
weight: 34
---

# 配置版本

配置版本（versions）。

[v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)

这是默认配置：

hugo.

yaml

toml

json

```
versions:
  v1.0.0:
    weight: 0
```

```
[versions]
  [versions.'v1.0.0']
    weight = 0
```

```
{
   "versions": {
      "v1.0.0": {
         "weight": 0
      }
   }
}
```

## 基础设置

配置以下基础设置：

hugo.

yaml

toml

json

```
defaultContentVersion: v1.0.0
defaultContentVersionInSubdir: false
```

```
defaultContentVersion = 'v1.0.0'
defaultContentVersionInSubdir = false
```

```
{
   "defaultContentVersion": "v1.0.0",
   "defaultContentVersionInSubdir": false
}
```

`defaultContentVersion`
:   （`string`）项目的[默认版本](https://gohugo.io/quick-reference/glossary/#default-version)。当定义了一个或多个版本时，此值必须匹配某个已定义的版本名称。

`defaultContentVersionInSubdir`
:   （`bool`）是否把默认内容版本发布到与 [`defaultContentVersion`](https://gohugo.io/configuration/versions/#defaultcontentversion) 匹配的子目录中。默认为 `false`。

## 版本设置

用以下设置定义 Hugo 如何排列版本。

`weight`
:   （`int`）版本[权重](https://gohugo.io/quick-reference/glossary/#weight)。当设置为非零值时，这是该版本的主要排序标准。

## 排序顺序

Hugo 先按权重升序排列版本，然后按其[语义化版本](https://semver.org/)降序排列。这会影响构建顺序和补集选择。

## 示例

以下配置演示如何定义多个具有特定权重的版本。

yaml

toml

json

```
versions:
  v1.0.0:
    weight: 20
  v2.0.0:
    weight: 10
```

```
[versions]
  [versions.'v1.0.0']
    weight = 20
  [versions.'v2.0.0']
    weight = 10
```

```
{
   "versions": {
      "v1.0.0": {
         "weight": 20
      },
      "v2.0.0": {
         "weight": 10
      }
   }
}
```
