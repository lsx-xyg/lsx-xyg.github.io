---
title: "数据源"
weight: 19
---

# 数据源

使用本地和远程数据源来扩充或创建内容。

Hugo 可以访问并[反序列化](https://gohugo.io/quick-reference/glossary/#unmarshal)本地和远程数据源，包括 CSV、JSON、TOML、YAML 和 XML。使用这些数据来扩充现有内容或创建新内容。

数据源可以是 `data` 目录中的文件、[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)或[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

## Data 目录

项目根部的 `data` 目录可以包含一个或多个数据文件，可以是扁平结构或嵌套树。Hugo 合并这些数据文件以创建单一的数据结构，可通过 `Site` 对象上的 `Data` 方法访问。

Hugo 还会把[模块](https://gohugo.io/quick-reference/glossary/#module)（包括[主题](https://gohugo.io/quick-reference/glossary/#theme)）的 `data` 目录合并到这个单一数据结构中，其中项目根部的 `data` 目录优先。

Hugo 把合并后的数据结构读入内存，并在整个构建期间保留。对于不常访问的数据，应改用全局资源或页面资源。

模块作者可能希望为自己的数据文件设置命名空间以防止冲突。例如：

```
project/
└── data/
    └── mytheme/
        └── foo.json
```

不要把 CSV 文件放在 `data` 目录中。应把 CSV 文件作为页面资源、全局资源或远程资源来访问。

关于细节和示例，参见 [`hugo.Data`](https://gohugo.io/functions/hugo/data/) 函数的文档。

## 全局资源

使用 `resources.Get` 和 `transform.Unmarshal` 函数访问作为全局资源存在的数据文件。

关于细节和示例，参见 [`transform.Unmarshal` 的全局资源部分](https://gohugo.io/functions/transform/unmarshal/#global-resource)文档。

## 页面资源

结合使用 `Page` 对象上的 `Resources.Get` 方法和 `transform.Unmarshal` 函数，访问作为页面资源存在的数据文件。

关于细节和示例，参见 [`transform.Unmarshal` 的页面资源部分](https://gohugo.io/functions/transform/unmarshal/#page-resource)文档。

## 远程资源

使用 `resources.GetRemote` 和 `transform.Unmarshal` 函数访问远程数据。

关于细节和示例，参见 [`transform.Unmarshal` 的远程资源部分](https://gohugo.io/functions/transform/unmarshal/#remote-resource)文档。

## 扩充现有内容

使用数据源来扩充现有内容。例如，创建一个短代码，从全局 CSV 资源渲染一个 HTML 表格。

assets/pets.csv

```
"name","type","breed","age"
"Spot","dog","Collie","3"
"Felix","cat","Malicious","7"
```

content/example.md

```
{{</* csv-to-table "pets.csv" */>}}
```

layouts/\_shortcodes/csv-to-table.html

```
{{ with $file := .Get 0 }}
  {{ with resources.Get $file }}
    {{ with . | transform.Unmarshal }}
      <table>
        <thead>
          <tr>
            {{ range index . 0 }}
              <th>{{ . }}</th>
            {{ end }}
          </tr>
        </thead>
        <tbody>
          {{ range after 1 . }}
            <tr>
              {{ range . }}
                <td>{{ . }}</td>
              {{ end }}
            </tr>
          {{ end }}
        </tbody>
      </table>
    {{ end }}
  {{ else }}
    {{ errorf "The %q shortcode was unable to find %s. See %s" $.Name $file $.Position }}
  {{ end }}
{{ else }}
  {{ errorf "The %q shortcode requires one positional argument, the path to the CSV file relative to the assets directory. See %s" .Name .Position }}
{{ end }}
```

Hugo 将其渲染为：

| name | type | breed | age |
| --- | --- | --- | --- |
| Spot | dog | Collie | 3 |
| Felix | cat | Malicious | 7 |

## 创建新内容

使用[内容适配器](https://gohugo.io/content-management/content-adapters/)创建新内容。
