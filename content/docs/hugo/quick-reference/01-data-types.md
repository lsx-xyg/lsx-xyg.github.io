---
title: "数据类型"
weight: 1
---

# 数据类型

查阅你在 Hugo 模板中会遇到的数据类型，包括标量、集合、safe 类型和 Hugo 对象。

模板中的每个值都有数据类型。数据类型决定了你能对该值使用哪些函数和方法，以及 Hugo 如何打印它。多数函数和方法页面都会标注返回值的数据类型。

用 [`fmt.Printf`](https://gohugo.io/functions/fmt/printf/) 函数搭配 `%T` 动词查看某个值的数据类型：

```
{{ printf "%T" "Hugo" }} → string
{{ printf "%T" 42 }} → int
{{ printf "%T" .Date }} → time.Time
```

## 标量

[标量](https://gohugo.io/quick-reference/glossary/#scalar)是单个值。Hugo 使用这些标量数据类型：

| 数据类型 | 说明 | 示例 |
| --- | --- | --- |
| `bool` | [布尔](https://gohugo.io/quick-reference/glossary/#boolean)值，取 `true` 或 `false` | `true` |
| `float64` | [浮点数](https://gohugo.io/quick-reference/glossary/#floating-point) | `4.2` |
| `int`、`int64` | [整数](https://gohugo.io/quick-reference/glossary/#integer) | `42` |
| `string` | 字符序列 | `"Hugo"` |

组合数字时，结果的数据类型取决于操作数的数据类型：

- 如果两个操作数都是整数，结果是整数。例如 `div 7 2` 返回 `3`，而不是 `3.5`。
- 如果任一操作数是浮点数，结果是浮点数。例如 `div 7.0 2` 返回 `3.5`。

比较值时，Hugo 把数值相同的整数和浮点数视为相等。例如 `eq 1 1.0` 返回 `true`。字符串永不等于数字，因此 `eq "1" 1` 返回 `false`。

要把值从一种数据类型转换为另一种，请使用 [`cast.ToInt`](https://gohugo.io/functions/cast/toint/)、[`cast.ToFloat`](https://gohugo.io/functions/cast/tofloat/) 或 [`cast.ToString`](https://gohugo.io/functions/cast/tostring/) 函数：

```
{{ int "42" | add 1 }} → 43
{{ printf "%T" (string 42) }} → string
```

## 集合

集合用来容纳其它值。Hugo 使用这些集合数据类型：

| 数据类型 | 说明 | 示例 |
| --- | --- | --- |
| `[]any`、`[]string`、`[]int` | [切片](https://gohugo.io/quick-reference/glossary/#slice)，带序号的元素序列 | `slice "a" "b" "c"` |
| `map[string]any` | [映射](https://gohugo.io/quick-reference/glossary/#map)，无序的元素组，每个元素由唯一键索引 | `dict "a" 1 "b" 2` |

在数据类型中，`[]` 表示"……的切片"，`any` 表示元素可以是任意数据类型。例如 `[]string` 是字符串切片，`map[string]any` 是键为字符串、值可为任意数据类型的映射。`fmt.Printf` 函数会把 `any` 打印为 `interface {}`，所以 `map[string]any` 显示为 `map[string]interface {}`。

用 [`collections.Slice`](https://gohugo.io/functions/collections/slice/) 函数创建切片，用 [`collections.Dictionary`](https://gohugo.io/functions/collections/dictionary/) 函数创建映射。有些函数也会返回集合，例如 [`strings.Split`](https://gohugo.io/functions/strings/split/) 函数返回一个 `[]string` 值。

对映射做 range 遍历时，Hugo 按键排序元素：

```
{{ range $k, $v := dict "b" 2 "a" 1 }}
  {{ $k }}
{{ end }}
```

上面的示例会先渲染 `a`，再渲染 `b`。

映射的键区分大小写，只有一个例外：由 `Page` 或 `Site` 对象上的 [`Params`](https://gohugo.io/methods/page/params/) 方法返回的 `hmaps.Params` 数据类型，其键不区分大小写。

## 日期与时间

Hugo 使用这些数据类型表示日期和时间：

| 数据类型 | 说明 | 示例 |
| --- | --- | --- |
| `time.Time` | 一个时间点和位置，位置可以是[时区](https://gohugo.io/quick-reference/glossary/#time-zone)或固定的[时区偏移](https://gohugo.io/quick-reference/glossary/#time-zone-offset) | `time.AsTime "2023-10-15T13:18:50-07:00"` |
| `time.Duration` | 一个[时长](https://gohugo.io/quick-reference/glossary/#duration) | `time.ParseDuration "1h30m"` |

每个 `time.Time` 值都有一个位置，它决定了时区偏移。位置要么是时区（例如对不带偏移的日期由 [`timeZone`](https://gohugo.io/configuration/all/#timezone) 设置指定的时区，或传给 [`time.In`](https://gohugo.io/functions/time/in/) 函数的时区），要么是固定在单一偏移上的无名位置。从带偏移的日期/时间字符串创建的值可能具有无名位置，这会影响你用 [`time.Format`](https://gohugo.io/functions/time/format/) 函数格式化时显示的时区名称。

用 `time.Format` 函数格式化并[本地化](https://gohugo.io/quick-reference/glossary/#localization) `time.Time` 值，或对它使用任意[时间方法](https://gohugo.io/methods/time/)。用 [`compare.Eq`](https://gohugo.io/functions/compare/eq/)、[`compare.Ne`](https://gohugo.io/functions/compare/ne/)、[`compare.Lt`](https://gohugo.io/functions/compare/lt/)、[`compare.Le`](https://gohugo.io/functions/compare/le/)、[`compare.Gt`](https://gohugo.io/functions/compare/gt/) 和 [`compare.Ge`](https://gohugo.io/functions/compare/ge/) 函数比较两个 `time.Time` 值，或用 [`Equal`](https://gohugo.io/methods/time/equal/)、[`Before`](https://gohugo.io/methods/time/before/) 和 [`After`](https://gohugo.io/methods/time/after/) 方法比较。这些函数和方法比较的是值所代表的时间点，与时区无关。用一个 `time.Time` 值减去另一个的 [`Sub`](https://gohugo.io/methods/time/sub/) 方法返回一个 `time.Duration` 值。

并非所有日期都是 `time.Time` 值。*自定义日期*是你在 front matter 的 `params` 键下、以[自定义页面参数](https://gohugo.io/content-management/front-matter/#parameters)形式指定的日期/时间值。日期的数据类型取决于其来源：

| 来源 | 数据类型 |
| --- | --- |
| 四个预定义的 [front matter 日期](https://gohugo.io/content-management/front-matter/#dates) | `time.Time` |
| [`time.AsTime`](https://gohugo.io/functions/time/astime/)、`time.In` 和 [`time.Now`](https://gohugo.io/functions/time/now/) 函数 | `time.Time` |
| JSON 或 YAML front matter 中的自定义日期 | `string` |
| TOML front matter 中带引号的自定义日期 | `string` |
| TOML front matter 中不带引号、带时区偏移的自定义日期 | `time.Time` |
| TOML front matter 中不带引号、不带时区偏移的自定义日期 | `toml.LocalDate` 或 `toml.LocalDateTime` |

只有带时区偏移、且不带引号的 TOML 自定义日期才是 `time.Time` 值。要在时间方法中使用其它自定义日期，请用 `time.AsTime` 函数把它转换为 `time.Time` 值：

```
{{ printf "%T" .Params.eventDate }} → string
{{ printf "%T" (time.AsTime .Params.eventDate) }} → time.Time
```

## 真值与假值

当你把某个值用作条件时（例如在 [`if`](https://gohugo.io/functions/go-template/if/) 或 [`with`](https://gohugo.io/functions/go-template/with/) 语句中），Hugo 会把它求值为真（truthy）或假（falsy）。

假值是 `false`、`0`、任意 `nil` 指针或接口值、任意长度为零的数组、切片、映射或字符串，以及零值的 `time.Time`。

其它一切值都为真。

## safe 类型

当某个输出格式的 [`isPlainText`](https://gohugo.io/configuration/output-formats/#isplaintext) 设置为 `false` 时（`html` 输出格式默认如此），Hugo 在打印值时会做转义，使输出可安全用于 HTML。Hugo 如何转义某个值取决于你打印它的位置，如这些示例所示：

- 在 HTML 文本中，`<b>A & B</b>` 会变成 `&lt;b&gt;A &amp; B&lt;/b&gt;`。
- 在 `href` 这类 URL 属性中，scheme 不是 `http`、`https` 或 `mailto` 的 URL 会变成 `#ZgotmplZ`。
- 在 `script` 元素中，字符串会变成带引号的 JavaScript 字符串。

要防止 Hugo 拒绝或转义来自可信来源的值，请针对你打印它的位置把它声明为 safe。以下每种数据类型都在一种上下文中把值标记为安全：

| 数据类型 | 上下文 | 函数 |
| --- | --- | --- |
| `template.CSS` | `style` 元素或 `style` 属性 | [`safe.CSS`](https://gohugo.io/functions/safe/css/) |
| `template.HTML` | HTML 文本 | [`safe.HTML`](https://gohugo.io/functions/safe/html/) |
| `template.HTMLAttr` | HTML 标签中，代替属性名和值的位置 | [`safe.HTMLAttr`](https://gohugo.io/functions/safe/htmlattr/) |
| `template.JS` | `script` 元素或事件处理属性中，作为表达式 | [`safe.JS`](https://gohugo.io/functions/safe/js/) |
| `template.JSStr` | `script` 元素或事件处理属性中，作为字符串 | [`safe.JSStr`](https://gohugo.io/functions/safe/jsstr/) |
| `template.URL` | `href` 或 `src` 这类 URL 属性 | [`safe.URL`](https://gohugo.io/functions/safe/url/) |

值只在它自己的上下文中是安全的。例如，如果你在 `href` 属性中打印 `template.HTML` 值，Hugo 仍会转义它。

对于 safe 值，Hugo 仍会按周围环境的需要做转义。例如，如果你在 `style` 属性中打印 `template.CSS` 值，Hugo 会为该属性转义引号和 & 符号。如果你在 `href` 属性中打印 `template.URL` 值，Hugo 会编码 URL 中的空格和其它特殊字符。

只有当值来自可信来源时才声明为 safe，因为 Hugo 不会检查值中是否有不安全内容。有些函数和方法会返回 `template.HTML` 值，因此你不需要声明它们的值安全。例如 [`transform.Markdownify`](https://gohugo.io/functions/transform/markdownify/) 函数和 `Page` 对象上的 [`Content`](https://gohugo.io/methods/page/content/) 方法会返回 `template.HTML` 值，当 *partial* 模板输出格式的 `isPlainText` 为 `false` 时，[`partials.Include`](https://gohugo.io/functions/partials/include/) 函数也是如此。

当 `isPlainText` 为 `true` 时，Hugo 不转义值，这些数据类型也不起作用。

## Hugo 对象

[对象](https://gohugo.io/quick-reference/glossary/#object)是带有自身方法的值。以下是你最常使用的对象：

| 数据类型 | 说明 | 方法 |
| --- | --- | --- |
| `hmaps.Params` | 键不区分大小写的参数映射 | [`Params`](https://gohugo.io/methods/page/params/) |
| `navigation.Menu` | 菜单项集合 | [Menu](https://gohugo.io/methods/menu/) |
| `navigation.MenuEntry` | 一个菜单项 | [Menu entry](https://gohugo.io/methods/menu-entry/) |
| `page.OutputFormat` | 某个页面的输出格式 | [Output format](https://gohugo.io/methods/output-format/) |
| `page.Page` | 一个页面 | [Page](https://gohugo.io/methods/page/) |
| `page.Pager` | 分页列表页面的分页器 | [Pager](https://gohugo.io/methods/pager/) |
| `page.Pages` | 页面集合 | [Pages](https://gohugo.io/methods/pages/) |
| `page.PagesGroup` | 按共同值分组的页面集合 | [Group](07-page-collections/#分组) |
| `page.Site` | 一个站点 | [Site](https://gohugo.io/methods/site/) |
| `page.Taxonomy` | 一个分类法及其 term | [Taxonomy](https://gohugo.io/methods/taxonomy/) |
| `resource.Resource` | 一个[资源](https://gohugo.io/quick-reference/glossary/#resource)，例如图片或样式表 | [Resource](https://gohugo.io/methods/resource/) |
| `resource.Resources` | 资源集合 | [`Resources`](https://gohugo.io/methods/page/resources/) |
| `text.Position` | 文件中的位置 | [源码位置](#源码位置) |
| `time.Duration` | 一个[时长](https://gohugo.io/quick-reference/glossary/#duration) | [Duration](https://gohugo.io/methods/duration/) |
| `time.Time` | 一个日期和时间 | [Time](https://gohugo.io/methods/time/) |

对多数 Hugo 对象，`fmt.Printf` 函数会打印内部实现的名称而不是上表所示的数据类型。例如，对 `page.Page` 值它会打印 `*hugolib.pageState`。要判断某个值是页面、站点还是资源，请改用 [`reflect.IsPage`](https://gohugo.io/functions/reflect/ispage/)、[`reflect.IsSite`](https://gohugo.io/functions/reflect/issite/) 或 [`reflect.IsResource`](https://gohugo.io/functions/reflect/isresource/) 函数。

## 源码位置

`text.Position` 值表示文件中的位置，例如你在内容文件中调用短代码的位置，或某个 Markdown 元素开始的位置。`Shortcode` 对象上的 [`Position`](https://gohugo.io/methods/shortcode/position/) 方法返回 `text.Position` 值，每个[渲染钩子](https://gohugo.io/quick-reference/glossary/#render-hook)模板中的 `Position` 方法也是如此。计算位置可能开销较大，因此只在记录错误或警告时调用 `Position` 方法，以便告诉用户去何处修正问题。

当你打印 `text.Position` 值时，Hugo 使用 [`HUGO_FILE_LOG_FORMAT`](https://gohugo.io/configuration/introduction/#hugo_file_log_format) 环境变量来格式化它。没有该环境变量时，格式为 `":file::line::col"`，其中引号是格式的一部分：

```
{{ .Position }} → "/home/user/project/content/about.md:11:1"
```

如果你在可显示颜色的终端中构建项目，Hugo 还会在打印值外面包上终端颜色码。这些颜色码在错误和警告消息中很有用，但如果你把值渲染到页面上，它们会显示为多余字符。

在 `text.Position` 对象上使用这些方法：

`ColumnNumber`
:   （`int`）返回列号，从 1 开始。

`Filename`
:   （`string`）返回文件的绝对路径。

`IsValid`
:   （`bool`）报告该位置是否有效，即其行号是否大于 0。

`LineNumber`
:   （`int`）返回行号，从 1 开始。

`Offset`
:   （`int`）返回从文件开头算起的字节偏移，从 0 开始；偏移不可用时返回 `-1`。

要渲染位置而不带引号或终端颜色码，请自行格式化这些方法：

```
{{ with .Position }}
  {{ printf "%s:%d:%d" .Filename .LineNumber .ColumnNumber }} → /home/user/project/content/about.md:11:1
{{ end }}
```

## any

有些函数和方法页面把 `any` 标为返回的数据类型。这意味着数据类型取决于参数或上下文。例如 [`collections.Index`](https://gohugo.io/functions/collections/indexfunction/) 函数返回集合中的某个元素，因此结果的数据类型就是该元素的数据类型。

类似地，有些函数页面在函数返回切片、且切片数据类型取决于参数时，把 `[]any` 标为返回的数据类型。例如 [`collections.Where`](https://gohugo.io/functions/collections/where/) 函数在传入 `resource.Resources` 值时返回 `resource.Resources` 值。[`collections.Apply`](https://gohugo.io/functions/collections/apply/) 函数是个例外：无论参数如何，它总是返回 `[]any` 值。

---
