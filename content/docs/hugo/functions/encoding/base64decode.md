---
title: "encoding.Base64Decode"
weight: 1
---

# encoding.Base64Decode

返回给定内容的 base64 解码结果。

语法
:   encoding.Base64Decode INPUT

返回值
:   string

别名
:   base64Decode

## 用法

`encoding.Base64Decode` 函数返回给定内容的 base64 解码结果。如果输入不是合法的 base64，函数会抛出错误。反向操作用 [`encoding.Base64Encode`](https://gohugo.io/functions/encoding/base64encode/) 函数。

可以用它解码 API 返回的内容。例如 GitHub 的 `https://api.github.com/repos/gohugoio/hugo/readme` 端点返回的响应中，就包含以 base64 编码的仓库 README 文件。

## 示例

```
{{ "SHVnbw==" | encoding.Base64Decode }} → Hugo
```

解码并渲染来自 GitHub API 的 README 文件：

```
{{ $url := "https://api.github.com/repos/gohugoio/hugo/readme" }}
{{ with try (resources.GetRemote $url) }}
  {{ with .Err }}
    {{ errorf "%s" . }}
  {{ else with .Value }}
    {{ with . | unmarshal }}
      {{ .content | encoding.Base64Decode | markdownify }}
    {{ end }}
  {{ else }}
    {{ errorf "Unable to get remote resource %q" $url }}
  {{ end }}
{{ end }}
```
