---
title: "Role"
---

# Role

返回给定站点的 `Role` 对象。

语法
:   SITE.Role

返回值
:   roles.Role

[v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)

## 概览

`Site` 对象上的 `Role` 方法返回给定站点的 `Role` 对象，它源自项目配置中的角色定义。

## 方法

在 `Role` 对象上使用这些方法。

`IsDefault`
:   (`bool`) 报告这是否为[默认角色](https://gohugo.io/quick-reference/glossary/#default-role)。

    ```
    {{ site.Role.IsDefault }} → true
    ```

`Name`
:   (`string`) 返回角色名称。这是项目配置中小写的键。

    ```
    {{ site.Role.Name }} → guest
    ```
