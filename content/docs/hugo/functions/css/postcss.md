---
title: "css.PostCSS"
weight: 3
---

# css.PostCSS

返回用 PostCSS 处理给定 CSS 资源后得到的资源。

语法
:   css.PostCSS [OPTIONS] RESOURCE

返回值
:   resource.Resource

别名
:   postCSS

## 用法

`css.PostCSS` 函数返回用 [PostCSS](https://postcss.org/) 及其任意[插件](https://postcss.org/docs/postcss-plugins)处理给定 CSS 资源后得到的资源。

默认情况下，Hugo 会在项目目录根部和各模块根部依次查找 `postcss.config.js`、`postcss.config.mjs` 和 `postcss.config.cjs`。若配置文件位于其他位置，请设置 [`config`](https://gohugo.io/functions/css/postcss/#config) 选项。

Hugo 会把结果缓存在内存中，并写入 [`assets`](https://gohugo.io/configuration/caches/#assets) 文件缓存（默认为 `resources/_gen` 目录）。在默认的 [`useResourceCacheWhen`](https://gohugo.io/configuration/build/#useresourcecachewhen) 设置下，Hugo 每次构建都会运行 PostCSS，只有在找不到 PostCSS 可执行文件时才从文件缓存读取结果。

如果把 `resources` 目录提交到仓库，就不必在 [CI/CD](https://gohugo.io/quick-reference/glossary/#cicd) 平台上安装 PostCSS，因为 Hugo 会从文件缓存读取结果。前提是以下两个条件同时成立：

- 你没有改变 `assets` 文件缓存的位置。
- 你没有在项目配置中把 `useResourceCacheWhen` 设为 `never`。

### 依赖要求

要使用本函数，先安装 [Node.js](https://nodejs.org/en)，然后在项目根目录安装 PostCSS 及其命令行接口：

```
npm install --save-dev postcss postcss-cli
```

所用的 PostCSS 插件也按同样方式安装。

如果你使用 pnpm 而不是 npm，请在项目根目录执行以下命令，把 [`nodeLinker`](https://pnpm.io/settings/node-modules#nodelinker) 设为 `hoisted` 并重新安装依赖包，否则函数会失败。

```
pnpm config set --location project nodeLinker hoisted
pnpm install
```

### 环境变量

Hugo 会把以下环境变量传给 PostCSS 进程，因此你可以在 PostCSS 配置文件中使用它们：

`PWD`
:   项目工作目录的绝对路径。

`HUGO_ENVIRONMENT`
:   当前 Hugo 环境，由 `--environment` 命令行参数或 `HUGO_ENVIRONMENT` 环境变量设置；两者都设置时以命令行参数为准。`hugo build` 默认是 `production`，`hugo server` 默认是 `development`。

`HUGO_PUBLISHDIR`
:   `public` 目录的绝对路径。即使使用 `--renderToMemory` 命令行参数把站点渲染到内存，该值仍指向磁盘上的目录。

`NODE_PATH`
:   项目根目录下 `node_modules` 目录的绝对路径。若已设置 `NODE_PATH` 环境变量，Hugo 会在其后追加该值。

`HUGO_FILE_<NAME>`
:   项目根目录中某个配置文件的绝对路径，其中 `<NAME>` 是文件名转为大写、并把每个点替换为下划线后的结果。例如 `HUGO_FILE_TAILWIND_CONFIG_JS` 指向 `tailwind.config.js` 文件。Hugo 会为以下每个存在的文件创建变量：

- `babel.config.js`、`babel.config.mjs` 和 `babel.config.cjs`
    - `package.json`
    - `postcss.config.js`、`postcss.config.mjs` 和 `postcss.config.cjs`
    - `tailwind.config.js`、`tailwind.config.mjs` 和 `tailwind.config.cjs`

在 JavaScript 代码中用这些变量访问相应文件：

```
let tailwindConfig = process.env.HUGO_FILE_TAILWIND_CONFIG_JS || './tailwind.config.js';
```

### 文件系统访问

Hugo 运行本函数所用的 Node.js 工具时采用受限权限模型，只允许读取 [`security.node.permissions.allowRead`](https://gohugo.io/configuration/security/#nodepermissionsallowread) 所列的路径。默认是项目目录。若该工具需要读取其他位置的文件，例如 monorepo 中上级目录 `node_modules` 里的配置文件、插件或导入文件，请把这些路径加入列表。

## 选项

`css.PostCSS` 函数接受一个选项映射。以下选项在使用 PostCSS 配置文件时生效：

`config`
:   （`string`）包含 PostCSS 配置文件的目录路径。Hugo 会相对项目目录根部和各模块根部解析相对路径。该目录中必须含有名为 `postcss.config.js`、`postcss.config.mjs` 或 `postcss.config.cjs` 的文件，否则构建会失败。若传入的是文件路径，PostCSS 会忽略文件名，改用文件所在目录。仅当配置文件位于自定义子目录时才需要此选项。

以下选项由 Hugo 自行处理，因此无论是否使用 PostCSS 配置文件都生效：

`importContext`
:   新增于 [v0.165.0](https://github.com/gohugoio/hugo/releases/tag/v0.165.0)
:   （`resource.ResourceGetter`）在解析 `@import` 语句时使用的[资源获取器](https://gohugo.io/quick-reference/glossary/#resource-getter)。Hugo 先在这个上下文中查找，再回退到文件系统。上下文中的资源按相对 `assets` 目录的路径匹配。对于以 `./` 或 `../` 开头的路径，Hugo 相对发起导入的文件解析：例如 `assets/css/main.css` 中含有 `@import "./sub/theme.css"` 时，名为 `css/sub/theme.css` 的资源即可匹配。对于裸路径，Hugo 还会按原样再试一次，因此 `@import "sub/theme.css"` 可匹配名为 `sub/theme.css` 或 `css/sub/theme.css` 的资源。仅在 [`inlineImports`](https://gohugo.io/functions/css/postcss/#inlineimports) 为 `true` 时适用。

`inlineImports`
:   （`bool`）是否把 `@import` 语句替换为被导入文件的内容。Hugo 会递归替换，但每个文件只导入一次。每次导入都相对发起导入的文件、在[统一文件系统](https://gohugo.io/quick-reference/glossary/#unified-file-system)的 `assets` 目录内解析，即使路径以斜杠开头也是如此。默认是 `false`。

导入逻辑并不遵循 CSS 规范，因此 `@import` 语句可以放在文件中的任意位置。Hugo 不会替换带媒体查询的导入，也不会替换使用 `url()` 函数式写法的导入，例如：

```
@import url('https://fonts.googleapis.com/css?family=Open+Sans&display=swap');
```

对于外部 URL 的导入，例如 `@import "https://example.org/styles.css"` 或 `@import "//example.org/styles.css"`，Hugo 会在生成的 CSS 代码中保持原样。

`skipInlineImportsNotFound`
:   （`bool`）当 Hugo 无法解析某个 `@import` 语句时，是否继续构建并保留原语句。设为 `true` 可保留 Hugo 无法解析的标准 CSS 导入。默认是 `false`。

以下选项在不用配置文件、直接配置 PostCSS 时生效：

`noMap`
:   （`bool`）是否禁用默认的内联 source map。默认是 `false`。

`parser`
:   （`string`）自定义的 PostCSS 解析器。

`stringifier`
:   （`string`）自定义的 PostCSS 输出器。

`syntax`
:   （`string`）自定义的 PostCSS 语法。

`use`
:   （`string`）以空格分隔的 PostCSS 插件列表。

## 示例

以下示例分别用配置文件与选项映射来配置 PostCSS。

### 配置文件

本示例用 PostCSS 配置文件在生产环境添加厂商前缀，在开发环境生成内联 source map。

步骤 1
:   安装 PostCSS、其命令行接口，以及为 CSS 添加厂商前缀的 [`autoprefixer`](https://github.com/postcss/autoprefixer) 插件：

```
npm install --save-dev postcss postcss-cli autoprefixer
```

步骤 2
:   在项目根目录创建 PostCSS 配置文件。该配置用 `HUGO_ENVIRONMENT` [环境变量](https://gohugo.io/functions/css/postcss/#environment-variables)在开发与生产环境应用不同设置：

postcss.config.mjs

```
import autoprefixer from 'autoprefixer';

const isDev = process.env.HUGO_ENVIRONMENT === 'development';

export default {
  plugins: [
    !isDev ? autoprefixer : null
  ],
  map: isDev ? { inline: true } : false
};
```

步骤 3
:   创建一个*局部*模板来处理 `assets/css/main.css` 文件：

layouts/_partials/css.html

```
{{ with resources.Get "css/main.css" }}
  {{ $opts := dict
    "inlineImports" true
  }}
  {{ with . | css.PostCSS $opts }}
    {{ if hugo.IsDevelopment }}
      <link rel="stylesheet" href="{{ .RelPermalink }}">
    {{ else }}
      {{ with . | minify | fingerprint }}
        <link rel="stylesheet" href="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous">
      {{ end }}
    {{ end }}
  {{ end }}
{{ end }}
```

步骤 4
:   在*基础*模板中调用该*局部*模板：

layouts/baseof.html

```
<head>
  {{ partial "css.html" . }}
</head>
```

运行 `hugo server` 命令时，PostCSS 跳过厂商前缀并添加内联 source map；运行 `hugo build` 命令时，PostCSS 添加厂商前缀并省略 source map。

### 选项映射

本示例改用选项映射来设置插件并禁用 source map，而不用配置文件。[`postcss-nesting`](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-nesting) 插件把嵌套 CSS 规则转换为扁平规则以兼容旧浏览器，`autoprefixer` 插件添加厂商前缀。使用前请先安装 PostCSS、其命令行接口和这些插件：

```
npm install --save-dev postcss postcss-cli postcss-nesting autoprefixer
```

然后把插件按 PostCSS 的执行顺序传给 `css.PostCSS` 函数：

layouts/_partials/css.html

```
{{ with resources.Get "css/main.css" }}
  {{ $opts := dict
    "noMap" true
    "use" "postcss-nesting autoprefixer"
  }}
  {{ with . | css.PostCSS $opts }}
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
