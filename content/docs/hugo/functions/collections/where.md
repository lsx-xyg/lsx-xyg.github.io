---
title: "collections.Where"
weight: 27
---

# collections.Where

根据键、运算符和值过滤给定切片，返回新切片。

语法
:   collections.Where SLICE KEY [OPERATOR] VALUE

返回值
:   []any

别名
:   where

## 用法

`collections.Where` 函数根据键、运算符和值过滤给定切片，返回新切片。函数会移除不满足比较条件的元素。比较条件由 `KEY`、`OPERATOR` 和 `VALUE` 参数组成：

```
collections.Where SLICE KEY [OPERATOR] VALUE
                        --------------------
                        comparison condition
```

省略 `OPERATOR` 参数时，函数会测试是否相等。

## 参数

`SLICE`
:   （`[]any`）[页面集合](https://gohugo.io/quick-reference/glossary/#page-collection)或由[映射](https://gohugo.io/quick-reference/glossary/#map)组成的[切片](https://gohugo.io/quick-reference/glossary/#slice)。

`KEY`
:   （`string`）要与 `VALUE` 比较的页面值或映射值的键。对于页面集合，常用的比较键有 `Section`、`Type` 和 `Params`。要与页面 `Params` 映射中的成员比较，请按下面所示[链式](https://gohugo.io/quick-reference/glossary/#chain)连接子键：

```
{{ $result := collections.Where site.RegularPages "Params.foo" "bar" }}
```

    使用 `Params` 键比较自定义字段。比较保留字段时，请使用对应 `Page` 方法的名称，例如 `Title`。

    [v0.169.0](https://github.com/gohugoio/hugo/releases/tag/v0.169.0) 起废弃

    通过 `Params` 键比较保留字段（例如 `Params.title`）已废弃。请改用对应 `Page` 方法的名称，例如 `Title`。Hugo 不会在所有情况下都记录废弃警告。

`OPERATOR`
:   （`string`）逻辑比较运算符，默认值为 `eq`。可使用以下运算符：

    `=`、`==`、`eq`
    :   报告给定字段值是否等于 `VALUE`。

    `!=`、`<>`、`ne`
    :   报告给定字段值是否不等于 `VALUE`。

    `>=`、`ge`
    :   报告给定字段值是否大于或等于 `VALUE`。

    `>`、`gt`
    :   报告给定字段值是否大于 `VALUE`。

    `<=`、`le`
    :   报告给定字段值是否小于或等于 `VALUE`。

    `<`、`lt`
    :   报告给定字段值是否小于 `VALUE`。

    `in`
    :   报告给定字段值是否为 `VALUE` 的成员。可把字符串与切片比较，或把字符串与字符串比较。

    `not in`
    :   报告给定字段值是否不是 `VALUE` 的成员。可把字符串与切片比较，或把字符串与字符串比较。

    `intersect`
    :   报告给定字段值（一个切片）是否与 `VALUE` 有一个或多个公共元素。

    `like`
    :   报告给定字段值是否匹配 `VALUE` 指定的[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)。使用 `like` 运算符比较 `string` 值。把其他数据类型与正则表达式比较时，`like` 运算符返回 `false`。

`VALUE`
:   （`any`）用于比较的值。要比较的值必须具有可比较的数据类型。例如：

    | 比较 | 结果 |
    | --- | --- |
    | `"123" "eq" "123"` | `true` |
    | `"123" "eq" 123` | `false` |
    | `false "eq" "false"` | `false` |
    | `false "eq" false` | `true` |

    要比较的一个或两个值是切片时，请使用 `in`、`not in` 或 `intersect` 运算符。

## 示例

这些示例演示使用各种运算符和数据类型进行比较。示例在页面集合中执行比较，但相同比较也适用于映射切片。

### 相等比较

省略 `OPERATOR` 参数时，函数测试是否相等：

```
{{ $pages := collections.Where site.RegularPages "Section" "books" }}
{{ $books := collections.Where hugo.Data.books "genres" "suspense" }}
```

### 字符串比较

把给定字段的值与 [`string`](https://gohugo.io/quick-reference/glossary/#string) 比较：

```
{{ $pages := collections.Where site.RegularPages "Section" "eq" "books" }}
{{ $pages := collections.Where site.RegularPages "Section" "ne" "books" }}
```

### 数字比较

把给定字段的值与 [`int`](https://gohugo.io/quick-reference/glossary/#int) 或 [`float`](https://gohugo.io/quick-reference/glossary/#float) 比较：

```
{{ $books := collections.Where site.RegularPages "Section" "eq" "books" }}

{{ $pages := collections.Where $books "Params.price" "eq" 42 }}
{{ $pages := collections.Where $books "Params.price" "ne" 42.67 }}
{{ $pages := collections.Where $books "Params.price" "ge" 42 }}
{{ $pages := collections.Where $books "Params.price" "gt" 42.67 }}
{{ $pages := collections.Where $books "Params.price" "le" 42 }}
{{ $pages := collections.Where $books "Params.price" "lt" 42.67 }}
```

### 布尔比较

把给定字段的值与 [`bool`](https://gohugo.io/quick-reference/glossary/#bool) 比较：

```
{{ $books := collections.Where site.RegularPages "Section" "eq" "books" }}

{{ $pages := collections.Where $books "Params.fiction" "eq" true }}
{{ $pages := collections.Where $books "Params.fiction" "eq" false }}
{{ $pages := collections.Where $books "Params.fiction" "ne" true }}
{{ $pages := collections.Where $books "Params.fiction" "ne" false }}
```

### 成员比较

把 [`scalar`](https://gohugo.io/quick-reference/glossary/#scalar) 与 [`slice`](https://gohugo.io/quick-reference/glossary/#slice) 比较，返回 `color` 页面参数为 `red` 或 `yellow` 的页面：

```
{{ $fruit := collections.Where site.RegularPages "Section" "eq" "fruit" }}

{{ $colors := slice "red" "yellow" }}
{{ $pages := collections.Where $fruit "Params.color" "in" $colors }}
```

返回 `color` 页面参数既不是 `red` 也不是 `yellow` 的页面：

```
{{ $fruit := collections.Where site.RegularPages "Section" "eq" "fruit" }}

{{ $colors := slice "red" "yellow" }}
{{ $pages := collections.Where $fruit "Params.color" "not in" $colors }}
```

### 交集比较

把一个 `slice` 与另一个 `slice` 比较，例如分类法的词条，返回 `genres` 分类法中任意词条为 `suspense` 或 `romance` 的页面：

```
{{ $books := collections.Where site.RegularPages "Section" "eq" "books" }}

{{ $genres := slice "suspense" "romance" }}
{{ $pages := collections.Where $books "Params.genres" "intersect" $genres }}
```

### 正则表达式比较

把给定字段的值与正则表达式比较，返回 `author` 页面参数以 `victor` 或 `Victor` 开头的页面：

```
{{ $pages := collections.Where site.RegularPages "Params.author" "like" `(?i)^victor` }}
```

指定正则表达式时，请使用原始[字符串字面量](https://go.dev/ref/spec#String_literals)（反引号），而不是解释型字符串字面量（双引号），以简化语法。使用解释型字符串字面量时，必须转义反斜杠。

Go 的 [`regexp`](https://pkg.go.dev/regexp) 包实现 [RE2 语法](https://github.com/google/re2/wiki/Syntax/)。粗略地说，RE2 语法是 [PCRE](https://www.pcre.org/) 所接受语法的一个子集，且有若干[注意事项](https://swtch.com/~rsc/regexp/regexp3.html#caveats)。注意 RE2 不支持 `\C` 转义序列。

可以用 [regex101.com](https://regex101.com/) 编写和测试正则表达式，开始前记得选择 Go 方言。

### 日期比较

比较预定义的 front matter 日期，或在 front matter 的 `params` 键下指定为[自定义页面参数](https://gohugo.io/content-management/front-matter/#parameters)的自定义日期。函数比较 [`time.Time`](https://gohugo.io/quick-reference/data-types/#dates-and-times) 值时，按其所代表的时刻比较，与时区无关。

#### 预定义日期

共有四个预定义 front matter 日期：[`date`](https://gohugo.io/content-management/front-matter/#date)、[`publishDate`](https://gohugo.io/content-management/front-matter/#publishdate)、[`lastmod`](https://gohugo.io/content-management/front-matter/#lastmod) 和 [`expiryDate`](https://gohugo.io/content-management/front-matter/#expirydate)。无论 front matter 使用 TOML、YAML 还是 JSON 格式，它们都是 `time.Time` 值，因此可以进行精确比较。

返回当前年份之前创建的页面：

```
{{ $startOfYear := time.AsTime (printf "%d-01-01" now.Year) }}
{{ $pages := collections.Where site.RegularPages "Date" "lt" $startOfYear }}
```

#### 自定义日期

对于自定义日期，比较结果取决于 front matter 的数据格式（TOML、YAML 或 JSON），以及日期是否加引号。

TOML 有日期数据类型，而 JSON 和 YAML 没有。若 TOML 日期未加引号，函数会按 `time.Time` 值比较。下面的 TOML 示例中，活动日期未加引号：

content/events/2024-user-conference.md

```
+++
title = '2024 User Conference'
[params]
eventDate = 2024-04-01
+++
```

返回未来的活动：

```
{{ $events := collections.Where site.RegularPages "Type" "events" }}
{{ $futureEvents := collections.Where $events "Params.eventDate" "gt" now }}
```

JSON 或 YAML front matter 中的自定义日期，以及 TOML front matter 中加引号的自定义日期，都是字符串。把字符串与 `time.Time` 值比较时，无论使用何种运算符，都不会匹配任何页面。要比较这些日期，请遍历页面，并用 [`time.AsTime`](https://gohugo.io/functions/time/astime/) 函数转换每个日期：

```
{{ $events := collections.Where site.RegularPages "Type" "events" }}
{{ $futureEvents := slice }}
{{ range $events }}
  {{ if gt (time.AsTime .Params.eventDate) now }}
    {{ $futureEvents = $futureEvents | append . }}
  {{ end }}
{{ end }}
```

### Nil 比较

把给定字段的值与不带引号的 `nil` 比较，返回 front matter 中存在 `color` 参数的页面：

```
{{ $pages := collections.Where site.RegularPages "Params.color" "ne" nil }}
```

返回 front matter 中不存在 `color` 参数的页面：

```
{{ $pages := collections.Where site.RegularPages "Params.color" "eq" nil }}
```

### 嵌套比较

用一个比较条件过滤另一个比较条件的结果。下列写法彼此等价：

```
{{ $pages := collections.Where site.RegularPages "Type" "tutorials" }}
{{ $pages = collections.Where $pages "Params.level" "eq" "beginner" }}
```

```
{{ $pages := collections.Where (collections.Where site.RegularPages "Type" "tutorials") "Params.level" "eq" "beginner" }}
```

### 可移植的分区比较

为避免在模块中硬编码分区名称，可以把 `Section` 字段的值与 `Site` 对象的 [`MainSections`](https://gohugo.io/methods/site/mainsections/) 方法返回的切片比较：

```
{{ $pages := collections.Where site.RegularPages "Section" "in" site.MainSections }}
```

模块使用者随后可以在项目配置中指定主要分区：

hugo.

yaml

toml

json

```
mainSections:
- blog
- galleries
```

```
mainSections = ['blog', 'galleries']
```

```
{
   "mainSections": [
      "blog",
      "galleries"
   ]
}
```

若项目配置中未定义 `mainSections`，`MainSections` 方法会返回只含一个元素的切片，其中元素是页面数量最多的顶层分区。

### 布尔值与未定义值比较

这些示例使用以下项目结构：

```
content/
├── posts/
│   ├── _index.md
│   ├── post-1.md  <-- front matter: exclude = false
│   ├── post-2.md  <-- front matter: exclude = true
│   └── post-3.md  <-- front matter: exclude not defined
└── _index.md
```

前两个页面在 front matter 中有 `exclude` 字段，最后一个页面没有。测试相等时，函数会从结果中排除第三个页面；测试不等时，函数会把第三个页面包含在结果中。

测试是否等于 `false`：

```
<ul>
  {{ range collections.Where site.RegularPages "Params.exclude" "eq" false }}
    <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
  {{ end }}
</ul>
```

渲染输出：

```
<ul>
  <li><a href="/posts/post-1/">Post 1</a></li>
</ul>
```

测试是否等于 `true`：

```
<ul>
  {{ range collections.Where site.RegularPages "Params.exclude" "eq" true }}
    <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
  {{ end }}
</ul>
```

渲染输出：

```
<ul>
  <li><a href="/posts/post-2/">Post 2</a></li>
</ul>
```

测试是否不等于 `false`：

```
<ul>
  {{ range collections.Where site.RegularPages "Params.exclude" "ne" false }}
    <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
  {{ end }}
</ul>
```

渲染输出：

```
<ul>
  <li><a href="/posts/post-2/">Post 2</a></li>
  <li><a href="/posts/post-3/">Post 3</a></li>
</ul>
```

测试是否不等于 `true`：

```
<ul>
  {{ range collections.Where site.RegularPages "Params.exclude" "ne" true }}
    <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
  {{ end }}
</ul>
```

渲染输出：

```
<ul>
  <li><a href="/posts/post-1/">Post 1</a></li>
  <li><a href="/posts/post-3/">Post 3</a></li>
</ul>
```

在不等测试中排除具有未定义字段的页面：使用 [`collections.Complement`](https://gohugo.io/functions/collections/complement/) 函数移除 `nil` 比较返回的页面：

```
{{ $p1 := collections.Where site.RegularPages "Params.exclude" "ne" true }}
{{ $p2 := collections.Where site.RegularPages "Params.exclude" "eq" nil }}
<ul>
  {{ range $p1 | complement $p2 }}
    <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
  {{ end }}
</ul>
```

渲染输出：

```
<ul>
  <li><a href="/posts/post-1/">Post 1</a></li>
</ul>
```

对 `false` 使用相同方法：

```
{{ $p1 := collections.Where site.RegularPages "Params.exclude" "ne" false }}
{{ $p2 := collections.Where site.RegularPages "Params.exclude" "eq" nil }}
<ul>
  {{ range $p1 | complement $p2 }}
    <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
  {{ end }}
</ul>
```

渲染输出：

```
<ul>
  <li><a href="/posts/post-2/">Post 2</a></li>
</ul>
```
