---
title: "collections.NewScratch"
weight: 17
---

# collections.NewScratch

返回局部作用域的持久化数据结构，用于存储和操作键值。

语法
:   collections.NewScratch

返回值
:   maps.Scratch

别名
:   newScratch

## 用法

`collections.NewScratch` 函数返回局部作用域的持久化数据结构，用于存储和操作键值。要创建具有其他[作用域](https://gohugo.io/functions/collections/newscratch/#scope)的数据结构，请使用其他函数或方法。

### 方法

可以在该数据结构上使用这些方法：

`Set`
:   设置给定键的值。

`Get`
:   （`any`）返回给定键的值。

`Add`
:   把给定值加到给定键的现有值上。若现有值是切片，`Add` 会把给定值追加到切片。否则，`Add` 使用 Go 的 `+` 运算符组合值，例如把两个数字相加或把两个字符串连接起来。若键不存在，`Add` 会设置该键的值。

`SetInMap`
:   接收一个键、一个映射键和一个值，设置给定键下存储的映射中该映射键的值。

`DeleteInMap`
:   接收一个键和一个映射键，从给定键下存储的映射中删除该映射键。

`GetSortedMapValues`
:   （`[]any`）返回给定键下存储的映射中的值，并按映射键排序。

`Delete`
:   删除给定键。

`Values`
:   （`map`）返回数据结构的底层映射。只能对通过 `collections.NewScratch` 函数创建的数据结构调用本方法。对 `hugo.Store` 函数或 `Store` 方法返回的数据结构调用本方法，可能因并发访问而导致构建失败。

### 作用域

创建数据结构所用的方法或函数决定其[作用域](https://gohugo.io/quick-reference/glossary/#scope)。例如，可以在 `Page` 对象上使用 `Store` 方法创建页面作用域的数据结构。

| 作用域 | 方法或函数 |
| --- | --- |
| 页面 | [`PAGE.Store`](https://gohugo.io/methods/page/store/) |
| 站点 | [`SITE.Store`](https://gohugo.io/methods/site/store/) |
| 全局 | [`hugo.Store`](https://gohugo.io/functions/hugo/store/) |
| 局部 | [`collections.NewScratch`](https://gohugo.io/functions/collections/newscratch/) |
| 短代码 | [`SHORTCODE.Store`](https://gohugo.io/methods/shortcode/store/) |

## 示例

```
{{ $s := collections.NewScratch }}
{{ $s.Set "greeting" "Hello" }}
{{ $s.Get "greeting" }} → Hello
```

把字符串加到字符串：

```
{{ $s := collections.NewScratch }}
{{ $s.Set "greeting" "Hello" }}
{{ $s.Add "greeting" "Welcome" }}
{{ $s.Get "greeting" }} → HelloWelcome
```

把数字加到数字：

```
{{ $s := collections.NewScratch }}
{{ $s.Set "total" 3 }}
{{ $s.Add "total" 7 }}
{{ $s.Get "total" }} → 10
```

追加到切片：

```
{{ $s := collections.NewScratch }}
{{ $s.Set "greetings" (slice "Hello") }}
{{ $s.Add "greetings" (slice "Welcome" "Cheers") }}
{{ $s.Get "greetings" }} → [Hello Welcome Cheers]
```

在映射中设置值：

```
{{ $s := collections.NewScratch }}
{{ $s.SetInMap "greetings" "english" "Hello" }}
{{ $s.SetInMap "greetings" "french" "Bonjour" }}
{{ $s.Get "greetings" }} → map[english:Hello french:Bonjour]
```

从映射中删除值：

```
{{ $s := collections.NewScratch }}
{{ $s.SetInMap "greetings" "english" "Hello" }}
{{ $s.SetInMap "greetings" "french" "Bonjour" }}
{{ $s.DeleteInMap "greetings" "english" }}
{{ $s.Get "greetings" }} → map[french:Bonjour]
```

按映射键排序后获取映射中的值：

```
{{ $s := collections.NewScratch }}
{{ $s.SetInMap "greetings" "english" "Hello" }}
{{ $s.SetInMap "greetings" "french" "Bonjour" }}
{{ $s.GetSortedMapValues "greetings" }} → [Hello Bonjour]
```

删除键：

```
{{ $s := collections.NewScratch }}
{{ $s.Set "greeting" "Hello" }}
{{ $s.Delete "greeting" }}
```

获取底层映射：

```
{{ $s := collections.NewScratch }}
{{ $s.SetInMap "greetings" "english" "Hello" }}
{{ $s.SetInMap "greetings" "french" "Bonjour" }}
{{ $s.Values }} → map[greetings:map[english:Hello french:Bonjour]]
```
