---
title: "css.Build"
weight: 1
---

# css.Build

返回把给定 CSS 资源打包（并可转换、压缩）后得到的资源。

语法
:   css.Build [OPTIONS] RESOURCE
:   css.Build TARGETPATH RESOURCE

返回值
:   resource.Resource

## 用法

`css.Build` 函数返回把给定 CSS 资源打包后得到的资源，并可选地对结果做转换和压缩。它使用 [`evanw/esbuild`](https://github.com/evanw/esbuild) 包递归地把 `@import` 语句替换为被导入文件的内容。如果 `@import` 语句带有媒体查询、特性查询或级联层指派，函数会把导入的内容包进相应的 `@media`、`@supports` 或 `@layer` 规则。

可用以下选项进一步处理打包后的 CSS 代码：

- 设置 [`target`](https://gohugo.io/functions/css/build/#target) 选项，转换语法并为浏览器兼容性添加厂商前缀。
- 设置 [`minify`](https://gohugo.io/functions/css/build/#minify) 选项，压缩 CSS 代码。
- 设置 [`sourceMap`](https://gohugo.io/functions/css/build/#sourcemap) 选项，生成 source map。

除了选项映射，也可以把目标路径作为第一个参数传入，效果等同于设置 [`targetPath`](https://gohugo.io/functions/css/build/#targetpath) 选项。

### 导入路径

下文所述的路径同时适用于 `@import` 语句，以及用于图片和字体的 `url()` 函数式写法。

路径所引用的每个文件（包括图片、字体和样式表）都必须位于[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)的 `assets` 目录中，或者位于[文件系统访问](https://gohugo.io/functions/css/build/#file-system-access)所述允许位置中的 Node 包内。

#### assets 目录中的文件

要导入 `assets` 目录中的文件，可使用裸路径、相对路径或根相对路径。使用裸路径时，Hugo 先相对当前样式表查找，再相对 `assets` 目录查找。

assets/css/main.css

```
/* A bare path */
@import "variables.css";

/* A relative path */
@import "./theme.css";
@import "../layout.css";

/* A root-relative path */
@import "/css/grid.css";

/* A url() reference using the same resolution logic */
.logo { background: url("/images/logo.svg"); }
```

#### Node 包

要导入 Node 包，使用包名即可。Hugo 会读取包内的 `package.json` 文件来确定入口，具体见 [`mainFields`](https://gohugo.io/functions/css/build/#mainfields) 选项。

assets/css/main.css

```
@import "bootstrap";
```

#### Node 包中的文件

要导入 Node 包中的某个具体文件，请使用以包名开头的路径。

assets/css/main.css

```
@import "bootstrap/dist/css/bootstrap-grid.css";
```

### 产物

新增于 [v0.165.0](https://github.com/gohugoio/hugo/releases/tag/v0.165.0)

除了主输出，Hugo 在构建时还可能发布其他文件：

- `file` 加载器复制到输出目录的文件，例如字体和图片
- 当 [`sourceMap`](https://gohugo.io/functions/css/build/#sourcemap) 选项为 `external` 或 `linked` 时生成的 source map

要访问这些文件，在返回的资源上调用 [`Data`](https://gohugo.io/methods/resource/data/) 方法。得到的映射中含有 `Artifacts` 键，其值是一个切片，每个文件对应一个产物。对每个产物使用以下方法：

`MediaType`
:   （`media.Type`）返回文件的媒体类型。

`Permalink`
:   （`string`）返回文件的永久链接。

`RelPermalink`
:   （`string`）返回文件的相对永久链接。

### 文件系统访问

Hugo 把本函数可从 `assets` 目录之外导入的文件限制在 [`security.node.permissions.allowRead`](https://gohugo.io/configuration/security/#nodepermissionsallowread) 所列的路径内。默认是项目目录，包含其中的 `node_modules` 目录。要从其他位置导入文件（例如 monorepo 中上级目录的 `node_modules`），请把这些路径加入列表。

## 选项

`css.Build` 函数接受一个选项映射。

`charset`
:   新增于 [v0.168.0](https://github.com/gohugoio/hugo/releases/tag/v0.168.0)
:   （`string`）生成的 CSS 代码所用的[字符集](https://esbuild.github.io/api/#charset)，取值为 `ascii` 或 `utf8`。Hugo 会转义该字符集之外的字符。默认是 `ascii`。

`externals`
:   （`[]string`）要从打包中排除的[路径](https://esbuild.github.io/api/#external)切片。匹配到的 `@import` 语句在生成的 CSS 代码中保持原样。Hugo 匹配路径的方式取决于被导入文件的位置：

- 对于 `assets` 目录中的文件，路径必须与 `@import` 语句中的路径完全一致，例如 `./vendor/legacy.css`。
    - 对于 Node 包，路径可以是包名（例如 `bootstrap`），这会同时匹配该包内的所有文件；路径中也可以含一个 `*` 通配符，例如 `boot*`。

```
{{ $opts := dict "externals" (slice "./vendor/legacy.css" "bootstrap") }}
{{ $r := resources.Get "css/main.css" | css.Build $opts }}
```

`importContext`
:   新增于 [v0.165.0](https://github.com/gohugoio/hugo/releases/tag/v0.165.0)
:   （`resource.ResourceGetter`）在解析 `@import` 语句时使用的[资源获取器](https://gohugo.io/quick-reference/glossary/#resource-getter)。Hugo 先在这个上下文中查找，再回退到文件系统。上下文中的资源按相对 `assets` 目录的路径匹配。对于以 `./` 或 `../` 开头的路径，Hugo 相对发起导入的文件解析：例如 `assets/css/main.css` 中含有 `@import "./sub/theme.css"` 时，名为 `css/sub/theme.css` 的资源即可匹配。对于裸路径，Hugo 还会按原样再试一次，因此 `@import "sub/theme.css"` 可匹配名为 `sub/theme.css` 或 `css/sub/theme.css` 的资源。

`loaders`
:   （`map`）文件扩展名到[加载器类型](https://esbuild.github.io/api/#loader)的映射。加载器类型决定 Hugo 在打包时如何处理具有该扩展名的文件。此映射中的值会覆盖默认值，默认为：

- 对 `.css` 文件使用 `css` 加载器
    - 对扩展名为 `.avif`、`.gif`、`.jpeg`、`.jpg`、`.png`、`.svg` 或 `.webp` 的图片文件使用 `file` 加载器
    - 对扩展名为 `.eot`、`.otf`、`.ttf`、`.woff` 或 `.woff2` 的字体文件使用 `file` 加载器

若 `url()` 引用的文件扩展名不在此列（例如 `.ico`），构建会失败，除非你为该扩展名映射一个加载器。常用的加载器包括：

- `css`：把文件按 CSS 文件处理
    - `dataurl`：把文件以 data URL 形式内嵌进生成的 CSS 代码
    - `empty`：把引用替换为空的 `url()`
    - `file`：把文件复制到输出目录并重写 URL

```
{{ $opts := dict "loaders" (dict ".png" "dataurl" ".svg" "dataurl") }}
{{ $r := resources.Get "css/main.css" | css.Build $opts }}
```

`mainFields`
:   （`[]string`）`package.json` 文件中[字段名](https://esbuild.github.io/api/#main-fields)的优先级切片，用于确定 [Node.js](https://nodejs.org/en) 包的 CSS 入口。默认是 `["style", "main"]`。

当 `@import` 语句引用 Node 包时，Hugo 会读取 `package.json` 文件来查找样式表。若某个包用非标准字段定义 CSS 入口，可用本选项加以支持。

```
{{ $opts := dict "mainFields" (slice "css" "style" "main") }}
{{ $r := resources.Get "css/main.css" | css.Build $opts }}
```

`minify`
:   （`bool`）是否[压缩](https://esbuild.github.io/api/#minify)生成的 CSS 代码。默认是 `false`。

```
{{ $opts := dict "minify" true }}
{{ $r := resources.Get "css/main.css" | css.Build $opts }}
```

`sourceMap`
:   （`string`）要生成的 [source map](https://esbuild.github.io/api/#sourcemap) 类型，取值为 `external`、`inline`、`linked` 或 `none`。默认是 `none`。

```
{{ $opts := dict "sourceMap" "linked" }}
{{ $r := resources.Get "css/main.css" | css.Build $opts }}
```

`sourcesContent`
:   （`bool`）是否在 source map 中包含[源文件内容](https://esbuild.github.io/api/#sources-content)。默认是 `true`。

```
{{ $opts := dict "sourceMap" "linked" "sourcesContent" false }}
{{ $r := resources.Get "css/main.css" | css.Build $opts }}
```

`target`
:   （`string` 或 `[]string`）生成的 CSS 代码的[目标环境](https://esbuild.github.io/api/#target)。目标环境决定要做哪些语法转换、添加哪些厂商前缀。若未设置，Hugo 既不转换语法也不添加前缀。每个值由目标名加版本号组成，例如 `chrome115`。支持的目标包括 `chrome`、`edge`、`firefox`、`ie`、`ios`、`opera` 和 `safari`，目标名不区分大小写。若某个目标名缺少版本号，或所有值都不被识别，构建会失败；若切片中还有其他可识别的值，Hugo 会忽略无法识别的那个。

```
{{ $target := slice "chrome115" "edge115" "firefox116" "ios16.4" "safari16.4" }}
{{ $opts := dict "target" $target }}
{{ $r := resources.Get "css/main.css" | css.Build $opts }}
```

该目标环境与截至 2026 年 3 月 [Browserslist](https://browsersl.ist) 中 “baseline widely available” 查询所覆盖的桌面与 iOS 浏览器一致。

`targetPath`
:   （`string`）资源的目标路径，相对 `public` 目录。若未设置，默认使用该资源的原始路径，扩展名改为 `.css`。

```
{{ $opts := dict "targetPath" "css/styles.css" }}
{{ $r := resources.Get "css/main.css" | css.Build $opts }}
```

`vars`
:   新增于 [v0.160.0](https://github.com/gohugoio/hugo/releases/tag/v0.160.0)
:   （`map`）用于生成 CSS 变量的键值映射。当 `css.Build` 函数在 `@import` 语句中发现 `hugo:vars` 内部标识符时，会把这些变量注入样式表。

```
{{ $vars := dict
  "font-family" "\"Times New Roman\", Times, serif"
  "font-size" "24px"
  "primary-color" "blue"
}}
{{ $opts := dict "vars" $vars }}
{{ $r := resources.Get "css/main.css" | css.Build $opts }}
```

在样式表中导入 `hugo:vars` 标识符，即可用标准 CSS 变量语法访问这些值：

```
@import 'hugo:vars';

.element {
  color: var(--primary-color);
  font-family: var(--font-family);
  font-size: var(--font-size);
}
```

上面的写法产生的输出等价于：

```
:root {
  --font-family:
    "Times New Roman",
    Times,
    serif;
  --font-size: 24px;
  --primary-color: blue;
}

.element {
  color: var(--primary-color);
  font-family: var(--font-family);
  font-size: var(--font-size);
}
```

新增于 [v0.161.0](https://github.com/gohugoio/hugo/releases/tag/v0.161.0)

映射中可以包含嵌套映射。Hugo 把每个嵌套映射暴露为独立的 `hugo:vars/<name>` 命名空间，其中 `<name>` 是嵌套映射的键转为小写的结果。顶层的标量值与嵌套映射彼此独立：`@import "hugo:vars"` 只包含顶层的标量值，`@import "hugo:vars/<name>"` 只包含指定嵌套映射中的标量值。

```
{{ $vars := dict
  "font-family" "\"Times New Roman\", Times, serif"
  "font-size" "24px"
  "primary-color" "blue"
  "mobile" (dict
    "font-size" "12px"
    "primary-color" "red"
  )
}}
{{ $opts := dict "vars" $vars }}
{{ $r := resources.Get "css/main.css" | css.Build $opts }}
```

嵌套导入遵循与其他 `@import` 语句相同的规则，因此可以给 `hugo:vars/<name>` 导入加上媒体查询、特性查询或级联层指派：

```
@import 'hugo:vars';
@import 'hugo:vars/mobile' (max-width: 650px);

body {
  background-color: var(--primary-color);
  font-family: var(--font-family);
}
```

上面的写法产生的输出等价于：

```
:root {
  --font-family:
    "Times New Roman",
    Times,
    serif;
  --font-size: 24px;
  --primary-color: blue;
}

@media (max-width: 650px) {
  :root {
    --font-size: 12px;
    --primary-color: red;
  }
}

body {
  background-color: var(--primary-color);
  font-family: var(--font-family);
}
```

在项目配置中用 `vars` 选项设置 CSS 变量：

```
params:
  theme:
    style:
      font-family: '"Times New Roman", Times, serif'
      font-size: 24px
      mobile:
        font-size: 12px
        primary-color: red
      primary-color: blue
```

```
[params]
  [params.theme]
    [params.theme.style]
      font-family = '"Times New Roman", Times, serif'
      font-size = '24px'
      primary-color = 'blue'
      [params.theme.style.mobile]
        font-size = '12px'
        primary-color = 'red'
```

```
{
   "params": {
      "theme": {
         "style": {
            "font-family": "\"Times New Roman\", Times, serif",
            "font-size": "24px",
            "mobile": {
               "font-size": "12px",
               "primary-color": "red"
            },
            "primary-color": "blue"
         }
      }
   }
}
```

然后把配置值传给 `css.Build` 函数：

```
{{ $opts := dict "vars" site.Params.theme.style }}
{{ $r := resources.Get "css/main.css" | css.Build $opts }}
```

用 [`css.Quoted`](https://gohugo.io/functions/css/quoted/) 函数可把某个值当作带引号的字符串，最常用于 `font-family` 名称或 `content` 属性。

也可以用 `vars` 选项把 [CSS 变量注入](https://gohugo.io/functions/css/tailwindcss/#inject-css-variables)到由 Tailwind CSS 处理的样式表中。

## 示例

以下示例打包被导入的文件、应用若干选项，并为构建发布的字体文件渲染 preload 链接。

### 打包被导入的文件

本示例把 `@import` 语句引用的本地文件打包成单个资源：

```
assets/
└── css/
    ├── components/
    │   ├── a.css
    │   └── b.css
    └── main.css
```

CSS 入口文件：

assets/css/main.css

```
@import url('https://cdn.jsdelivr.net/npm/the-new-css-reset/css/reset.min.css');

@import './components/a.css';
@import './components/b.css';

.c { color: blue; }
```

被导入的文件：

assets/css/components/a.css

```
.a { color: red; }
```

assets/css/components/b.css

```
.b { color: green; }
```

用于处理 CSS 的*局部*模板：

layouts/_partials/css.html

```
{{ with resources.Get "css/main.css" | css.Build }}
  {{ if hugo.IsDevelopment }}
    <link rel="stylesheet" href="{{ .RelPermalink }}">
  {{ else }}
    {{ with . | fingerprint }}
      <link rel="stylesheet" href="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous">
    {{ end }}
  {{ end }}
{{ end }}
```

在*基础*模板中调用该*局部*模板：

layouts/baseof.html

```
{{ partialCached "css.html" . }}
```

开发环境下生成的 CSS 代码，其中外部 URL 导入保持不变：

public/css/main.css

```
@import "https://cdn.jsdelivr.net/npm/the-new-css-reset/css/reset.min.css";

/* ns-hugo-imp:/home/user/project/assets/css/components/a.css */
.a {
  color: red;
}

/* ns-hugo-imp:/home/user/project/assets/css/components/b.css */
.b {
  color: green;
}

/* <stdin> */
.c {
  color: blue;
}
```

除非把 [`minify`](https://gohugo.io/functions/css/build/#minify) 选项设为 `true`，否则生成的 CSS 代码会在每个源文件内容前加一段注释。被导入文件的注释中含有它在构建机器上的绝对路径。生产环境中，`fingerprint` 函数会给文件名加上哈希，例如 `main.5913efb7…841b.css`。

### 打包、转换与压缩

本示例用若干[选项](https://gohugo.io/functions/css/build/#options)打包、转换并压缩 CSS 代码：

layouts/_partials/css.html

```
{{ with resources.Get "css/main.css" }}
  {{ $opts := dict
    "loaders" (dict ".png" "dataurl" ".svg" "dataurl")
    "minify" (cond hugo.IsDevelopment false true)
    "sourceMap" (cond hugo.IsDevelopment "linked" "none")
    "target" (slice "chrome115" "edge115" "firefox116" "ios16.4" "safari16.4")
    "targetPath" "css/styles.css"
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

使用这些选项后，Hugo 会：

- 把 PNG 与 SVG 图片以 data URL 形式内嵌进生成的 CSS 代码
- 在生产环境压缩输出，开发环境不压缩
- 在开发环境生成链接型 source map，生产环境不生成
- 转换语法以兼容目标浏览器版本
- 添加厂商前缀以兼容目标浏览器版本
- 把生成的 CSS 代码发布到 `css/styles.css`
- 在生产环境添加 SRI 哈希，并把文件哈希插入文件名

### 为字体渲染 preload 链接

本示例为构建发布的每个字体文件渲染 preload 链接，用到了返回资源的[产物](https://gohugo.io/functions/css/build/#artifacts)：

layouts/_partials/css.html

```
{{ with resources.Get "css/main.css" }}
  {{ with . | css.Build }}
    {{ range .Data.Artifacts }}
      {{ if eq .MediaType.MainType "font" }}
        <link rel="preload" href="{{ .RelPermalink }}" as="font" type="{{ .MediaType.Type }}" crossorigin>
      {{ end }}
    {{ end }}
    <link rel="stylesheet" href="{{ .RelPermalink }}">
  {{ end }}
{{ end }}
```
