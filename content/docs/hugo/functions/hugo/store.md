---
title: "hugo.Store"
weight: 16
---

# hugo.Store

返回一个全局作用域的持久数据结构，用于存储和操作键值。

语法
:   hugo.Store

返回值
:   maps.Scratch

## 用法

`hugo.Store` 函数返回一个全局作用域的持久数据结构，用于存储和操作键值。要创建其他[作用域](https://gohugo.io/functions/hugo/store/#scope)的数据结构，请改用相应的函数或方法。

### 方法

在该数据结构上使用以下方法：

`Set`
:   设置给定键的值。

`Get`
:   （`any`）返回给定键的值。

`Add`
:   把给定值加到该键的现有值上。若现有值是切片，`Add` 会把给定值追加到切片末尾；否则 `Add` 用 Go 的 `+` 运算符合并两个值，例如两个数字相加或两个字符串拼接。若键不存在，`Add` 直接设置该键的值。

`SetInMap`
:   接收一个键、一个映射键和一个值，把该值设置到该键下所存映射中的指定映射键上。

`DeleteInMap`
:   接收一个键和一个映射键，从该键下所存的映射中删除指定的映射键。

`GetSortedMapValues`
:   （`[]any`）返回该键下所存映射的全部值，按映射键排序。

`Delete`
:   删除给定的键。

### 作用域

数据结构的[作用域](https://gohugo.io/quick-reference/glossary/#scope)由创建它的方法或函数决定。例如，在 `Page` 对象上使用 `Store` 方法，得到的就是作用域为该页面的数据结构。

| 作用域 | 方法或函数 |
| --- | --- |
| page | [`PAGE.Store`](https://gohugo.io/methods/page/store/) |
| site | [`SITE.Store`](https://gohugo.io/methods/site/store/) |
| global | [`hugo.Store`](https://gohugo.io/functions/hugo/store/) |
| local | [`collections.NewScratch`](https://gohugo.io/functions/collections/newscratch/) |
| shortcode | [`SHORTCODE.Store`](https://gohugo.io/methods/shortcode/store/) |

### 确定值

你经常会在*短代码*模板、*短代码*模板调用的*局部*模板或*渲染钩子*模板中写入存储值。这三种情况下，在 Hugo 渲染页面内容之前，存储值都是不确定的。

若要在父模板渲染页面内容之前读取存储值，先触发内容渲染：把 `Content` 方法返回的值赋给一个 [noop](https://gohugo.io/quick-reference/glossary/#noop) 变量。

```
{{ $noop := .Content }}
```

也可以用 `ContentWithoutSummary`、`FuzzyWordCount`、`Len`、`Plain`、`PlainWords`、`ReadingTime`、`Summary`、`Truncated` 和 `WordCount` 方法触发内容渲染。`Fragments`、`RenderShortcodes` 和 `TableOfContents` 方法不会触发完整的内容渲染，某些模板设置的存储值可能取不到。

## 示例

```
{{ hugo.Store.Set "greeting" "Hello" }}
{{ hugo.Store.Get "greeting" }} → Hello
```

把字符串加到字符串上：

```
{{ hugo.Store.Set "greeting" "Hello" }}
{{ hugo.Store.Add "greeting" "Welcome" }}
{{ hugo.Store.Get "greeting" }} → HelloWelcome
```

把数字加到数字上：

```
{{ hugo.Store.Set "total" 3 }}
{{ hugo.Store.Add "total" 7 }}
{{ hugo.Store.Get "total" }} → 10
```

向切片追加元素：

```
{{ hugo.Store.Set "greetings" (slice "Hello") }}
{{ hugo.Store.Add "greetings" (slice "Welcome" "Cheers") }}
{{ hugo.Store.Get "greetings" }} → [Hello Welcome Cheers]
```

在映射中设置值：

```
{{ hugo.Store.SetInMap "greetings" "english" "Hello" }}
{{ hugo.Store.SetInMap "greetings" "french" "Bonjour" }}
{{ hugo.Store.Get "greetings" }} → map[english:Hello french:Bonjour]
```

从映射中删除值：

```
{{ hugo.Store.SetInMap "greetings" "english" "Hello" }}
{{ hugo.Store.SetInMap "greetings" "french" "Bonjour" }}
{{ hugo.Store.DeleteInMap "greetings" "english" }}
{{ hugo.Store.Get "greetings" }} → map[french:Bonjour]
```

按映射键排序取得映射值：

```
{{ hugo.Store.SetInMap "greetings" "english" "Hello" }}
{{ hugo.Store.SetInMap "greetings" "french" "Bonjour" }}
{{ hugo.Store.GetSortedMapValues "greetings" }} → [Hello Bonjour]
```

删除一个键：

```
{{ hugo.Store.Set "greeting" "Hello" }}
{{ hugo.Store.Delete "greeting" }}
```
