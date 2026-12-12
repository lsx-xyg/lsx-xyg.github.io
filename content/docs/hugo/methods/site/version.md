---
title: "Version"
---

# Version

返回给定站点的 `Version` 对象。

语法
:   SITE.Version

返回值
:   versions.Version

[v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)

## 概览

`Site` 对象上的 `Version` 方法返回给定站点的 `Version` 对象，它源自项目配置中的版本定义。

## 方法

在 `Version` 对象上使用这些方法。

`IsDefault`
:   (`bool`) 报告这是否为[默认版本](https://gohugo.io/quick-reference/glossary/#default-version)。

    ```
    {{ site.Version.IsDefault }} → true
    ```

`Name`
:   (`string`) 返回版本名称。这是项目配置中小写的键。

    ```
    {{ site.Version.Name }} → v1.0.0
    ```
