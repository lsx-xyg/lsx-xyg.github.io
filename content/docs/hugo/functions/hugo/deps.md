---
title: "hugo.Deps"
weight: 5
---

# hugo.Deps

返回项目所依赖的模块切片。

语法
:   hugo.Deps

返回值
:   []hugo.Dependency

## 用法

`hugo.Deps` 函数返回项目所依赖的[模块](https://gohugo.io/quick-reference/glossary/#module)切片，其中也包含主题。

对切片中的每个 `hugo.Dependency` 对象使用以下方法：

`Owner`
:   （`hugo.Dependency`）返回依赖树中第一个把该模块声明为依赖的模块，例如 `github.com/user/theme`。

`Path`
:   （`string`）返回模块路径，或 `themes` 目录下的路径，例如 `github.com/gohugoio/hugo-mod-jslibs-dist/popperjs/v2`。

`Replace`
:   （`hugo.Dependency`）返回替换当前依赖的那个依赖。

`Time`
:   （`time.Time`）返回该版本的创建时间，例如 `2022-02-13 15:11:28 +0000 UTC`。

`Vendor`
:   （`bool`）报告该依赖是否已 vendor。

`Version`
:   （`string`）返回模块版本，例如 `v2.21100.20000`。

## 示例

本示例渲染一个表格，列出每个依赖的拥有者、路径、版本、时间与 vendor 状态：

```
<table>
  <thead>
    <tr>
      <th scope="col">#</th>
      <th scope="col">Owner</th>
      <th scope="col">Path</th>
      <th scope="col">Version</th>
      <th scope="col">Time</th>
      <th scope="col">Vendor</th>
    </tr>
  </thead>
  <tbody>
    {{ range $index, $element := hugo.Deps }}
      <tr>
        <th scope="row">{{ add $index 1 }}</th>
        <td>{{ with $element.Owner }}{{ .Path }}{{ end }}</td>
        <td>
          {{ $element.Path }}
          {{ with $element.Replace }}
            => {{ .Path }}
          {{ end }}
        </td>
        <td>{{ $element.Version }}</td>
        <td>{{ with $element.Time }}{{ . }}{{ end }}</td>
        <td>{{ $element.Vendor }}</td>
      </tr>
    {{ end }}
  </tbody>
</table>
```
