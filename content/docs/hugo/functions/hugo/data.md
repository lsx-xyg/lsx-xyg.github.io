---
title: "hugo.Data"
weight: 4
---

# hugo.Data

返回由 data 目录中的文件构成的数据结构。

语法
:   hugo.Data

返回值
:   map

## 用法

`hugo.Data` 函数返回由[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)中 `data` 目录下的文件构成的数据结构。支持的数据格式包括 JSON、TOML、YAML 和 XML。

每个子目录名和文件名（去掉扩展名）都会成为数据结构中的一个键。以[标识符](https://gohugo.io/quick-reference/glossary/#identifier)的形式[链式](https://gohugo.io/quick-reference/glossary/#chain)访问这些键即可取到数据。要访问不是合法标识符的键，例如含连字符的键，请使用 [`collections.Index`](https://gohugo.io/functions/collections/indexfunction/) 函数。

虽然 Hugo 可以用 [`transform.Unmarshal`](https://gohugo.io/functions/transform/unmarshal/) 函数[解析](https://gohugo.io/quick-reference/glossary/#unmarshal) CSV 文件，但不要把 CSV 文件放进 `data` 目录，因为本函数无法访问 CSV 文件内的数据。

## 示例

以下示例使用这个 `data` 目录：

```
data/
├── books/
│   ├── fiction.yaml
│   └── nonfiction.yaml
├── films.json
├── paintings.xml
└── sculptures.toml
```

`books` 目录包含这些数据文件：

data/books/fiction.yaml

```
- title: The Hunchback of Notre Dame
  author: Victor Hugo
  isbn: 978-0140443530
- title: Les Misérables
  author: Victor Hugo
  isbn: 978-0451419439
```

data/books/nonfiction.yaml

```
- title: The Ancien Régime and the Revolution
  author: Alexis de Tocqueville
  isbn: 978-0141441641
- title: Interpreting the French Revolution
  author: François Furet
  isbn: 978-0521280495
```

列出每个类别下的书籍：

```
{{ range $category, $books := hugo.Data.books }}
  <p>{{ $category | title }}</p>
  <ul>
    {{ range $books }}
      <li>{{ .title }} ({{ .isbn }})</li>
    {{ end }}
  </ul>
{{ end }}
```

渲染输出：

```
<p>Fiction</p>
<ul>
  <li>The Hunchback of Notre Dame (978-0140443530)</li>
  <li>Les Misérables (978-0451419439)</li>
</ul>
<p>Nonfiction</p>
<ul>
  <li>The Ancien Régime and the Revolution (978-0141441641)</li>
  <li>Interpreting the French Revolution (978-0521280495)</li>
</ul>
```

按标题排序列出小说类书籍：

```
<ul>
  {{ range sort hugo.Data.books.fiction "title" }}
    <li>{{ .title }} ({{ .author }})</li>
  {{ end }}
</ul>
```

按 ISBN 查找一本小说：

```
{{ range where hugo.Data.books.fiction "isbn" "978-0140443530" }}
  <p>{{ .title }} ({{ .author }})</p>
{{ end }}
```

访问不是合法标识符的键：

```
{{ index hugo.Data.books "historical-fiction" }}
```
