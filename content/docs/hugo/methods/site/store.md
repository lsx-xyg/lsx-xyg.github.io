---
title: "Store"
---

# Store

返回一个持久化数据结构，用于存取和操作键值，作用域为当前站点。

语法
:   site.Store

返回值
:   maps.Scratch

## 用法

`Site` 对象上的 `Store` 方法返回一个持久的数据结构，用于存储和操作带键的值，作用域为当前站点。要使用不同的[作用域](https://gohugo.io/methods/site/store/#scope)创建数据结构，请使用其他函数或方法。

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

### 确定值

你通常在*短代码*模板、由*短代码*模板调用的 *partial* 模板或*渲染钩子*模板中设置存储值。在所有这三种情况下，存储值在 Hugo 渲染页面内容之前都是不确定的。

要在父模板渲染页面内容之前访问已存储的值，请先把 `Content` 方法返回的值赋给一个 [noop](https://gohugo.io/quick-reference/glossary/#noop) 变量，从而触发内容渲染：

```
{{ $noop := .Content }}
```

你也可以通过 `ContentWithoutSummary`、`FuzzyWordCount`、`Len`、`Plain`、`PlainWords`、`ReadingTime`、`Summary`、`Truncated` 和 `WordCount` 方法触发内容渲染。`Fragments`、`RenderShortcodes` 和 `TableOfContents` 方法不会触发完整内容渲染，某些模板设置的存储值可能不可用。

## 示例

```
{{ site.Store.Set "greeting" "Hello" }}
{{ site.Store.Get "greeting" }} → Hello
```

把字符串拼到字符串上：

```
{{ site.Store.Set "greeting" "Hello" }}
{{ site.Store.Add "greeting" "Welcome" }}
{{ site.Store.Get "greeting" }} → HelloWelcome
```

把数字加到数字上：

```
{{ site.Store.Set "total" 3 }}
{{ site.Store.Add "total" 7 }}
{{ site.Store.Get "total" }} → 10
```

向切片追加元素：

```
{{ site.Store.Set "greetings" (slice "Hello") }}
{{ site.Store.Add "greetings" (slice "Welcome" "Cheers") }}
{{ site.Store.Get "greetings" }} → [Hello Welcome Cheers]
```

在 map 中设置值：

```
{{ site.Store.SetInMap "greetings" "english" "Hello" }}
{{ site.Store.SetInMap "greetings" "french" "Bonjour" }}
{{ site.Store.Get "greetings" }} → map[english:Hello french:Bonjour]
```

从 map 中删除某个值：

```
{{ site.Store.SetInMap "greetings" "english" "Hello" }}
{{ site.Store.SetInMap "greetings" "french" "Bonjour" }}
{{ site.Store.DeleteInMap "greetings" "english" }}
{{ site.Store.Get "greetings" }} → map[french:Bonjour]
```

按 map 键排序获取 map 值：

```
{{ site.Store.SetInMap "greetings" "english" "Hello" }}
{{ site.Store.SetInMap "greetings" "french" "Bonjour" }}
{{ site.Store.GetSortedMapValues "greetings" }} → [Hello Bonjour]
```

删除某个键：

```
{{ site.Store.Set "greeting" "Hello" }}
{{ site.Store.Delete "greeting" }}
```
