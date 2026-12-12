---
title: "js.Build"
weight: 3
---

# js.Build

打包、转译、摇树优化并压缩给定的 JavaScript 资源，返回处理后的资源。

语法
:   js.Build [OPTIONS] RESOURCE
:   js.Build TARGETPATH RESOURCE

返回值
:   resource.Resource

## 用法

`js.Build` 函数对给定的 JavaScript 资源做打包、转译、摇树优化和压缩，并返回生成的资源。它用 [`evanw/esbuild`](https://github.com/evanw/esbuild) 包递归地把 `import` 语句替换为被导入的代码，并移除包中未使用的代码。该函数接受 JavaScript、TypeScript、JSX 和 TSX 资源，返回 JavaScript 资源。

可以用下列选项对打包后的 JavaScript 代码做进一步处理：

- 设置 [`target`](https://gohugo.io/functions/js/build/#target) 选项，转换语法以兼容目标浏览器。
- 设置 [`minify`](https://gohugo.io/functions/js/build/#minify) 选项，压缩 JavaScript 代码。
- 设置 [`sourceMap`](https://gohugo.io/functions/js/build/#sourcemap) 选项，生成 source map。

你也可以不用选项映射，而是把目标路径作为第一个参数传入，效果等同于设置 [`targetPath`](https://gohugo.io/functions/js/build/#targetpath) 选项。

### 导入路径

每个被导入的文件都必须位于[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)的 `assets` 目录中，或位于[文件系统访问](https://gohugo.io/functions/js/build/#file-system-access)所述的允许位置内的 Node 包中。

#### assets 目录中的文件

要导入 `assets` 目录中的文件，可以使用裸路径、相对路径或根相对路径。使用相对路径时，Hugo 相对于当前文件搜索；使用裸路径或根相对路径时，Hugo 先相对于 `assets` 目录搜索，再回退到 Node 包。

JavaScript、TypeScript、JSX 和 TSX 文件可以省略扩展名。如果路径指向目录，Hugo 会导入该目录下的 `index` 文件。其他文件（例如 JSON 和 CSS 文件）必须写明扩展名。

assets/js/main.js

```
// A bare path
import { hello } from 'js/lib/hello';

// A relative path
import { util } from './util';
import { config } from '../config';

// A root-relative path
import { grid } from '/js/grid.js';

// A directory containing an index.js, index.ts, index.jsx, or index.tsx file
import { greet } from 'js/lib';

// A JSON file
import data from 'js/data.json';
```

当某次导入解析到某个模块 `assets` 目录中的文件时，Hugo 会在你项目的 `assets` 目录中写一个 `jsconfig.json` 文件。该文件建立导入路径映射，便于代码编辑器解析。若不想让 Hugo 写这个文件，可在项目配置中把 [`noJSConfigInAssets`](https://gohugo.io/configuration/build/#nojsconfiginassets) 设为 `true`。

#### Node 包

要导入 Node 包，使用包名即可。构建项目前先运行 `npm install` 安装该包。Hugo 会读取包中的 `package.json` 文件来查找入口，规则见 [`mainFields`](https://gohugo.io/functions/js/build/#mainfields) 选项。

assets/js/main.js

```
import * as React from 'react';
```

如果你开发的模块依赖 Node 包，请用 [`hugo mod npm pack`](https://gohugo.io/commands/hugo_mod_npm_pack/) 命令把项目及其各模块的 npm 依赖汇总起来。

#### Node 包中的文件

要导入 Node 包中的某个具体文件，使用以包名开头的路径。

assets/js/main.js

```
import * as ReactDOM from 'react-dom/client';
```

### 产物

自 v0.165.0 起可用。

除主输出文件之外，Hugo 还可能在构建中发布其他文件：

- 由 `file` 加载器复制到输出目录的文件，例如字体和图片
- source map，当 [`sourceMap`](https://gohugo.io/functions/js/build/#sourcemap) 选项为 `external` 或 `linked` 时

要访问这些文件，在返回的资源上调用 [`Data`](https://gohugo.io/methods/resource/data/) 方法。得到的映射中含 `Artifacts` 键，其值为切片，每个文件对应一个产物。每个产物上有下列方法：

`MediaType`
:   （`media.Type`）返回该文件的媒体类型。

`Permalink`
:   （`string`）返回该文件的永久链接。

`RelPermalink`
:   （`string`）返回该文件的相对永久链接。

### 文件系统访问

该函数从 `assets` 目录之外可导入的文件，受限于 [`security.node.permissions.allowRead`](https://gohugo.io/configuration/security/#nodepermissionsallowread) 中的路径。默认是项目目录（含其 `node_modules` 目录）。要从其他位置导入文件，例如 monorepo 中上级目录的 `node_modules`，请把这些路径加入列表。

## 选项

`js.Build` 函数接受一个选项映射。

`format`
:   （`string`）[输出格式](https://esbuild.github.io/api/#format)，取 `cjs`、`esm`、`iife` 之一。默认 `iife`，即立即调用的函数表达式，适合放进 `script` 元素。

`importContext`
:   自 v0.165.0 起可用
:   （`resource.ResourceGetter`）解析 `import` 语句时使用的[资源获取器](https://gohugo.io/quick-reference/glossary/#resource-getter)。Hugo 会先按语句中书写的路径在这个上下文中查找，再回退到文件系统。

`targetPath`
:   （`string`）资源的目标路径，相对于 `public` 目录。未设置时，目标路径默认为资源原路径，扩展名改为 `.js`。

```
{{ $opts := dict "targetPath" "js/bundle.js" }}
{{ $r := resources.Get "js/main.ts" | js.Build $opts }}
```

`charset`
:   自 v0.168.0 起可用
:   （`string`）生成的 JavaScript 代码的[字符集](https://esbuild.github.io/api/#charset)，取 `ascii` 或 `utf8`。Hugo 会转义该字符集之外的字符。默认 `ascii`。

`defines`
:   （`map`）从[全局标识符](https://esbuild.github.io/api/#define)到常量表达式的映射。Hugo 会把每个键替换为对应的值。每个值都是 JavaScript 表达式，所以字符串值要加引号。

```
{{ $opts := dict "defines" (dict "process.env.NODE_ENV" `"production"`) }}
```

`drop`
:   自 v0.144.0 起可用
:   （`string`）构建前要从源码中[移除](https://esbuild.github.io/api/#drop)的语句类型，取 `console` 或 `debugger`。

```
{{ $opts := dict "drop" "console" }}
```

`externals`
:   （`[]string`）不参与打包的[路径](https://esbuild.github.io/api/#external)切片。Hugo 会在生成的 JavaScript 代码中原样保留匹配的 `import` 语句。匹配方式取决于被导入文件的位置：

- 对于 `assets` 目录中的文件，路径必须与 `import` 语句中的路径完全一致，例如 `./lib/util.js`。
    - 对于 Node 包，路径可以是包名（例如 `react`），这同时匹配该包内的所有文件；也可以包含一个 `*` 通配符，例如 `react*`。

```
{{ $opts := dict "externals" (slice "./lib/util.js" "react") }}
```

`inject`
:   （`[]string`）要[注入](https://esbuild.github.io/api/#inject)生成的 JavaScript 代码的[文件](https://esbuild.github.io/api/#inject)切片。Hugo 会把对这些文件所导出全局变量的每次引用替换为对该文件的导入。路径相对于 `assets` 目录。

```
{{ $opts := dict "inject" (slice "js/shims/process.js") }}
```

`JSX`
:   （`string`）如何处理 [JSX 语法](https://esbuild.github.io/api/#jsx)，取 `automatic`、`preserve`、`transform` 之一。默认 `transform`。

- `automatic`：把 JSX 转换为函数调用，并自动导入所需的辅助函数。这要求 React 17 及以上版本，或由 `JSXImportSource` 选项指定的库。
    - `preserve`：在生成的 JavaScript 代码中保留 JSX 语法。
    - `transform`：把 JSX 转换为对 `JSXFactory` 与 `JSXFragment` 选项所设函数的调用。

`JSXFactory`
:   （`string`）当 `JSX` 选项为 `transform` 时，每个 JSX 元素要[调用的函数](https://esbuild.github.io/api/#jsx-factory)。默认 `React.createElement`。

`JSXFragment`
:   （`string`）当 `JSX` 选项为 `transform` 时，每个 JSX 片段要[调用的函数](https://esbuild.github.io/api/#jsx-fragment)。默认 `React.Fragment`。

用 `JSXFactory` 与 `JSXFragment` 选项可以使用 React 之外的 JSX 库：

```
{{ $opts := dict "JSXFactory" "h" "JSXFragment" "Fragment" }}
```

`JSXImportSource`
:   （`string`）当 `JSX` 选项为 `automatic` 时，从中导入 JSX 辅助函数的[库](https://esbuild.github.io/api/#jsx-import-source)。需用 npm 安装该库。默认 `react`。

用 `JSX` 与 `JSXImportSource` 选项可以在不于每个文件中导入 `h` 与 `Fragment` 函数的情况下使用 Preact 组件：

```
{{ $opts := dict "JSX" "automatic" "JSXImportSource" "preact" }}
```

`loaders`
:   （`map`）从文件扩展名到[加载器类型](https://esbuild.github.io/api/#loader)的映射。加载器类型决定 Hugo 导入某个扩展名的文件时如何处理它。例如把 `.png` 映射到 `dataurl` 加载器，就能以 data URL 的形式导入 PNG 图片。可用的加载器类型有 `base64`、`binary`、`copy`、`css`、`dataurl`、`default`、`empty`、`file`、`global-css`、`js`、`json`、`jsx`、`local-css`、`none`、`text`、`ts` 和 `tsx`。`copy` 加载器与 `file` 加载器相同。

```
{{ $opts := dict "loaders" (dict ".png" "dataurl" ".svg" "text") }}
```

`mainFields`
:   （`[]string`）`package.json` 中用于确定 [Node.js](https://nodejs.org/en) 包入口的[字段名](https://esbuild.github.io/api/#main-fields)优先序列。默认值取决于 `platform` 选项；对 `browser` 平台，默认是 `["browser", "module", "main"]`。

```
{{ $opts := dict "mainFields" (slice "module" "main") }}
```

`minify`
:   （`bool`）是否[压缩](https://esbuild.github.io/api/#minify)生成的 JavaScript 代码。默认 `false`。

`params`
:   （`map` 或 `slice`）以 JSON 形式传给 JavaScript 代码的参数，从 `@params` 命名空间导入。适用于较小的数据集，例如配置项；数据集较大时，请把文件放在 `assets` 目录中再导入。

```
{{ $opts := dict "params" (dict "api" "https://example.org/api") }}
```

```
import * as params from '@params';

console.log(params.api);
```

`platform`
:   （`string`）生成的 JavaScript 代码运行的[平台](https://esbuild.github.io/api/#platform)，取 `browser`、`neutral`、`node` 之一。默认 `browser`。

`shims`
:   （`map`）从导入路径到替代文件的映射。每个键必须与 `import` 语句中的路径完全一致。文件路径相对于 `assets` 目录。例如生产环境用 shims 从 CDN 加载 React，开发环境则从 `node_modules` 目录打包 React：

```
{{ $opts := dict }}
{{ if hugo.IsProduction }}
  {{ $shims := dict "react" "js/shims/react.js" "react-dom/client" "js/shims/react-dom.js" }}
  {{ $opts = dict "shims" $shims }}
{{ end }}
```

每个 shim 文件导出 CDN 脚本所定义的全局变量：

assets/js/shims/react.js

```
module.exports = window.React;
```

assets/js/shims/react-dom.js

```
module.exports = window.ReactDOM;
```

有了这些 shims，同样的 `import` 语句在两种环境下都能工作：

```
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
```

`sourceMap`
:   （`string`）要生成的 [source map](https://esbuild.github.io/api/#sourcemap) 类型，取 `external`、`inline`、`linked`、`none` 之一。默认 `none`。对 `external` 与 `linked`，Hugo 会把 source map 发布在生成的 JavaScript 文件旁，并在文件名后加 `.map`；对 `linked`，Hugo 还会在生成的代码中加入一条 `sourceMappingURL` 注释。

`sourcesContent`
:   （`bool`）是否在 source map 中包含[源文件内容](https://esbuild.github.io/api/#sources-content)。默认 `true`。

`target`
:   （`string` 或 `[]string`）生成的 JavaScript 代码的[目标环境](https://esbuild.github.io/api/#target)。目标环境决定要做哪些语法转换。每个值是语言版本，或环境名加版本号。默认 `esnext`。

- 语言版本有 `es5`、`es6`、`es2015` 到 `es2025`，以及 `esnext`。`es6` 与 `es2015` 相同。
    - 环境名有 `chrome`、`deno`、`edge`、`firefox`、`hermes`、`ie`、`ios`、`node`、`opera`、`rhino`、`safari`，写法如 `chrome115` 或 `ios16.4`。

值不区分大小写。环境名缺少版本号，或 Hugo 无法识别任何一个值时，构建失败；若切片中还有其他可识别的值，Hugo 会忽略不可识别的值。代码使用了 Hugo 无法为目标环境转换的语法时，构建同样失败。

```
{{ $opts := dict "target" (slice "chrome115" "edge115" "firefox116" "ios16.4" "safari16.4") }}
```

## 示例

下列示例打包被导入的文件、应用若干选项，并为构建发布的图片文件渲染预加载链接。

### 打包被导入的文件

下列示例把 `import` 语句引用的本地文件打包成单个资源：

```
assets/
└── js/
    ├── components/
    │   ├── greet.js
    │   └── math.js
    └── main.js
```

JavaScript 入口文件：

assets/js/main.js

```
import { greet } from './components/greet';
import { add } from './components/math';

console.log(greet('world'), add(1, 2));
```

被导入的文件：

assets/js/components/greet.js

```
export function greet(name) {
  return `Hello, ${name}!`;
}
```

assets/js/components/math.js

```
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
```

处理 JavaScript 的局部模板：

layouts/\_partials/js.html

```
{{ with resources.Get "js/main.js" | js.Build }}
  {{ if hugo.IsDevelopment }}
    <script src="{{ .RelPermalink }}"></script>
  {{ else }}
    {{ with . | fingerprint }}
      <script src="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous"></script>
    {{ end }}
  {{ end }}
{{ end }}
```

在基模板中调用该局部模板：

layouts/baseof.html

```
{{ partialCached "js.html" . }}
```

开发环境下生成的 JavaScript 代码，其中 Hugo 移除了未使用的 `subtract` 函数：

public/js/main.js

```
(() => {
  // ns-hugo-imp:/home/user/project/assets/js/components/greet.js
  function greet(name) {
    return `Hello, ${name}!`;
  }

  // ns-hugo-imp:/home/user/project/assets/js/components/math.js
  function add(a, b) {
    return a + b;
  }

  // <stdin>
  console.log(greet("world"), add(1, 2));
})();
```

除非把 [`minify`](https://gohugo.io/functions/js/build/#minify) 选项设为 `true`，生成的 JavaScript 代码会在每个源文件内容前加一条注释。被导入文件的注释中包含它在构建机器上的绝对路径。生产环境下，`fingerprint` 函数会给文件名加上哈希，例如 `main.ca26eae2…7436.js`。

### 打包、转译与压缩

下列示例用多个[选项](https://gohugo.io/functions/js/build/#options)完成打包、转换和压缩：

layouts/\_partials/js.html

```
{{ with resources.Get "js/main.js" }}
  {{ $opts := dict
    "loaders" (dict ".png" "dataurl" ".svg" "dataurl")
    "minify" (not hugo.IsDevelopment)
    "sourceMap" (cond hugo.IsDevelopment "linked" "none")
    "target" (slice "chrome115" "edge115" "firefox116" "ios16.4" "safari16.4")
    "targetPath" "js/bundle.js"
  }}
  {{ with . | js.Build $opts }}
    {{ if hugo.IsDevelopment }}
      <script src="{{ .RelPermalink }}"></script>
    {{ else }}
      {{ with . | fingerprint }}
        <script src="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous"></script>
      {{ end }}
    {{ end }}
  {{ end }}
{{ end }}
```

使用这些选项时，Hugo 会做以下几件事：

- 把导入的 PNG 与 SVG 图片以 data URL 的形式嵌入生成的 JavaScript 代码
- 生产环境压缩输出，开发环境不压缩
- 开发环境生成 linked source map，生产环境不生成
- 转换语法以兼容目标浏览器版本
- 把生成的 JavaScript 代码发布到 `js/bundle.js`
- 生产环境附加 SRI 哈希，并把文件哈希插入文件名

### 为图片渲染预加载链接

下列示例用返回资源的[产物](https://gohugo.io/functions/js/build/#artifacts)，为构建发布的每个图片文件渲染一条预加载链接：

layouts/\_partials/js.html

```
{{ with resources.Get "js/main.js" }}
  {{ with . | js.Build (dict "loaders" (dict ".png" "file")) }}
    {{ range .Data.Artifacts }}
      {{ if eq .MediaType.MainType "image" }}
        <link rel="preload" href="{{ .RelPermalink }}" as="image" type="{{ .MediaType.Type }}">
      {{ end }}
    {{ end }}
    <script src="{{ .RelPermalink }}"></script>
  {{ end }}
{{ end }}
```
