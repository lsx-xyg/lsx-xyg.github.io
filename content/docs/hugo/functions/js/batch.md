---
title: "js.Batch"
weight: 2
---

# js.Batch

返回一个批处理器，从任意数量的模板中收集 JavaScript 资源，再为每个分组构建一个包。

语法
:   js.Batch ID

返回值
:   js.Batcher

## 用法

`js.Batch` 函数返回一个批处理器，它可以从任意数量的模板中收集 JavaScript 资源，然后用 [`evanw/esbuild`](https://github.com/evanw/esbuild) 包为每个分组构建一个包。Hugo 会把分组之间共享的代码抽到称为 chunk 的独立文件中，让浏览器只需下载一次共享代码。在任何模板中用相同的 `ID` 调用该函数，得到的都是同一个批处理器。

当多个模板（例如不同页面上的短代码模板）各自添加脚本、而这些脚本又共享依赖时，就该用它。只打包一个入口时，请改用 [`js.Build`](https://gohugo.io/functions/js/build/) 函数。

### 结构

一个批次包含一个或多个分组，每个分组由下列组件构成：

Script
:   要放进该分组包中的 JavaScript 资源。

Instance
:   针对某个脚本的一组参数，例如一次短代码调用的参数。一个脚本可以有很多实例。

Runner
:   一个 JavaScript 资源，接收分组中的每个脚本和实例并运行它们。例如，runner 可以把每个实例渲染到页面上的某个元素中。

Hugo 会把每个分组的包发布到 `public` 目录下的 `ID/GROUP_ID.js`。如果脚本导入了 CSS 文件，Hugo 还会发布 `ID/GROUP_ID.css`。chunk、runner 等其他文件也发布在同一目录。每个分组需要加载哪些文件，由 [`Groups`](https://gohugo.io/functions/js/batch/#groups) 方法返回。

### 方法

`Batcher` 对象上有下列方法：

`Build`
:   （`js.BatchPackage`）返回构建完成的批次。见[渲染包](https://gohugo.io/functions/js/batch/#rendering-the-bundles)。

`Config`
:   （`js.OptionsSetter`）返回用于设置[配置选项](https://gohugo.io/functions/js/batch/#config-options)的选项设置器。

`Group`
:   （`js.BatcherGroup`）返回指定 ID 的分组，必要时创建它。ID 中不能含斜杠。

`BatcherGroup` 对象上有下列方法。每个 ID 都不能含斜杠：

`Instance`
:   （`js.OptionsSetter`）给定脚本 ID 和实例 ID，返回用于设置[实例选项](https://gohugo.io/functions/js/batch/#instance-options)的选项设置器。

`Runner`
:   （`js.OptionsSetter`）返回用于设置指定 ID 的 runner 的[脚本与 runner 选项](https://gohugo.io/functions/js/batch/#script-and-runner-options)的选项设置器。

`Script`
:   （`js.OptionsSetter`）返回用于设置指定 ID 的脚本的[脚本与 runner 选项](https://gohugo.io/functions/js/batch/#script-and-runner-options)的选项设置器。

`BatchPackage` 对象上有下列方法：

`Groups`
:   （`map`）返回从分组 ID 到资源的映射。每个资源的媒体类型为 `text/javascript` 或 `text/css`。

### 选项设置器

把选项映射传给选项设置器的 `SetOptions` 方法。该方法返回空字符串，因此不会输出任何内容。

对每个组件，Hugo 只在一次构建的首次调用时返回选项设置器，之后的调用返回 nil。请用 [`with`](https://gohugo.io/functions/go-template/with/) 语句包裹每次调用，这样最先设置选项的模板生效，其余的会被跳过：

```
{{ with .Script "greeting" }}
  {{ .SetOptions (dict "resource" (resources.Get "js/greeting.js")) }}
{{ end }}
```

### Runner

runner 脚本导出一个函数，该函数只接收一个参数，即分组对象。导出的名称必须与 runner 的 [`export`](https://gohugo.io/functions/js/batch/#export) 选项一致，该选项默认为 `default`。分组对象的结构如下，其中 `binding` 是指向脚本导出的实时绑定：

```
{
  "id": "mygroup",
  "scripts": [
    {
      "id": "greeting",
      "binding": JAVASCRIPT_BINDING,
      "instances": [
        { "id": "0", "params": { "name": "Alice" } },
        { "id": "1", "params": { "name": "Bob" } }
      ]
    }
  ]
}
```

[`js.Batch` 演示仓库](https://github.com/bep/hugojsbatchdemo/)中有一个渲染 React 组件的 runner。

### 渲染包

由于 Hugo 并发渲染模板，`Build` 方法运行时可能还有其他模板在添加脚本。请把 `Build` 方法放在 [`templates.Defer`](https://gohugo.io/functions/templates/defer/) 代码块中调用，该代码块会在 Hugo 渲染完所有页面后执行。如果整个批次都由同一个模板创建，就不需要 `templates.Defer`。

### 代码分割的限制

esbuild 的[代码分割](https://esbuild.github.io/api/#splitting)功能有两个限制：

- 只支持 `esm` 输出格式，而部分旧版浏览器不支持该格式。
- 可能以错误的顺序执行导入。如果你的代码依赖导入顺序，请写一个按所需顺序导入各模块的脚本，并把它加入 ID 按字母序排在最前的分组。

### 文件系统访问

该函数从 `assets` 目录之外可导入的文件，受限于 [`security.node.permissions.allowRead`](https://gohugo.io/configuration/security/#nodepermissionsallowread) 中的路径。默认是项目目录（含其 `node_modules` 目录）。要从其他位置导入文件，例如 monorepo 中上级目录的 `node_modules`，请把这些路径加入列表。

## 参数

`ID`
:   （`string`）批次的 ID，同时作为发布文件的根目录。ID 可以含正斜杠，但不能含反斜杠。

## 选项

每类选项设置器接受不同的选项映射。

### 配置选项

把下列选项传给 `Config` 方法返回的选项设置器。它们与 [`js.Build`](https://gohugo.io/functions/js/build/) 的选项相同，只有以下几点差异：

- 每个包的目标路径由 Hugo 设定，因此 `targetPath` 选项不适用。
- `format` 选项必须为 `esm`，这也是默认值。
- 在脚本中从 `@params/config` 命名空间导入 `params` 选项。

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

### 脚本与 runner 选项

把下列选项传给 `Script` 或 `Runner` 方法返回的选项设置器：

`export`
:   （`string`）传给 runner 的导出。设为 `*` 时传递[整个命名空间](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import#namespace_import)。脚本默认 `*`，runner 默认 `default`。

`importContext`
:   （`resource.ResourceGetter` 或 `slice`）解析 `import` 语句时优先搜索的[资源获取器](https://gohugo.io/quick-reference/glossary/#resource-getter)，或其切片。例如传入当前页面，以便从[页面包](https://gohugo.io/content-management/organization/#page-bundles)中解析导入。

`params`
:   （`map`）以 JSON 形式传给脚本的参数，从 `@params` 命名空间导入。

`resource`
:   （`resource.Resource`）要构建的资源。必填。

### 实例选项

把下列选项传给 `Instance` 方法返回的选项设置器：

`params`
:   （`map`）以 JSON 形式传给 runner 的参数。

## 示例

下列示例创建一个 `greeting` 短代码，在浏览器端渲染个性化问候。每个调用该短代码的页面各自得到一个分组，分组名取自页面的唯一 ID。

脚本接收模板传入的参数，返回针对给定姓名的问候语：

assets/js/greeting.js

```
import * as params from '@params';

export default function greeting(name) {
  return `${params.salutation}, ${name}!`;
}
```

runner 为每个实例调用该脚本，并把结果写入 ID 相同的元素：

assets/js/runner.js

```
export default function run(group) {
  for (const script of group.scripts) {
    for (const instance of script.instances) {
      const el = document.getElementById(`${script.id}-${instance.id}`);
      if (el) {
        el.textContent = script.binding(instance.params.name);
      }
    }
  }
}
```

短代码把脚本、runner 以及每次调用的一个实例加入以页面命名的分组：

layouts/\_shortcodes/greeting.html

```
{{ $instanceID := string .Ordinal }}
{{ with js.Batch "js/greetings" }}
  {{ with .Group $.Page.File.UniqueID }}
    {{ with .Script "greeting" }}
      {{ .SetOptions (dict
        "resource" (resources.Get "js/greeting.js")
        "export" "default"
        "params" (dict "salutation" "Hello")
      ) }}
    {{ end }}
    {{ with .Instance "greeting" $instanceID }}
      {{ .SetOptions (dict "params" (dict "name" ($.Get "name"))) }}
    {{ end }}
    {{ with .Runner "runner" }}
      {{ .SetOptions (dict "resource" (resources.Get "js/runner.js")) }}
    {{ end }}
  {{ end }}
{{ end }}
<div id="greeting-{{ $instanceID }}"></div>
```

基模板设置好配置选项，然后在 `templates.Defer` 代码块中为当前页面渲染包：

layouts/baseof.html

```
<!DOCTYPE html>
<html>
<head>
  {{ with (js.Batch "js/greetings").Config }}
    {{ .SetOptions (dict "minify" (not hugo.IsDevelopment)) }}
  {{ end }}
  {{ with .File }}
    {{ $group := .UniqueID }}
    {{ with (templates.Defer (dict "key" $group "data" (dict "group" $group))) }}
      {{ with (js.Batch "js/greetings").Build }}
        {{ range index .Groups $.group }}
          {{ if eq .MediaType.SubType "css" }}
            <link rel="stylesheet" href="{{ .RelPermalink }}">
          {{ else }}
            <script src="{{ .RelPermalink }}" type="module"></script>
          {{ end }}
        {{ end }}
      {{ end }}
    {{ end }}
  {{ end }}
</head>
<body>
  {{ block "main" . }}{{ end }}
</body>
</html>
```

在内容中调用该短代码：

content/example.md

```
{{</* greeting name="Alice" */>}}

{{</* greeting name="Bob" */>}}
```

浏览器加载页面后，runner 会把「Hello, Alice!」和「Hello, Bob!」写入相应元素。
