---
title: "collections.D"
weight: 5
---

# collections.D

根据给定种子、数量和最大值，返回已排序且不重复的随机整数切片。

语法
:   collections.D SEED N HIGH

返回值
:   []int

## 用法

`collections.D` 函数使用给定的[种子](https://gohugo.io/quick-reference/glossary/#seed)值，在半开[区间](https://gohugo.io/quick-reference/glossary/#interval) `[0, HIGH)` 内返回已排序且不重复的随机整数切片。返回切片的元素个数为 `N` 与 `HIGH` 中较小者。函数使用 J. S. Vitter 的 [Method D](https://getkerf.wordpress.com/2016/03/30/the-best-algorithm-no-one-knows-about/) 算法进行顺序随机抽样。

每次以相同参数调用函数时，都会返回相同的整数。要得到不同的整数集合，请改变种子值。

若要从页面集合中随机选择页面，可以把返回的整数用作索引。这比使用 [`collections.Shuffle`](https://gohugo.io/functions/collections/shuffle/) 函数更快。

## 参数

`SEED`
:   （`int`）种子值，取值范围为闭区间 `[0, 2^64 - 1]`。可根据目标选择种子值：

    | 目标 | 种子示例 |
    | --- | --- |
    | 结果保持一致 | `42` |
    | 每次调用得到不同结果 | `int time.Now.UnixNano` |
    | 每天得到相同结果 | `time.Now.YearDay` |
    | 每个页面得到相同结果 | `hash.FNV32a .Path` |
    | 每个页面每天得到不同结果 | `hash.FNV32a (print .Path time.Now.YearDay)` |

`N`
:   （`int`）要返回的整数个数，取值范围为闭区间 `[0, 1000000]`。若 `N` 大于 `HIGH`，函数返回完整的已排序区间 `[0, HIGH)`。若 `N` 为零，函数返回空切片。

`HIGH`
:   （`int`）区间的独占上界，取值范围为闭区间 `[0, 1000000]`。若 `HIGH` 为零，函数返回空切片。

只要任意参数为负数，或 `N`、`HIGH` 大于 `1000000`，函数就会报错。

## 示例

种子值为 6：

```
{{ collections.D 6 7 42 }} → [4 9 10 20 22 24 41]
```

种子值为 2：

```
{{ collections.D 2 7 42 }} → [3 11 19 25 32 33 38]
```

`N` 大于 `HIGH`：

```
{{ collections.D 6 42 7 }} → [0 1 2 3 4 5 6]
```

把[一年中的第几天](https://gohugo.io/methods/time/yearday/)作为种子值，渲染五个随机页面的列表：

```
<ul>
  {{ $p := site.RegularPages }}
  {{ range collections.D time.Now.YearDay 5 ($p | len) }}
    {{ with (index $p .) }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  {{ end }}
</ul>
```
