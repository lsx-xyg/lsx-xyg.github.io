---
title: "GroupByPublishDate"
---

# GroupByPublishDate

返回按发布日期分组、分组内降序排列的给定页面集合。

语法
:   PAGES.GroupByPublishDate LAYOUT [SORT]

返回值
:   page.PagesGroup

## 用法

按发布日期分组时，取值由你的[项目配置](https://gohugo.io/configuration/front-matter/#dates)决定，默认为 front matter 中的 `publishDate` 字段。

[布局字符串](https://gohugo.io/methods/pages/groupbypublishdate/#layout-string)的格式与 [`time.Format`](https://gohugo.io/functions/time/format/) 函数的布局字符串格式相同。生成的分组键会按语言和区域[本地化](https://gohugo.io/quick-reference/glossary/#localization)。

对于可选的排序顺序，指定 `asc` 表示升序，或 `desc` 表示降序。

按年月对内容分组：

```
{{ range .Pages.GroupByPublishDate "January 2006" }}
  <p>{{ .Key }}</p>
  <ul>
    {{ range .Pages }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```

按升序对分组排序：

```
{{ range .Pages.GroupByPublishDate "January 2006" "asc" }}
  <p>{{ .Key }}</p>
  <ul>
    {{ range .Pages }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```

每组内的页面也会按发布日期排序，升序还是降序取决于分组选项。要对每组内的页面排序，请使用某种排序方法。例如，按标题对每组内的页面排序：

```
{{ range .Pages.GroupByPublishDate "January 2006" }}
  <p>{{ .Key }}</p>
  <ul>
    {{ range .Pages.ByTitle }}
      <li><a href="{{ .RelPermalink }}">{{ .Title }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```

## 布局字符串

基于 [Go 的参考时间](https://pkg.go.dev/time#pkg-constants)格式化 `time.Time` 值：

```
Mon Jan 2 15:04:05 MST 2006
```

用这些组件构造一个布局字符串：

| 说明 | 有效组件 |
| --- | --- |
| 年 | `"2006" "06"` |
| 月 | `"Jan" "January" "01" "1"` |
| 星期 | `"Mon" "Monday"` |
| 月中的日 | `"2" "_2" "02"` |
| 年中的日 | `"__2" "002"` |
| 小时 | `"15" "3" "03"` |
| 分钟 | `"4" "04"` |
| 秒 | `"5" "05"` |
| 上午/下午标记 | `"PM"` |
| 时区缩写 | `"MST"` |
| 时区偏移 | `"-0700" "-07:00" "-07" "-070000" "-07:00:00"` |

把布局字符串中的符号替换为 `Z`，可在偏移量为零时打印 `Z` 而非偏移量。

| 说明 | 有效组件 |
| --- | --- |
| 时区偏移 | `"Z0700" "Z07:00" "Z07" "Z070000" "Z07:00:00"` |

```
{{ $t := "2023-01-27T23:44:58-08:00" }}
{{ $t = time.AsTime $t }}
{{ $t = $t.Format "Jan 02, 2006 3:04 PM Z07:00" }}

{{ $t }} → Jan 27, 2023 11:44 PM -08:00
```

`MST` 组件打印日期/时间的[时区](https://gohugo.io/quick-reference/glossary/#time-zone)缩写，如 `PST` 或 `CET`。如果日期/时间有[时区偏移](https://gohugo.io/quick-reference/glossary/#time-zone-offset)但没有时区，则该组件打印偏移量，如 `-0800`。由带偏移量的字符串创建的日期/时间是否有时区，可能取决于运行 Hugo 的系统时区。
