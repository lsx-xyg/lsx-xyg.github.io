---
title: "角色"
weight: 25
---

# 配置角色

配置角色（roles）。

[v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)

这是默认配置：

hugo.

yaml

toml

json

```
roles:
  guest:
    weight: 0
```

```
[roles]
  [roles.guest]
    weight = 0
```

```
{
   "roles": {
      "guest": {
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
defaultContentRole: guest
defaultContentRoleInSubdir: false
```

```
defaultContentRole = 'guest'
defaultContentRoleInSubdir = false
```

```
{
   "defaultContentRole": "guest",
   "defaultContentRoleInSubdir": false
}
```

`defaultContentRole`
:   （`string`）项目的[默认角色](https://gohugo.io/quick-reference/glossary/#default-role)。当定义了一个或多个角色时，此值必须匹配某个已定义的角色名称。

`defaultContentRoleInSubdir`
:   （`bool`）是否把默认内容角色发布到与 [`defaultContentRole`](https://gohugo.io/configuration/roles/#defaultcontentrole) 匹配的子目录中。默认为 `false`。

## 角色设置

用以下设置定义 Hugo 如何排列角色。

`weight`
:   （`int`）角色[权重](https://gohugo.io/quick-reference/glossary/#weight)。当设置为非零值时，这是该角色的主要排序标准。

## 排序顺序

Hugo 先按权重升序排列角色，然后按字典序升序排列。这会影响构建顺序和补集选择。

## 示例

以下配置演示如何定义多个具有特定权重的角色。

yaml

toml

json

```
roles:
  guest:
    weight: 20
  member:
    weight: 10
```

```
[roles]
  [roles.guest]
    weight = 20
  [roles.member]
    weight = 10
```

```
{
   "roles": {
      "guest": {
         "weight": 20
      },
      "member": {
         "weight": 10
      }
   }
}
```
