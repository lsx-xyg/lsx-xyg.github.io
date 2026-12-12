---
title: "templates.Defer"
weight: 2
---

# templates.Defer

把模板块的执行推迟到 Hugo 渲染完所有站点与输出格式之后。

语法
:   templates.Defer OPTIONS

返回值
:   string

## 用法

`templates.Defer` 函数把模板块的执行推迟到 Hugo 渲染完所有站点与输出格式之后。当模板块依赖每个页面的渲染结果时使用它，例如需要读取 `hugo_stats.json` 文件的 CSS 处理。

用 `with` 语句调用该函数，并传入一个 `OPTIONS` 映射。Hugo 会在渲染结束后执行被包裹的代码块，并以其结果替换该调用。

被推迟的代码块与调用它的模板相互隔离：代码块外部定义的变量在块内不可用，块内的点（`.`）为 `nil`。要向块内传递数据，请使用 `data` 选项。

被推迟的代码块保留调用模板的[输出格式](https://gohugo.io/configuration/output-formats/)、[站点](https://gohugo.io/methods/page/site/)和[语言](https://gohugo.io/methods/site/language/)。例如 `site.Language.Name` 在块内外返回相同的值。

不要在通过 `partials.IncludeCached` 函数调用的局部模板中调用该函数。这一限制具有传递性：如果 `partials.IncludeCached` 调用的局部模板又调用了 `templates.Defer`，构建会失败。在短代码或渲染钩子模板中调用该函数也可能导致不可预期的结果。

## 选项

`key`
:   （`string`）用于标识被推迟代码块的键。Hugo 对「键 + 代码块内容」的每个唯一组合只执行一次。不设键时，Hugo 会为每次调用执行一次，对 CSS、JavaScript 这类共享资源来说效率很低。

`data`
:   （`any`）传给被推迟代码块的数据，在块内可通过点（`.`）和 `$` 访问。

## 示例

下列示例用 `data` 选项把当前页传入被推迟的代码块，并说明代码块会保留调用模板的语言：

```
Language outside: {{ site.Language.Name }}
Page outside: {{ .RelPermalink }}
{{ $data := dict "page" . }}
{{ with (templates.Defer (dict "data" $data)) }}
  Language inside: {{ site.Language.Name }}
  Page inside: {{ .page.RelPermalink }}
{{ end }}
```

下列示例把 CSS 处理推迟到 Hugo 渲染完所有页面之后。

### 处理 Tailwind CSS

[`css.TailwindCSS`](https://gohugo.io/functions/css/tailwindcss/) 函数会读取 [`hugo_stats.json`](https://gohugo.io/configuration/build/) 文件，以确定页面上用到了哪些类名和其他 HTML 标识符。该文件由 Hugo 在渲染完所有页面后写出，因此必须推迟 CSS 处理：

layouts/baseof.html

```
<head>
  {{ with (templates.Defer (dict "key" "global")) }}
    {{ partial "css.html" . }}
  {{ end }}
</head>
```

layouts/\_partials/css.html

```
{{ with resources.Get "css/main.css" }}
  {{ $opts := dict "minify" (not hugo.IsDevelopment) }}
  {{ with . | css.TailwindCSS $opts }}
    {{ if hugo.IsDevelopment }}
      <link rel="stylesheet" href="{{ .RelPermalink }}">
    {{ else }}
      {{ with . | fingerprint }}
        <link rel="stylesheet" href="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous">
      {{ end }}
    {{ end }}
  {{ end }}
{{ end }}
```

配置项目，使其在运行 `hugo server` 时于 `hugo_stats.json` 文件变化后重新构建 CSS：

```
build:
  buildStats:
    enable: true
  cachebusters:
  - source: 'assets/notwatching/hugo_stats\.json'
    target: css
  - source: '(postcss|tailwind)\.config\.js'
    target: css
module:
  mounts:
  - source: assets
    target: assets
  - disableWatch: true
    source: hugo_stats.json
    target: assets/notwatching/hugo_stats.json
```

```
[build]
  [build.buildStats]
    enable = true
  [[build.cachebusters]]
    source = 'assets/notwatching/hugo_stats\.json'
    target = 'css'
  [[build.cachebusters]]
    source = '(postcss|tailwind)\.config\.js'
    target = 'css'
[module]
  [[module.mounts]]
    source = 'assets'
    target = 'assets'
  [[module.mounts]]
    disableWatch = true
    source = 'hugo_stats.json'
    target = 'assets/notwatching/hugo_stats.json'
```

```
{
   "build": {
      "buildStats": {
         "enable": true
      },
      "cachebusters": [
         {
            "source": "assets/notwatching/hugo_stats\\.json",
            "target": "css"
         },
         {
            "source": "(postcss|tailwind)\\.config\\.js",
            "target": "css"
         }
      ]
   },
   "module": {
      "mounts": [
         {
            "source": "assets",
            "target": "assets"
         },
         {
            "disableWatch": true,
            "source": "hugo_stats.json",
            "target": "assets/notwatching/hugo_stats.json"
         }
      ]
   }
}
```

### 移除未使用的 CSS

在[第 4 步](https://gohugo.io/functions/templates/defer/#step-4)中创建的 `postcss.config.mjs` 文件，指示 [`PurgeCSS`](https://github.com/FullHuman/purgecss) 插件在 [`css.PostCSS`](https://gohugo.io/functions/css/postcss/) 函数运行时读取 `hugo_stats.json` 文件。该文件由 Hugo 在渲染完所有页面后写出，因此必须推迟 CSS 处理。

第 1 步
:   安装 [Node.js](https://nodejs.org/en)。

第 2 步
:   在项目根目录安装所需的 Node 包：

```
npm i -D postcss postcss-cli autoprefixer @fullhuman/postcss-purgecss
```

第 3 步
:   在项目配置中启用 `hugo_stats.json` 文件的生成。若只想在生产构建时生成该文件，请把这项设置放在 [`config/production`](https://gohugo.io/configuration/introduction/#configuration-directory) 目录中。

```
build:
  buildStats:
    enable: true
```

```
[build]
  [build.buildStats]
    enable = true
```

```
{
   "build": {
      "buildStats": {
         "enable": true
      }
   }
}
```

第 4 步
:   在项目根目录为 `PurgeCSS` 和 `autoprefixer` 插件创建配置文件：

postcss.config.mjs

```
import autoprefixer from 'autoprefixer';
import purgeCSSPlugin from '@fullhuman/postcss-purgecss';

const purgecss = purgeCSSPlugin({
  content: ['./hugo_stats.json'],
  defaultExtractor: content => {
    const els = JSON.parse(content).htmlElements;
    return [
      ...(els.tags || []),
      ...(els.classes || []),
      ...(els.ids || []),
    ];
  },
  // https://purgecss.com/safelisting.html
  safelist: []
});

export default {
  plugins: [
    process.env.HUGO_ENVIRONMENT !== 'development' ? purgecss : null,
    autoprefixer,
  ]
};
```

第 5 步
:   把 CSS 文件放在 `assets/css` 目录中。

第 6 步
:   推迟 CSS 处理，直到 Hugo 渲染完所有页面：

layouts/baseof.html

```
<head>
  {{ with (templates.Defer (dict "key" "global")) }}
    {{ partial "css.html" . }}
  {{ end }}
</head>
```

layouts/\_partials/css.html

```
{{ with resources.Get "css/main.css" }}
  {{ if hugo.IsDevelopment }}
    <link rel="stylesheet" href="{{ .RelPermalink }}">
  {{ else }}
    {{ with . | postCSS | minify | fingerprint }}
      <link rel="stylesheet" href="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous">
    {{ end }}
  {{ end }}
{{ end }}
```
