---
title: "collections.Complement"
weight: 4
---

# collections.Complement

返回一个切片，其中包含最后一个给定切片中未出现在此前任何切片里的元素。

语法
:   collections.Complement SLICE SLICE...

返回值
:   []any

别名
:   complement

## 用法

`collections.Complement` 函数返回一个切片，其中包含最后一个给定切片中未出现在此前任何切片里的元素。函数至少需要两个切片。它会保留最后一个切片中的重复元素，并保持元素原有顺序。

若要从页面集合中排除一种或多种类型，也可以把 [`collections.Where`](https://gohugo.io/functions/collections/where/) 函数与 `not in` 运算符搭配使用。

## 示例

下面的示例返回 `$s3` 中未出现在 `$s1` 或 `$s2` 中的元素：

```
{{ $s1 := slice 3 }}
{{ $s2 := slice 4 5 }}
{{ $s3 := slice 1 2 3 4 5 }}

{{ collections.Complement $s1 $s2 $s3 }} → [1 2]
```

使用[链式管道](https://gohugo.io/quick-reference/glossary/#chained-pipeline)：

```
{{ $s3 | collections.Complement $s1 $s2 }} → [1 2]
```

渲染所有普通页面的链接，但排除内容类型为 `blog` 或 `faqs` 的页面：

```
{{ $blog := where site.RegularPages "Type" "blog" }}
{{ $faqs := where site.RegularPages "Type" "faqs" }}
{{ range site.RegularPages | collections.Complement $blog $faqs }}
  <a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a>
{{ end }}
```

从句子中移除[停用词](https://en.wikipedia.org/wiki/Stop_word)：

```
{{ $text := "The quick brown fox jumps over the lazy dog" }}
{{ $stopWords := slice "a" "an" "in" "over" "the" "under" }}
{{ $filtered := split $text " " | collections.Complement $stopWords }}

{{ delimit $filtered " " }} → The quick brown fox jumps lazy dog
```
