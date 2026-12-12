---
title: "隐私"
weight: 23
---

# 配置隐私

配置你的站点以帮助遵守地区性隐私法规。

## 责任

站点作者有责任确保遵守地区性隐私法规，包括但不限于：

- GDPR（《通用数据保护条例》）：适用于欧盟和欧洲经济区内的个人。
- CCPA（《加州消费者隐私法案》）：适用于加州居民。
- CPRA（《加州隐私权法案》）：在 CCPA 基础上扩展，提供更强的消费者隐私保护。
- Virginia Consumer Data Protection Act（CDPA，弗吉尼亚消费者数据保护法）：适用于收集、处理或销售弗吉尼亚居民个人数据的企业。

Hugo 的隐私设置可以协助合规性工作。

## 嵌入模板

Hugo 提供[嵌入模板](https://gohugo.io/quick-reference/glossary/#embedded-template)以简化项目和内容创建。其中一些模板会与外部服务交互。例如，`youtube` 短代码会连接 YouTube 的服务器以嵌入视频。

其中一些模板包含增强隐私的设置。

## 配置

这些设置会影响 Hugo 某些嵌入模板的行为。这些设置可能会也可能不会影响第三方模块提供的模板的行为。

以下是 Hugo 嵌入模板的默认隐私设置：

hugo.

yaml

toml

json

```
privacy:
  disqus:
    disable: false
  googleAnalytics:
    disable: false
    respectDoNotTrack: true
  instagram:
    disable: false
    simple: false
  vimeo:
    disable: false
    enableDNT: false
    simple: false
  x:
    disable: false
    enableDNT: false
    simple: false
  youTube:
    disable: false
    privacyEnhanced: false
```

```
[privacy]
  [privacy.disqus]
    disable = false
  [privacy.googleAnalytics]
    disable = false
    respectDoNotTrack = true
  [privacy.instagram]
    disable = false
    simple = false
  [privacy.vimeo]
    disable = false
    enableDNT = false
    simple = false
  [privacy.x]
    disable = false
    enableDNT = false
    simple = false
  [privacy.youTube]
    disable = false
    privacyEnhanced = false
```

```
{
   "privacy": {
      "disqus": {
         "disable": false
      },
      "googleAnalytics": {
         "disable": false,
         "respectDoNotTrack": true
      },
      "instagram": {
         "disable": false,
         "simple": false
      },
      "vimeo": {
         "disable": false,
         "enableDNT": false,
         "simple": false
      },
      "x": {
         "disable": false,
         "enableDNT": false,
         "simple": false
      },
      "youTube": {
         "disable": false,
         "privacyEnhanced": false
      }
   }
}
```

参见各模板的文档以了解其隐私设置的说明：

- [Disqus partial](https://gohugo.io/templates/embedded/#privacy-disqus)
- [Google Analytics partial](https://gohugo.io/templates/embedded/#privacy-google-analytics)
- [Instagram 短代码](https://gohugo.io/shortcodes/instagram/#usage)
- [Vimeo 短代码](https://gohugo.io/shortcodes/vimeo/#usage)
- [X 短代码](https://gohugo.io/shortcodes/x/#usage)
- [YouTube 短代码](https://gohugo.io/shortcodes/youtube/#usage)
