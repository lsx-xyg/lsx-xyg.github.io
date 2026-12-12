---
title: "hugo.IsExtended"
weight: 10
---

# hugo.IsExtended

报告 Hugo 二进制是否为 extended 版。始终返回 true。

**已于 [v0.171.0](https://github.com/gohugoio/hugo/releases/tag/v0.171.0) 废弃**

extended 与 extended/deploy 版本已不再提供，也不再需要。

这两个版本曾提供 WebP 图像编码和内置的 LibSass 转译器。现在标准版与 deploy 版都支持 WebP 图像编码，Hugo 也改用 [Dart Sass](https://gohugo.io/functions/css/sass/#dart-sass) 把 Sass 转译为 CSS。此前使用 extended 版的，改用标准版即可；此前使用 extended/deploy 版的，改用 deploy 版。

自 v0.171.0 起，`hugo.IsExtended` 函数始终返回 `true`。

语法
:   hugo.IsExtended

返回值
:   bool
