---
title: "try"
weight: 15
---

# try

求值给定表达式后返回一个 TryValue 对象。

语法
:   try EXPR

返回值
:   TryValue

## 用法

`try` 函数求值给定表达式后返回一个 `TryValue` 对象。它是对 Go [`text/template`](https://pkg.go.dev/text/template) 包的非标准扩展，用于在模板内处理错误，类似其他编程语言中的 `try-catch` 结构。

如果表达式抛出错误，构建不会失败。此时 `TryValue` 对象中保存了该错误，你可以自行决定如何处理，例如记录一条警告。

在 `TryValue` 对象上使用以下方法：

`Err`
:   （`string`）返回表达式所抛错误的字符串表示；若表达式求值无错误，则返回 `nil`。

`Value`
:   （`any`）返回表达式的求值结果；若求值时发生错误，则返回 `nil`。

在接收 `TryValue` 对象的 `with` 块内，[上下文](https://gohugo.io/quick-reference/glossary/#context)就是该 `TryValue` 对象。要在块内访问[模板上下文](https://gohugo.io/templates/introduction/#template-context)，请使用 `$`。

## 示例

不用 `try` 函数时，数字除以零会抛出错误并导致构建失败：

```
{{ $x := 1 }}
{{ $y := 0 }}
{{ div $x $y }}
```

控制台输出：

```
ERROR error calling div: can't divide the value by 0
```

改为捕获错误并记录警告：

```
{{ $x := 1 }}
{{ $y := 0 }}
{{ with try (div $x $y) }}
  {{ with .Err }}
    {{ warnf "%s" . }}
  {{ else }}
    {{ printf "%v divided by %v equals %v" $x $y .Value }}
  {{ end }}
{{ end }}
```

控制台输出：

```
WARN error calling div: can't divide the value by 0
```

参数不会引发错误时：

```
{{ $x := 42 }}
{{ $y := 6 }}
{{ with try (div $x $y) }}
  {{ with .Err }}
    {{ warnf "%s" . }}
  {{ else }}
    {{ printf "%v divided by %v equals %v" $x $y .Value }}
  {{ end }}
{{ end }}
```

渲染输出：

```
42 divided by 6 equals 7
```

用 [`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/) 函数获取远程资源时处理错误——该函数在 HTTP 请求失败时会导致构建失败：

```
{{ $url := "https://broken-example.org/images/a.jpg" }}
{{ with try (resources.GetRemote $url) }}
  {{ with .Err }}
    {{ warnf "%s" . }}
  {{ else with .Value }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ else }}
    {{ warnf "Unable to get remote resource %q" $url }}
  {{ end }}
{{ end }}
```

Hugo 不把状态码为 404 的 HTTP 响应视为错误。此时 `resources.GetRemote` 函数返回 `nil`，因此示例在最后一个 `else` 分支中处理这种情况。
