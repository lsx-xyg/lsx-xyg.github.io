---
title: "hugo.Sites"
weight: 15
---

# hugo.Sites

返回包含所有维度全部站点的集合。

语法
:   hugo.Sites

返回值
:   page.Sites

## 用法

`hugo.Sites` 函数返回包含全部[维度](https://gohugo.io/quick-reference/glossary/#dimension)的所有站点的集合。

返回的集合按层级排序：后一个维度作为前一个维度的次级排序依据。

1. [语言](https://gohugo.io/quick-reference/glossary/#language)按[权重](https://gohugo.io/quick-reference/glossary/#weight)升序排序，权重相同或未定义时按字典序。
2. [版本](https://gohugo.io/quick-reference/glossary/#version)接着按权重升序排序，出现并列时 Hugo 默认按下语义版本降序处理。
3. [角色](https://gohugo.io/quick-reference/glossary/#role)最后按权重升序排序，仍并列时以字典序作为最终依据。

对返回的集合使用 `Default` 方法可取得[默认站点](https://gohugo.io/quick-reference/glossary/#default-site)。默认站点是采用[默认语言](https://gohugo.io/quick-reference/glossary/#default-language)、[默认版本](https://gohugo.io/quick-reference/glossary/#default-version)和[默认角色](https://gohugo.io/quick-reference/glossary/#default-role)的站点，与它在集合中的位置无关。

## 示例

以下示例使用这份项目配置：

```
defaultContentLanguage: en
defaultContentLanguageInSubdir: true
defaultContentVersionInSubdir: true
languages:
  de:
    contentDir: content/de
    direction: ltr
    label: Deutsch
    locale: de-DE
    title: Projekt Dokumentation
    weight: 1
  en:
    contentDir: content/en
    direction: ltr
    label: English
    locale: en-US
    title: Project Documentation
    weight: 2
versions:
  v1.0.0: {}
  v2.0.0: {}
  v3.0.0: {}
```

```
defaultContentLanguage = 'en'
defaultContentLanguageInSubdir = true
defaultContentVersionInSubdir = true
[languages]
  [languages.de]
    contentDir = 'content/de'
    direction = 'ltr'
    label = 'Deutsch'
    locale = 'de-DE'
    title = 'Projekt Dokumentation'
    weight = 1
  [languages.en]
    contentDir = 'content/en'
    direction = 'ltr'
    label = 'English'
    locale = 'en-US'
    title = 'Project Documentation'
    weight = 2
[versions]
  [versions.'v1.0.0']
  [versions.'v2.0.0']
  [versions.'v3.0.0']
```

```
{
   "defaultContentLanguage": "en",
   "defaultContentLanguageInSubdir": true,
   "defaultContentVersionInSubdir": true,
   "languages": {
      "de": {
         "contentDir": "content/de",
         "direction": "ltr",
         "label": "Deutsch",
         "locale": "de-DE",
         "title": "Projekt Dokumentation",
         "weight": 1
      },
      "en": {
         "contentDir": "content/en",
         "direction": "ltr",
         "label": "English",
         "locale": "en-US",
         "title": "Project Documentation",
         "weight": 2
      }
   },
   "versions": {
      "v1.0.0": {},
      "v2.0.0": {},
      "v3.0.0": {}
   }
}
```

渲染指向各站点首页的链接列表：

```
<ul>
  {{ range hugo.Sites }}
    <li><a href="{{ .Home.RelPermalink }}">{{ .Title }} {{ .Version.Name }}</a></li>
  {{ end }}
</ul>
```

渲染输出：

```
<ul>
  <li><a href="/v3.0.0/de/">Projekt Dokumentation v3.0.0</a></li>
  <li><a href="/v2.0.0/de/">Projekt Dokumentation v2.0.0</a></li>
  <li><a href="/v1.0.0/de/">Projekt Dokumentation v1.0.0</a></li>
  <li><a href="/v3.0.0/en/">Project Documentation v3.0.0</a></li>
  <li><a href="/v2.0.0/en/">Project Documentation v2.0.0</a></li>
  <li><a href="/v1.0.0/en/">Project Documentation v1.0.0</a></li>
</ul>
```

渲染指向默认站点首页的链接：

```
{{ with hugo.Sites.Default }}
  <a href="{{ .Home.RelPermalink }}">{{ .Title }}</a>
{{ end }}
```

这里渲染的是英语 v3.0.0 站点的首页链接。德语站点的语言权重更低，因此在集合中排在前面，但英语是由 [`defaultContentLanguage`](https://gohugo.io/configuration/all/#defaultcontentlanguage) 设定的默认语言。
