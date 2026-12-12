---
title: "Config"
---

# Config

返回项目配置的一个子集。

语法
:   SITE.Config

返回值
:   page.SiteConfig

`Site` 对象上的 `Config` 方法提供对项目配置子集的访问，具体是 `services` 和 `privacy` 键。

## 服务

参见[配置服务](https://gohugo.io/configuration/services/)。

例如，要使用 Hugo 内置的 Google Analytics 模板，你必须添加一个 [Google 标签 ID](https://support.google.com/tagmanager/answer/12326985?hl=en)：

hugo.

yaml

toml

json

```
services:
  googleAnalytics:
    id: G-XXXXXXXXX
```

```
[services]
  [services.googleAnalytics]
    id = 'G-XXXXXXXXX'
```

```
{
   "services": {
      "googleAnalytics": {
         "id": "G-XXXXXXXXX"
      }
   }
}
```

在模板中访问此值：

```
{{ site.Config.Services.GoogleAnalytics.ID }} → G-XXXXXXXXX
```

你必须按上面所示将每个标识符首字母大写。

## 隐私

参见[配置隐私](https://gohugo.io/configuration/privacy/)。

例如，禁用内置的 `youtube` 短代码：

hugo.

yaml

toml

json

```
privacy:
  youtube:
    disable: true
```

```
[privacy]
  [privacy.youtube]
    disable = true
```

```
{
   "privacy": {
      "youtube": {
         "disable": true
      }
   }
}
```

在模板中访问此值：

```
{{ site.Config.Privacy.YouTube.Disable }} → true
```

你必须按上面所示将每个标识符首字母大写。
