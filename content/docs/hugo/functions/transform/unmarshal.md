---
title: "transform.Unmarshal"
weight: 13
---

# transform.Unmarshal

返回从 CSV、JSON、TOML、YAML 或 XML 格式的序列化数据解析得到的映射或切片。

语法
:   transform.Unmarshal [OPTIONS] INPUT

返回值
:   any

别名
:   unmarshal

## 用法

`transform.Unmarshal` 函数返回从 CSV、JSON、TOML、YAML 或 XML 格式的序列化数据解析得到的映射或切片。`INPUT` 可以是字符串，也可以是[资源](https://gohugo.io/quick-reference/glossary/#resource)。

返回类型取决于格式和数据：解析对象返回映射，解析数组返回切片，解析 CSV 数据返回由行组成的切片（详见[处理 CSV](#处理-csv)）。

当 `INPUT` 是资源时，Hugo 会在内存中缓存结果，因此构建期间用同一资源多次调用该函数的开销很小。

## 选项

`transform.Unmarshal` 函数接受一个选项映射。

`delimiter`
:   （`string`）仅适用于 CSV 文件。所用的分隔符。默认 `,`。

`comment`
:   （`string`）仅适用于 CSV 文件。CSV 中的注释字符。设置后，以该字符开头且前面没有空白的行会被忽略。

`format`
:   [v0.149.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.149.0)
:   （`string`）输入的序列化格式，取值为 `csv`、`json`、`org`、`toml`、`xml` 或 `yaml`。留空或不指定时，Hugo 从输入推断格式。对资源而言，只有在文件缺少扩展名或需要覆盖推断格式时才需要设置；对字符串而言，只有格式存在歧义时才需要设置。

`lazyQuotes`
:   （`bool`）仅适用于 CSV 文件。是否允许在未加引号的字段中出现引号，或允许在加引号的字段中出现未成对的引号。默认 `false`。

`targetType`
:   [v0.146.7 新增](https://github.com/gohugoio/hugo/releases/tag/v0.146.7)
:   （`string`）仅适用于 CSV 文件。目标数据类型，取值为 `slice` 或 `map`。默认 `slice`。

## 示例

```
{{ $string := `
title: Les Misérables
author: Victor Hugo
`}}

{{ $book := transform.Unmarshal $string }}
{{ $book.title }} → Les Misérables
{{ $book.author }} → Victor Hugo
```

下面的示例分别解析全局资源、页面资源和远程资源，并演示如何处理 CSV 与 XML 数据。

### 全局资源

全局资源是[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)中 `assets` 目录下的文件。

```
assets/
└── data/
    └── books.json
```

```
{{ $data := dict }}
{{ $path := "data/books.json" }}
{{ with resources.Get $path }}
  {{ with . | transform.Unmarshal }}
    {{ $data = . }}
  {{ end }}
{{ else }}
  {{ errorf "Unable to get global resource %q" $path }}
{{ end }}

{{ range where $data "author" "Victor Hugo" }}
  {{ .title }} → Les Misérables
{{ end }}
```

### 页面资源

页面资源是[页面包](https://gohugo.io/content-management/organization/#page-bundles)内的文件。

```
content/
├── post/
│   └── book-reviews/
│       ├── books.json
│       └── index.md
└── _index.md
```

```
{{ $data := dict }}
{{ $path := "books.json" }}
{{ with .Resources.Get $path }}
  {{ with . | transform.Unmarshal }}
    {{ $data = . }}
  {{ end }}
{{ else }}
  {{ errorf "Unable to get page resource %q" $path }}
{{ end }}

{{ range where $data "author" "Victor Hugo" }}
  {{ .title }} → Les Misérables
{{ end }}
```

### 远程资源

远程资源是位于远程服务器上、可通过 HTTP 或 HTTPS 访问的文件。

```
{{ $data := dict }}
{{ $url := "https://example.org/books.json" }}
{{ with try (resources.GetRemote $url) }}
  {{ with .Err }}
    {{ errorf "%s" . }}
  {{ else with .Value }}
    {{ $data = . | transform.Unmarshal }}
  {{ else }}
    {{ errorf "Unable to get remote resource %q" $url }}
  {{ end }}
{{ end }}

{{ range where $data "author" "Victor Hugo" }}
  {{ .title }} → Les Misérables
{{ end }}
```

获取远程数据时，配置不当的服务器可能返回错误的 [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) 响应头。例如服务器把 `Content-Type` 设为 `application/octet-stream` 而不是 `application/json`。此时需要设置 [`format`](#format) 选项，把远程资源示例中的解析语句替换为：

`{{ $data = . | transform.Unmarshal (dict "format" "json") }}`

### 处理 CSV

解析 CSV 数据返回由行组成的切片。即使某个值看起来是数字，它的类型也是字符串。[`targetType`](#targettype) 选项决定每一行的类型：

- 使用默认的 `slice` 目标时，每一行是由值组成的切片，第一行包含表头。
- 使用 `map` 目标时，每一行是以表头为键的映射，结果不包含表头行。CSV 数据必须有表头行和至少一行数据，且表头不能包含重复的字段名。

以下示例使用这个 CSV 文件：

```
"name","type","breed","age"
"Spot","dog","Collie",3
"Rover","dog","Boxer",5
"Felix","cat","Calico",7
```

根据 CSV 文件渲染 HTML 表格：

```
{{ $data := slice }}
{{ $file := "pets.csv" }}
{{ with or (.Resources.Get $file) (resources.Get $file) }}
  {{ $data = transform.Unmarshal . }}
{{ end }}

{{ with $data }}
  <table>
    <thead>
      <tr>
        {{ range index . 0 }}
          <th>{{ . }}</th>
        {{ end }}
      </tr>
    </thead>
    <tbody>
      {{ range . | after 1 }}
        <tr>
          {{ range . }}
            <td>{{ . }}</td>
          {{ end }}
        </tr>
      {{ end }}
    </tbody>
  </table>
{{ end }}
```

要按字段名筛选或排序，请把 `targetType` 选项设为 `map`：

```
{{ $data := slice }}
{{ $file := "pets.csv" }}
{{ with or (.Resources.Get $file) (resources.Get $file) }}
  {{ $opts := dict "targetType" "map" }}
  {{ $data = transform.Unmarshal $opts . }}
{{ end }}

{{ with sort (where $data "type" "dog") "name" "asc" }}
  <table>
    <thead>
      <tr>
        <th>name</th>
        <th>type</th>
        <th>breed</th>
        <th>age</th>
      </tr>
    </thead>
    <tbody>
      {{ range . }}
        <tr>
          <td>{{ .name }}</td>
          <td>{{ .type }}</td>
          <td>{{ .breed }}</td>
          <td>{{ .age }}</td>
        </tr>
      {{ end }}
    </tbody>
  </table>
{{ end }}
```

要把某个值按数字比较，请先用 [`cast.ToInt`](https://gohugo.io/functions/cast/toint/) 或 [`cast.ToFloat`](https://gohugo.io/functions/cast/tofloat/) 函数转换。下面列出年龄大于五岁的宠物：

```
{{ range $data }}
  {{ if gt (int .age) 5 }}
    {{ .name }}
  {{ end }}
{{ end }}
```

### 处理 XML

解析 XML 文件时，访问数据不需要包含根节点。例如解析下面这个 RSS 订阅源后，用 `$data.channel.title` 访问订阅源标题：

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<rss version="2.0" xmlns:atom="http://www.w3.org/2005/Atom">
  <channel>
    <title>Books on Example Site</title>
    <link>https://example.org/books/</link>
    <description>Recent content in Books on Example Site</description>
    <language>en-US</language>
    <atom:link href="https://example.org/books/index.xml" rel="self" type="application/rss+xml" />
    <item>
      <title>The Hunchback of Notre Dame</title>
      <description>Written by Victor Hugo</description>
      <link>https://example.org/books/the-hunchback-of-notre-dame/</link>
      <pubDate>Mon, 09 Oct 2023 09:27:12 -0700</pubDate>
      <guid>https://example.org/books/the-hunchback-of-notre-dame/</guid>
    </item>
    <item>
      <title>Les Misérables</title>
      <description>Written by Victor Hugo</description>
      <link>https://example.org/books/les-miserables/</link>
      <pubDate>Mon, 09 Oct 2023 09:27:11 -0700</pubDate>
      <guid>https://example.org/books/les-miserables/</guid>
    </item>
  </channel>
</rss>
```
