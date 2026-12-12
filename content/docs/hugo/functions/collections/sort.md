---
title: "collections.Sort"
weight: 23
---

# collections.Sort

按键和顺序重新排列给定集合，返回已排序的映射或切片。

语法
:   collections.Sort MAP|SLICE [KEY] [ORDER]

返回值
:   any

别名
:   sort

## 用法

`collections.Sort` 函数按键和顺序重新排列给定集合，返回已排序的映射或切片。

排序映射时，函数会丢弃顶层键，返回映射值组成的切片。例如，排序映射的映射会返回切片的切片。

要排序页面集合，也可以使用[页面排序方法](https://gohugo.io/methods/pages/)，例如 `ByTitle` 和 `ByParam`。

## 参数

`MAP|SLICE`
:   （`map` 或 `slice`）要排序的集合，例如标量值切片、映射切片、映射的映射或页面集合。

`KEY`
:   （`string`）排序所依据的键。排序标量值切片时，使用字面量 `value` 作为键。只有按升序排序标量值切片时，该键才可省略。排序嵌套键时使用点号表示法，例如 `Params.rank`。

    Hugo 会把项目配置、front matter 和数据文件中定义的映射键转为小写，因此排序这些映射时请使用小写键。

`ORDER`
:   （`string`）排序顺序，`asc` 表示升序，`desc` 表示降序。默认值为 `asc`。

## 示例

这些示例演示如何排序不同数据类型。

### 切片

这些示例使用以下项目配置：

hugo.

yaml

toml

json

```
params:
  grades:
  - b
  - a
  - c
```

```
[params]
  grades = ['b', 'a', 'c']
```

```
{
   "params": {
      "grades": [
         "b",
         "a",
         "c"
      ]
   }
}
```

```
{{ collections.Sort site.Params.grades }} → [a b c]
{{ collections.Sort site.Params.grades "value" "asc" }} → [a b c]
{{ collections.Sort site.Params.grades "value" "desc" }} → [c b a]
```

### 映射

这些示例使用以下项目配置：

hugo.

yaml

toml

json

```
params:
  authors:
    a:
      firstName: Marius
      lastName: Pontmercy
    b:
      firstName: Victor
      lastName: Hugo
    c:
      firstName: Jean
      lastName: Valjean
```

```
[params]
  [params.authors]
    [params.authors.a]
      firstName = 'Marius'
      lastName = 'Pontmercy'
    [params.authors.b]
      firstName = 'Victor'
      lastName = 'Hugo'
    [params.authors.c]
      firstName = 'Jean'
      lastName = 'Valjean'
```

```
{
   "params": {
      "authors": {
         "a": {
            "firstName": "Marius",
            "lastName": "Pontmercy"
         },
         "b": {
            "firstName": "Victor",
            "lastName": "Hugo"
         },
         "c": {
            "firstName": "Jean",
            "lastName": "Valjean"
         }
      }
   }
}
```

```
{{ range collections.Sort site.Params.authors "firstname" }}
  {{ .firstName }}
{{ end }}
```

渲染输出：

```
Jean Marius Victor
```

按降序排序：

```
{{ range collections.Sort site.Params.authors "firstname" "desc" }}
  {{ .firstName }}
{{ end }}
```

渲染输出：

```
Victor Marius Jean
```

### 页面集合

```
{{ range collections.Sort site.RegularPages "Type" "desc" }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

按页面参数排序：

```
{{ range collections.Sort site.RegularPages "Params.rank" }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```
