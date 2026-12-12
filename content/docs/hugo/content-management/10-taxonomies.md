---
title: "分类法"
weight: 10
---

# 分类法

Hugo 支持用户定义的分类法。

## 什么是分类法？

Hugo 支持用户定义的内容分组，称为**分类法**（taxonomies）。分类法是对内容之间逻辑关系的一种分类。

Taxonomy（分类法）
:   可用于对内容进行分类的类别。

Term（术语）
:   分类法中的一个键。

Value（值）
:   分配给某个术语的一条内容。

## 分类法示例

假设你要制作一个关于电影的网站。你可能希望包含以下分类法：

- 演员（Actors）
- 导演（Directors）
- 制片厂（Studios）
- 类型（Genre）
- 年份（Year）
- 奖项（Awards）

然后，在每部电影中，你为每个分类法指定术语（即在每个电影内容文件的 front matter 中）。根据这些术语，Hugo 会自动为每个演员、导演、制片厂、类型、年份和奖项创建页面，每个页面列出所有匹配该特定演员、导演、制片厂、类型、年份和奖项的电影。

### 电影分类法的组织

继续以电影网站为例，下面从分类法的角度展示内容关系：

```
Actor                    <- 分类法
    Bruce Willis         <- 术语
        The Sixth Sense  <- 值
        Unbreakable      <- 值
        Moonrise Kingdom <- 值
    Samuel L. Jackson    <- 术语
        Unbreakable      <- 值
        The Avengers     <- 值
        xXx              <- 值
```

从内容的角度看，关系会呈现得不同，尽管使用的数据和标签相同：

```
Unbreakable                 <- 值
    Actors                  <- 分类法
        Bruce Willis        <- 术语
        Samuel L. Jackson   <- 术语
    Director                <- 分类法
        M. Night Shyamalan  <- 术语
    ...
Moonrise Kingdom            <- 值
    Actors                  <- 分类法
        Bruce Willis        <- 术语
        Bill Murray         <- 术语
    Director                <- 分类法
        Wes Anderson        <- 术语
    ...
```

### 在 front matter 中分配术语

继续上面的例子，在每部电影的 front matter 中为其分配术语。用每个分类法的复数名称作为字段名，并把术语赋值为数组，即使某部电影对给定分类法只有一个术语：

content/movies/unbreakable.md

yaml

toml

json

```
---
actors:
- Bruce Willis
- Samuel L. Jackson
directors:
- M. Night Shyamalan
title: Unbreakable
---
```

```
+++
actors = ['Bruce Willis', 'Samuel L. Jackson']
directors = ['M. Night Shyamalan']
title = 'Unbreakable'
+++
```

```
{
   "actors": [
      "Bruce Willis",
      "Samuel L. Jackson"
   ],
   "directors": [
      "M. Night Shyamalan"
   ],
   "title": "Unbreakable"
}
```

每个术语都是一个字符串，分类法是术语的扁平列表，而不是嵌套数据结构。要把额外数据与某个术语关联，可为该术语创建一个页面，如[元数据](https://gohugo.io/content-management/taxonomies/#metadata)中所述。

### 默认目标位置

当使用分类法时，Hugo 会自动创建一个列出所有分类法术语的页面，以及每个术语的独立页面（列出与该术语关联的内容）。例如，在配置中声明并在内容 front matter 中使用的 `categories` 分类法将创建以下页面：

- `example.org/categories/` 上的一个页面，列出该分类法中的所有术语
- 每个术语的独立分类法列表页面（如 `/categories/development/`），显示所有在任何内容文件的 front matter 中标记为属于该分类法的页面

## 配置

参见[配置分类法](https://gohugo.io/configuration/taxonomies/)。

## 给内容分配术语

要给页面分配一个或多个术语，用分类法的复数名称创建一个 front matter 字段，然后把术语添加到相应的数组中。例如：

content/example.md

yaml

toml

json

```
---
categories:
- Category A
- Category B
tags:
- Tag A
- Tag B
title: Example
---
```

```
+++
categories = ['Category A', 'Category B']
tags = ['Tag A', 'Tag B']
title = 'Example'
+++
```

```
{
   "categories": [
      "Category A",
      "Category B"
   ],
   "tags": [
      "Tag A",
      "Tag B"
   ],
   "title": "Example"
}
```

## 术语名称

Hugo 根据术语创建每个术语页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)，把术语转换为小写，并把每个空格替换为连字符。具有相同逻辑路径的术语就是同一个术语。例如，`Tag A`、`tag a` 和 `tag-a` 是同一个术语，Hugo 把它的页面发布到 `/tags/tag-a/`。

当你的内容用不同的大小写、空格或连字符分配同一个术语时，例如一个页面用 `Tag A`，另一个用 `tag-a`，Hugo 会从其中一个创建术语页面标题，且选择可能在两次构建之间变化。要获得一致的标题，请在所有地方用相同的方式书写术语，或在[术语页面](https://gohugo.io/content-management/taxonomies/#metadata)的 front matter 中设置 `title`。

Hugo 随后从逻辑路径中移除大多数标点符号，以创建 [URL 路径](https://gohugo.io/content-management/organization/#url-paths)。因此，两个不同的术语可能有相同的 URL 路径。例如，`a,b` 和 `a:b` 是不同的术语，但 Hugo 把两个术语页面都发布到 `/tags/ab/`，一个会覆盖另一个。构建项目时使用 `--printPathWarnings` 标志来检测这些冲突。

为防止冲突，并能在任何操作系统上为任何术语创建术语页面，请限制每个术语只使用字母、数字、空格以及这些字符：`_`、`-`、`#`、`+`、`.`、`@`、`~`

Hugo 把空格和连字符视为同一个字符。例如，`web dev` 和 `web-dev` 是同一个术语。

要用其它字符显示某个术语，可在其术语页面的 front matter 中设置 `title`。

创建术语页面时，用术语的逻辑路径命名其目录，包括任何带重音的字符。例如，要为术语 `Música` 创建页面，应创建 `content/tags/música/_index.md`。

在多语言项目中，为每种语言分配相同的术语，然后为每种语言创建一个术语页面，以翻译其标题并用 [`slug`](https://gohugo.io/content-management/urls/#slug) 字段本地化其 URL。例如，在英语和葡萄牙语内容中都分配术语 `music`，然后创建这个术语页面：

content/tags/music/\_index.pt.md

yaml

toml

json

```
---
slug: música
title: Música
---
```

```
+++
slug = 'música'
title = 'Música'
+++
```

```
{
   "slug": "música",
   "title": "Música"
}
```

Hugo 把葡萄牙语术语页面发布到 `/pt/tags/música/`，并把它作为译文链接到英语术语页面。

要验证每个分类法中的术语，可创建一个 partial 模板，当术语包含上述列表之外的字符时抛出错误：

layouts/\_partials/validate-terms.html

```
{{ if .IsHome }}
  {{ range $taxonomy, $terms := site.Taxonomies }}
    {{ range $term, $_ := $terms }}
      {{ if findRE `[^\pL\pN\s_\-#+.@~]` $term }}
        {{ errorf "The %q taxonomy contains an invalid term: %q" $taxonomy $term }}
      {{ end }}
    {{ end }}
  {{ end }}
{{ end }}
```

然后从基础模板调用该 partial。Hugo 对每个站点运行一次。

layouts/baseof.html

```
{{ partial "validate-terms.html" . }}
```

## 分类法权重

*分类法权重*（taxonomic weight）在 front matter 中定义，对每种分类法唯一，是一个[*权重*](https://gohugo.io/quick-reference/glossary/#weight)，用于确定[*分类法对象*](https://gohugo.io/quick-reference/glossary/#taxonomy-object)中包含的页面集合的排序顺序。

使用名为 `[taxonomy_name]_weight` 的 front matter 键分配分类法权重。

content/courses/organic-chemistry.md

yaml

toml

json

```
---
tags:
- chemistry
- science
tags_weight: 1000
title: Organic Chemistry
weight: 10
---
```

```
+++
tags = ['chemistry', 'science']
tags_weight = 1000
title = 'Organic Chemistry'
weight = 10
+++
```

```
{
   "tags": [
      "chemistry",
      "science"
   ],
   "tags_weight": 1000,
   "title": "Organic Chemistry",
   "weight": 10
}
```

使用上面的 front matter，`organic-chemistry` 页面会在章节页和首页的列表中浮向顶部，而在 `chemistry` 和 `science` 术语页的列表中沉向底部。

## 元数据

通过在 `content` 目录中创建相应的 branch bundle，显示每个术语的元数据。

例如，创建一个 `authors` 分类法：

hugo.yaml

```
taxonomies:
  author: authors
```

hugo.toml

```
[taxonomies]
  author = 'authors'
```

hugo.json

```
{
   "taxonomies": {
      "author": "authors"
   }
}
```

然后为每个术语创建一个带[分支包](https://gohugo.io/quick-reference/glossary/#branch-bundle)的内容：

```
content/
└── authors/
    ├── jsmith/
    │   ├── _index.md
    │   └── portrait.jpg
    └── rjones/
        ├── _index.md
        └── portrait.jpg
```

然后为每个术语页面添加 front matter：

content/authors/jsmith/\_index.md

yaml

toml

json

```
---
affiliation: University of Chicago
title: John Smith
---
```

```
+++
affiliation = 'University of Chicago'
title = 'John Smith'
+++
```

```
{
   "affiliation": "University of Chicago",
   "title": "John Smith"
}
```

然后创建一个专门针对 `authors` 分类法的 *taxonomy* 模板：

layouts/authors/taxonomy.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}
  {{ range .Data.Terms.Alphabetical }}
    <h2><a href="{{ .Page.RelPermalink }}">{{ .Page.LinkTitle }}</a></h2>
    <p>Affiliation: {{ .Page.Params.Affiliation }}</p>
    {{ with .Page.Resources.Get "portrait.jpg" }}
      {{ with .Fill "100x100" }}
        <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="portrait">
      {{ end }}
    {{ end }}
  {{ end }}
{{ end }}
```

在上面的例子中，我们列出每位作者，包括他们的所属机构和肖像。

或者创建一个专门针对 `authors` 分类法的 *term* 模板：

layouts/authors/term.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  <p>Affiliation: {{ .Params.affiliation }}</p>
  {{ with .Resources.Get "portrait.jpg" }}
    {{ with .Fill "100x100" }}
      <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="portrait">
    {{ end }}
  {{ end }}
  {{ .Content }}
  {{ range .Pages }}
    <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
  {{ end }}
{{ end }}
```

在上面的例子中，我们显示作者及其所属机构和肖像，然后是关联内容的列表。
