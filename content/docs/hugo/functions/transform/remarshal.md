---
title: "transform.Remarshal"
weight: 11
---

# transform.Remarshal

返回按指定格式序列化的数据字符串，其来源为序列化数据字符串或映射。

语法
:   transform.Remarshal FORMAT INPUT

返回值
:   string

## 用法

`transform.Remarshal` 函数返回按指定格式序列化的数据字符串，其来源为序列化数据字符串或映射。

`FORMAT` 必须是 `json`、`toml`、`yaml` 或 `xml` 之一。如果 `INPUT` 是序列化数据字符串，它必须是合法的 JSON、TOML、YAML 或 XML。

本函数主要是为 Hugo 文档站点服务的辅助工具，用于把配置与 front matter 示例转换为 JSON、TOML 和 YAML 格式。

它不是通用的格式转换器；如果 Hugo 文档站点的需要发生变化，它可能随时调整而不再另行通知。

## 示例

```
{{ $s := `
  baseURL = 'https://example.org/'
  locale = 'en-US'
  title = 'ABC Widgets'
`}}
<pre>{{ transform.Remarshal "json" $s }}</pre>
```

原始 HTML 输出：

```
<pre>{
   &#34;baseURL&#34;: &#34;https://example.org/&#34;,
   &#34;locale&#34;: &#34;en-US&#34;,
   &#34;title&#34;: &#34;ABC Widgets&#34;
}
</pre>
```

浏览器中的渲染结果：

```
{
   "baseURL": "https://example.org/",
   "locale": "en-US",
   "title": "ABC Widgets"
}
```

把映射转换为 YAML：

```
{{ $m := dict
  "a" "Hugo rocks!"
  "b" (dict "question" "What is 6x7?" "answer" 42)
  "c" (slice "foo" "bar")
}}
<pre>{{ transform.Remarshal "yaml" $m }}</pre>
```

原始 HTML 输出：

```
<pre>a: Hugo rocks!
b:
  answer: 42
  question: What is 6x7?
c:
- foo
- bar
</pre>
```

浏览器中的渲染结果：

```
a: Hugo rocks!
b:
  answer: 42
  question: What is 6x7?
c:
- foo
- bar
```
