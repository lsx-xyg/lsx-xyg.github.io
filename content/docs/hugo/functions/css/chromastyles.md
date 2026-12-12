---
title: "css.ChromaStyles"
weight: 2
---

# css.ChromaStyles

返回语法高亮器所需的 CSS 样式表。

语法
:   css.ChromaStyles OPTIONS

返回值
:   resource.Resource

## 用法

`css.ChromaStyles` 函数把语法高亮器所需的 CSS 样式表作为[资源](https://gohugo.io/quick-reference/glossary/#resource)返回。当 `noClasses` 选项为 `false` 时需要这份样式表——无论是项目配置中的[全局默认值](https://gohugo.io/configuration/markup/#noclasses)，还是在以下场景中覆盖该设置：

- [`highlight`](https://gohugo.io/shortcodes/highlight/) 短代码
- [`transform.Highlight`](https://gohugo.io/functions/transform/highlight/) 函数
- [`transform.HighlightCodeBlock`](https://gohugo.io/functions/transform/highlightcodeblock/) 函数
- Markdown 围栏代码块[信息串](https://gohugo.io/quick-reference/glossary/#info-string)中的高亮选项

Hugo 会把结果缓存在内存中，从而降低同一次构建中用相同选项多次调用该函数的开销。

## 选项

`css.ChromaStyles` 函数需要一个选项映射，其中 [`targetPath`](https://gohugo.io/functions/css/chromastyles/#targetpath) 是必填项，其余选项均可选。

`classDark`
:   （`string`）当 [`modeSelector`](https://gohugo.io/functions/css/chromastyles/#modeselector) 为 `true` 且 [`mode`](https://gohugo.io/functions/css/chromastyles/#mode) 为 `dark` 时，用于限定选择器范围的 CSS 类名。默认是 `dark`。

`classLight`
:   （`string`）当 [`modeSelector`](https://gohugo.io/functions/css/chromastyles/#modeselector) 为 `true` 且 [`mode`](https://gohugo.io/functions/css/chromastyles/#mode) 为 `light` 时，用于限定选择器范围的 CSS 类名。默认是 `light`。

`highlightStyle`
:   （`string`）高亮行的前景色与背景色，例如 `#fff000 bg:#000fff`。默认使用所选 [`style`](https://gohugo.io/functions/css/chromastyles/#style) 定义的颜色。

`lineNumbersInlineStyle`
:   （`string`）内联行号的前景色与背景色，例如 `#fff000 bg:#000fff`。默认使用所选 [`style`](https://gohugo.io/functions/css/chromastyles/#style) 定义的颜色。

`lineNumbersTableStyle`
:   （`string`）表格行号的前景色与背景色，例如 `#fff000 bg:#000fff`。默认使用所选 [`style`](https://gohugo.io/functions/css/chromastyles/#style) 定义的颜色。

`mode`
:   （`string`）颜色[模式](https://gohugo.io/quick-reference/syntax-highlighting-styles/#modes)，取值为 `light` 或 `dark`。所选样式必须支持该模式。若省略此选项，Hugo 使用该样式的默认模式。

`modeSelector`
:   （`bool`）是否把 CSS 选择器限定在顶层的模式类之下。例如 `light` 模式样式表会把选择器限定在 `.light` 下，生成 `.light .chroma` 而不是 `.chroma`。生成成对的浅色与深色样式表时，把此选项设为 `true`。默认是 `false`。

`omitClassComments`
:   （`bool`）是否省略生成样式表中的 CSS 类注释前缀。默认是 `false`。

`style`
:   （`string`）语法高亮样式。默认使用项目配置中的 [`style`](https://gohugo.io/configuration/markup/#style) 值。可用样式列表见[语法高亮样式](https://gohugo.io/quick-reference/syntax-highlighting-styles/)。

`targetPath`
:   （`string`）资源的目标路径，相对 `public` 目录。必填。

## 示例

以下示例分别生成单份样式表、成对的浅色与深色样式表，以及为站点添加主题切换器。

前两个示例在*基础*模板中用 [`partials.IncludeCached`](https://gohugo.io/functions/partials/includecached/) 函数调用该*局部*模板。两个示例都使用这份项目配置：

```
markup:
  highlight:
    noClasses: false
    style: github
```

```
[markup]
  [markup.highlight]
    noClasses = false
    style = 'github'
```

```
{
   "markup": {
      "highlight": {
         "noClasses": false,
         "style": "github"
      }
   }
}
```

### 单份样式表

使用项目配置中的 [`style`](https://gohugo.io/configuration/markup/#style) 值生成并引入样式表：

layouts/_partials/highlight.html

```
{{ $opts := dict "targetPath" "css/highlight.css" }}
{{ with css.ChromaStyles $opts }}
  <link rel="stylesheet" href="{{ .RelPermalink }}">
{{ end }}
```

### 浅色与深色样式表

为同时支持两种模式的样式生成并引入成对的浅色与深色样式表：

layouts/_partials/highlight.html

```
{{ $opts := dict
  "mode" "light"
  "targetPath" "css/highlight-light.css"
}}
{{ with css.ChromaStyles $opts }}
  <link rel="stylesheet" href="{{ .RelPermalink }}">
{{ end }}

{{ $opts := dict
  "mode" "dark"
  "modeSelector" true
  "targetPath" "css/highlight-dark.css"
}}
{{ with css.ChromaStyles $opts }}
  <link rel="stylesheet" href="{{ .RelPermalink }}">
{{ end }}
```

浅色样式表不带作用域，作为默认样式。深色样式表中的选择器被限定在 `dark` 类之下，因此只有根元素带有该类时其规则才生效。

### 主题切换器

本示例为站点添加带浅色、深色和跟随系统三个选项的主题切换器，并用 [`css.Build`](https://gohugo.io/functions/css/build/) 函数把生成的样式表打包进主 CSS 文件。

步骤 1
:   把以下内容加入项目配置：

```
markup:
  highlight:
    noClasses: false
    style: github
```

```
[markup]
  [markup.highlight]
    noClasses = false
    style = 'github'
```

```
{
   "markup": {
      "highlight": {
         "noClasses": false,
         "style": "github"
      }
   }
}
```

步骤 2
:   创建一个 CSS 入口文件，用 `@import` 语句引入生成的样式表，并为页面其余部分写好浅色与深色规则：

assets/css/main.css

```
@import "./highlight-light.css";
@import "./highlight-dark.css";

html {
  background-color: #fff;
  color: #000;
  color-scheme: light;
}

a {
  color: #00e;
}

html.dark {
  background-color: #000;
  color: #fff;
  color-scheme: dark;
}

html.dark a {
  color: #6af;
}
```

步骤 3
:   创建一个*局部*模板，用于生成样式表并把它们与 CSS 入口文件一起打包：

layouts/_partials/css.html

```
{{ $opts := dict
  "mode" "light"
  "targetPath" "css/highlight-light.css"
}}
{{ $highlightLight := css.ChromaStyles $opts }}

{{ $opts := dict
  "mode" "dark"
  "modeSelector" true
  "targetPath" "css/highlight-dark.css"
}}
{{ $highlightDark := css.ChromaStyles $opts }}

{{ with resources.Get "css/main.css" }}
  {{ $opts := dict
    "importContext" (slice $highlightLight $highlightDark)
    "minify" (cond hugo.IsDevelopment false true)
    "sourceMap" (cond hugo.IsDevelopment "linked" "none")
  }}
  {{ with . | css.Build $opts }}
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

`importContext` 选项使 `css.Build` 在解析 CSS 入口文件中的 `@import` 语句时能够找到生成的样式表。

步骤 4
:   创建一个 JavaScript 文件来控制主题切换器：手动选择会保存到本地存储，访客选择跟随系统时则遵循操作系统的偏好：

assets/js/main.js

```
const root = document.documentElement;
const fieldset = document.getElementById('theme-switcher');
const mq = window.matchMedia('(prefers-color-scheme: dark)');

const applyTheme = (theme) => {
  if (theme === 'dark') {
    root.classList.add('dark');
  } else if (theme === 'light') {
    root.classList.remove('dark');
  } else {
    root.classList.toggle('dark', mq.matches);
  }
  fieldset.querySelector(`input[value="${theme ?? 'system'}"]`).checked = true;
};

// Keep class in sync with system preference when no manual override is set.
mq.addEventListener('change', () => {
  if (!localStorage.getItem('theme')) {
    root.classList.toggle('dark', mq.matches);
  }
});

applyTheme(localStorage.getItem('theme'));

fieldset.addEventListener('change', (e) => {
  const next = e.target.value === 'system' ? null : e.target.value;
  if (next === null) {
    localStorage.removeItem('theme');
  } else {
    localStorage.setItem('theme', next);
  }
  applyTheme(next);
});
```

步骤 5
:   创建一个*局部*模板来处理 JavaScript：

layouts/_partials/js.html

```
{{ with resources.Get "js/main.js" }}
  {{ $opts := dict
    "minify" (cond hugo.IsDevelopment false true)
    "sourceMap" (cond hugo.IsDevelopment "linked" "none")
  }}
  {{ with . | js.Build $opts }}
    {{ if hugo.IsDevelopment }}
      <script defer src="{{ .RelPermalink }}"></script>
    {{ else }}
      {{ with . | fingerprint }}
        <script defer src="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous"></script>
      {{ end }}
    {{ end }}
  {{ end }}
{{ end }}
```

步骤 6
:   在*基础*模板中调用这两个*局部*模板，并添加切换器的标记。`head` 元素中的内联脚本会在浏览器首次绘制页面前应用主题，避免偏好深色主题的访客加载页面时闪出浅色内容：

layouts/baseof.html

```
<!DOCTYPE html>
<html lang="{{ site.Language.Locale }}">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{{ site.Title }}</title>
    <script>
      const theme = localStorage.getItem('theme');
      document.documentElement.classList.toggle('dark',
        theme === 'dark' ||
        (!theme && window.matchMedia('(prefers-color-scheme: dark)').matches));
    </script>
    {{ partialCached "css.html" . }}
    {{ partialCached "js.html" . }}
  </head>
  <body>
    <header>
      <fieldset id="theme-switcher">
        <legend>Color scheme</legend>
        <label><input type="radio" name="theme" value="light"> Light</label>
        <label><input type="radio" name="theme" value="dark"> Dark</label>
        <label><input type="radio" name="theme" value="system"> System</label>
      </fieldset>
    </header>
    <main>
      {{ block "main" . }}{{ end }}
    </main>
  </body>
</html>
```

步骤 7
:   在首页添加一个围栏代码块，验证配置是否生效：

content/_index.md

```go
func printGreeting(showGreeting bool) {
  if showGreeting {
    fmt.Println("Hello, World!")
  }
}
```
