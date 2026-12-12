---
title: "openapi3.Unmarshal"
weight: 1
---

# openapi3.Unmarshal

把给定的 `RESOURCE` 反序列化为 OpenAPI Description。

语法
:   openapi3.Unmarshal RESOURCE [OPTIONS]

返回值
:   openapi3.OpenAPIDocument

## 用法

`openapi3.Unmarshal` 函数把给定的 `RESOURCE` 反序列化为 [OpenAPI Description](https://swagger.io/specification/#openapi-description)。该资源必须包含一份 [OpenAPI Document](https://swagger.io/specification/#openapi-document)，通常是 JSON 或 YAML 格式。

函数会解析所有外部引用（本地与远程），并把其内容并入返回值。对于全局资源，以斜杠（`/`）开头的本地引用路径相对于 `assets` 目录解析，其他本地引用路径相对于该全局资源所在目录解析；对于页面资源或远程资源，所有本地引用路径都相对于 `assets` 目录解析。解析远程引用时，函数会调用 [`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/) 函数，并传入你提供的 [`getremote`](https://gohugo.io/functions/openapi3/unmarshal/#getremote) 选项（如果有）。

函数用 [`getkin/kin-openapi`](https://pkg.go.dev/github.com/getkin/kin-openapi/openapi3) 包构造返回值。返回值中很多字段是结构体或指针而非映射，因此必须用访问器或其他方法来索引、遍历。例如 `Paths` 字段是指针，要遍历 API 路径需使用它的 `Map` 方法。

Hugo 会把结果缓存在内存中，从而降低一次构建中重复用相同资源与选项调用该函数的开销。

## 选项

`openapi3.Unmarshal` 函数接受一个选项映射。

`getremote`
:   自 v0.153.0 起可用
:   （`map`）获取远程外部引用时传给 `resources.GetRemote` 函数的选项。当远程服务器要求与首次请求相同的请求选项（例如 `Authorization` 请求头）时设置该项。

## 示例

反序列化全局资源：

```
{{ $api := "" }}
{{ with resources.Get "api/petstore.json" }}
  {{ $api = openapi3.Unmarshal . }}
{{ end }}
```

反序列化远程资源，并传入相同的请求选项以解析远程外部引用：

```
{{ $api := "" }}
{{ $url := "https://example.org/api/petstore.json" }}
{{ $opts := dict
  "headers" (dict "Authorization" "Bearer abcd")
}}
{{ with try (resources.GetRemote $url $opts) }}
  {{ with .Err }}
    {{ errorf "%s" . }}
  {{ else with .Value }}
    {{ $api = openapi3.Unmarshal . (dict "getremote" $opts) }}
  {{ else }}
    {{ errorf "Unable to get remote resource %q" $url }}
  {{ end }}
{{ end }}
```

查看数据结构：

```
<pre>{{ debug.Dump $api }}</pre>
```

列出每个 API 路径的 GET 与 POST 操作：

```
{{ range $path, $details := $api.Paths.Map }}
  <p>{{ $path }}</p>
  <dl>
    {{ with $details.Get }}
      <dt>GET</dt>
      <dd>{{ .Summary }}</dd>
    {{ end }}
    {{ with $details.Post }}
      <dt>POST</dt>
      <dd>{{ .Summary }}</dd>
    {{ end }}
  </dl>
{{ end }}
```

渲染结果：

```
<p>/pets</p>
<dl>
  <dt>GET</dt>
  <dd>List all pets</dd>
  <dt>POST</dt>
  <dd>Create a pet</dd>
</dl>
<p>/pets/{petId}</p>
<dl>
  <dt>GET</dt>
  <dd>Info for a specific pet</dd>
</dl>
```
