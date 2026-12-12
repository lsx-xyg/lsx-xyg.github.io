---
title: "robots.txt 模板"
weight: 11
---

# robots.txt 模板

Hugo 可以像生成其它任何模板一样生成一个自定义的 robots.txt。

要从模板生成 robots.txt 文件，修改项目配置：

hugo.yaml

```
enableRobotsTXT: true
```

hugo.toml

```
enableRobotsTXT = true
```

hugo.json

```
{
   "enableRobotsTXT": true
}
```

默认情况下，Hugo 使用[内置模板](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/robots.txt)生成 robots.txt。

```
User-agent: *
```

遵守 Robots Exclusion Protocol（机器人排除协议）的搜索引擎会将其解释为允许抓取站点上的所有内容。

## 覆盖内置模板

要覆盖内置模板，在项目中或在[模块](https://gohugo.io/quick-reference/glossary/#module)中创建一个 `layouts/robots.txt` 文件。

在单主机的多语言项目中，Hugo 在 `public` 目录根部生成一个 robots.txt 文件。在[多主机](https://gohugo.io/configuration/languages/#multihost)项目中，Hugo 为每种语言生成一个 robots.txt 文件。要为某种语言使用不同的模板，可在文件名中包含语言键，如 `layouts/robots.de.txt`。

## 示例

layouts/robots.txt

```
User-agent: *
{{ range .Pages }}
Disallow: {{ .RelPermalink }}
{{ end }}
```

这个模板创建的 robots.txt 文件为站点上的每个页面包含一个 `Disallow` 指令。遵守 Robots Exclusion Protocol 的搜索引擎将不会抓取站点上的任何页面。

要不使用模板而创建 robots.txt 文件：

1. 在项目配置中把 `enableRobotsTXT` 设为 `false`。
2. 在 `static` 目录中创建一个 robots.txt 文件。

请记住，当你构建项目时，Hugo 会把 `static` 目录中的所有内容复制到 `public` 目录的根部。
