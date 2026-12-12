---
title: "Store"
---

# Store

返回一个持久化数据结构，用于存取和操作键值，作用域为当前短代码。

语法
:   SHORTCODE.Store

返回值
:   maps.Scratch

## 用法

`Shortcode` 对象上的 `Store` 方法返回一个持久的数据结构，用于存储和操作带键的值，作用域为当前短代码。要使用不同的[作用域](https://gohugo.io/methods/shortcode/store/#scope)创建数据结构，请使用其他函数或方法。

随着 [`collections.NewScratch`](https://gohugo.io/functions/collections/newscratch/) 函数的引入，以及初始化后[给模板变量赋值](https://go.dev/doc/go1.11#texttemplatepkgtexttemplate)的能力，短代码中的 `Store` 方法基本上已过时。

### 方法

在数据结构上使用这些方法：

`Set`
:   设置给定键的值。

`Get`
:   (`any`) 返回给定键的值。

`Add`
:   把给定值加到给定键的现有值上。如果现有值是切片，`Add` 会把给定值追加到切片。否则，`Add` 用 Go 的 `+` 运算符合并值，例如两个数相加或两个字符串拼接。如果键不存在，`Add` 会设置该键的值。

`SetInMap`
:   接受一个键、一个 map 键和一个值，在给定键下存储的 map 中设置该 map 键的值。

`DeleteInMap`
:   接受一个键和一个 map 键，从给定键下存储的 map 中删除该 map 键。

`GetSortedMapValues`
:   (`[]any`) 返回给定键下存储的 map 的值，按 map 键排序。

`Delete`
:   删除给定的键。

### 作用域

用于创建数据结构的函数或方法决定了它的[作用域](https://gohugo.io/quick-reference/glossary/#scope)。例如，使用 `Page` 对象上的 `Store` 方法可创建作用域为该页面的数据结构。

| 作用域 | 方法或函数 |
| --- | --- |
| page | [`PAGE.Store`](https://gohugo.io/methods/page/store/) |
| site | [`SITE.Store`](https://gohugo.io/methods/site/store/) |
| global | [`hugo.Store`](https://gohugo.io/functions/hugo/store/) |
| local | [`collections.NewScratch`](https://gohugo.io/functions/collections/newscratch/) |
| shortcode | [`SHORTCODE.Store`](https://gohugo.io/methods/shortcode/store/) |

## 示例

```
{{ .Store.Set "greeting" "Hello" }}
{{ .Store.Get "greeting" }} → Hello
```

把字符串拼到字符串上：

```
{{ .Store.Set "greeting" "Hello" }}
{{ .Store.Add "greeting" "Welcome" }}
{{ .Store.Get "greeting" }} → HelloWelcome
```

把数字加到数字上：

```
{{ .Store.Set "total" 3 }}
{{ .Store.Add "total" 7 }}
{{ .Store.Get "total" }} → 10
```

向切片追加元素：

```
{{ .Store.Set "greetings" (slice "Hello") }}
{{ .Store.Add "greetings" (slice "Welcome" "Cheers") }}
{{ .Store.Get "greetings" }} → [Hello Welcome Cheers]
```

在 map 中设置值：

```
{{ .Store.SetInMap "greetings" "english" "Hello" }}
{{ .Store.SetInMap "greetings" "french" "Bonjour" }}
{{ .Store.Get "greetings" }} → map[english:Hello french:Bonjour]
```

从 map 中删除某个值：

```
{{ .Store.SetInMap "greetings" "english" "Hello" }}
{{ .Store.SetInMap "greetings" "french" "Bonjour" }}
{{ .Store.DeleteInMap "greetings" "english" }}
{{ .Store.Get "greetings" }} → map[french:Bonjour]
```

按 map 键排序获取 map 值：

```
{{ .Store.SetInMap "greetings" "english" "Hello" }}
{{ .Store.SetInMap "greetings" "french" "Bonjour" }}
{{ .Store.GetSortedMapValues "greetings" }} → [Hello Bonjour]
```

删除某个键：

```
{{ .Store.Set "greeting" "Hello" }}
{{ .Store.Delete "greeting" }}
```
