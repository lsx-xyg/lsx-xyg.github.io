---
title: "strings.ReplacePairs"
weight: 17
---

# strings.ReplacePairs

返回给定字符串，用旧/新字符串对切片在一次扫描中完成多处替换。

语法
:   strings.ReplacePairs OLD NEW [OLD NEW ...] STRING

返回值
:   string

## 用法

`strings.ReplacePairs` 函数返回给定字符串，借助旧/新字符串对组成的切片在一次扫描中完成多处替换。字符串对可以逐个作为参数传入，也可以放在一个切片里传入。这种做法比依次调用 [`strings.Replace`](https://gohugo.io/functions/strings/replace/) 函数更快。

由于函数只扫描一遍字符串，替换不会被递归应用。当多个旧字符串都能在同一位置匹配时，函数应用第一个匹配。要删除某个子串，把字符串对中的新值设为空字符串。

### 边界情况

下表说明函数对各种输入情形的处理方式。

| 情形 | 结果 |
| --- | --- |
| 参数少于两个 | 报错 |
| 切片元素个数为奇数 | 报错 |
| 空切片 | 返回输入字符串 |
| 输入为空字符串 | 返回空字符串 |
| 旧字符串为空 | 返回输入字符串，新字符串被[交织](https://gohugo.io/quick-reference/glossary/#interleave)插入其中 |

### 性能

`strings.Replace` 与 `strings.ReplacePairs` 可以得到相同的结果，但处理数据的方式不同。选对函数能缩短 Hugo 构建项目的时间。

使用 `strings.Replace` 时，Hugo 从头到尾扫描文本以查找匹配。如果把三次替换串起来，Hugo 就要对整个字符串做三遍扫描。`strings.ReplacePairs` 函数只做一遍扫描，同时应用所有替换。

`strings.Replace` 做的是直接替换，而 `strings.ReplacePairs` 需要一个初始化步骤来准备单遍替换逻辑。Hugo 会按每一组字符串对把该逻辑缓存在内存中：首次调用时初始化并保存，后续调用则直接取出，跳过初始化。

文本越长、字符串对越多，`strings.ReplacePairs` 的效率优势越明显。选择函数时可参考以下情形：

- 对标题这类短字符串做单次替换，`strings.Replace` 足够高效。
- 要做多次替换，或处理长篇文章这类长字符串，`strings.ReplacePairs` 快得多。

对于约 8000 字符的文档（大致相当于一篇长文的长度），`strings.ReplacePairs` 在首次调用时就胜过连续五次 `strings.Replace`；一旦缓存建立，只要有两个或更多字符串对，它几乎总是更快的选择。

## 示例

```
{{ "aabbcc" | strings.ReplacePairs "a" "x" "b" "y" "c" "z" }} → xxyyzz
```

把字符串对作为单个切片传入：

```
{{ $pairs := slice
  "a" "x"
  "b" "y"
  "c" "z"
}}
{{ "aabbcc" | strings.ReplacePairs $pairs }} → xxyyzz
```

等价的连续调用 `strings.Replace`：

```
{{ $s := "aabbcc" }}
{{ $s = replace $s "a" "x" }}
{{ $s = replace $s "b" "y" }}
{{ $s = replace $s "c" "z" }}
{{ $s }} → xxyyzz
```

替换不会递归应用：

```
{{ $pairs := slice
  "a" "b"
  "b" "c"
}}
{{ "a" | strings.ReplacePairs $pairs }} → b
```

多个旧字符串在同一位置都能匹配：

```
{{ $pairs := slice
  "app" "pear"
  "apple" "orange"
}}
{{ "apple" | strings.ReplacePairs $pairs }} → pearle
```

删除子串：

```
{{ $pairs := slice "b" "" }}
{{ "abc" | strings.ReplacePairs $pairs }} → ac
```
