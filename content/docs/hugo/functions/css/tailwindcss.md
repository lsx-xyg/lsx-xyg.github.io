---
title: "css.TailwindCSS"
weight: 6
---

# css.TailwindCSS

返回用 Tailwind CSS CLI 处理给定资源后得到的资源。

语法
:   css.TailwindCSS [OPTIONS] RESOURCE

返回值
:   resource.Resource

## 用法

`css.TailwindCSS` 函数返回用 Tailwind CSS CLI 处理给定资源后得到的资源。CLI 会扫描模板中的 Tailwind CSS 工具类，然后生成只包含你用到的类的样式表。要优化输出，可设置 [`optimize`](https://gohugo.io/functions/css/tailwindcss/#optimize) 或 [`minify`](https://gohugo.io/functions/css/tailwindcss/#minify) 选项。

本函数适用于 Tailwind CSS v4.0 及更高版本。这些版本需要[现代浏览器](https://tailwindcss.com/docs/compatibility#browser-support)才能正确渲染。

### 依赖要求

要使用本函数，先安装 [Node.js](https://nodejs.org/en)，然后在项目根目录安装 Tailwind CSS 命令行接口。该命令行接口会把 Tailwind CSS 作为依赖一并安装：

```
npm install --save-dev @tailwindcss/cli
```

所用的 Tailwind CSS 插件也按同样方式安装。

如果你使用 pnpm 而不是 npm，请在项目根目录执行以下命令，把 [`nodeLinker`](https://pnpm.io/settings/node-modules#nodelinker) 设为 `hoisted` 并重新安装依赖包，否则函数会失败。

```
pnpm config set --location project nodeLinker hoisted
pnpm install
```

自 v0.161.0 起，Hugo 不再支持 Tailwind CSS 的[独立二进制](https://github.com/tailwindlabs/tailwindcss/releases/latest)。请按上文用 `npm` 安装 Tailwind CSS CLI。

### 注入 CSS 变量

要把 CSS 变量注入样式表，先用 [`css.Build`](https://gohugo.io/functions/css/build/) 函数处理样式表，再把结果传给 `css.TailwindCSS` 函数。用 `css.Build` 函数的 [`vars`](https://gohugo.io/functions/css/build/#vars) 选项设置变量，例如取自项目配置。这样做时：

- 把 `tailwindcss` 加入 `css.Build` 函数的 [`externals`](https://gohugo.io/functions/css/build/#externals) 选项，这样 `css.Build` 会保留 `@import "tailwindcss"` 语句不变，供 Tailwind CSS CLI 处理。
- 把 `css.TailwindCSS` 函数的 [`disableInlineImports`](https://gohugo.io/functions/css/tailwindcss/#disableinlineimports) 选项设为 `true`，因为其他 `@import` 语句已由 `css.Build` 替换过了。

### 文件系统访问

Hugo 运行本函数所用的 Node.js 工具时采用受限权限模型，只允许读取 [`security.node.permissions.allowRead`](https://gohugo.io/configuration/security/#nodepermissionsallowread) 所列的路径。默认是项目目录。若该工具需要读取其他位置的文件，例如 monorepo 中上级目录 `node_modules` 里的配置文件、插件或导入文件，请把这些路径加入列表。

## 选项

`css.TailwindCSS` 函数接受一个选项映射。

`disableInlineImports`
:   新增于 [v0.147.4](https://github.com/gohugoio/hugo/releases/tag/v0.147.4)
:   （`bool`）是否禁止把 `@import` 语句替换为被导入文件的内容。Hugo 会递归替换，但每个文件只导入一次。导入逻辑并不遵循 CSS 规范，因此 `@import` 语句可以放在文件中的任意位置。默认是 `false`。

Hugo 不会替换使用 `url()` 函数式写法的导入，Tailwind CSS CLI 也会在生成的 CSS 代码中保持其原样。

Hugo 不会替换带媒体查询的导入，而是把这些语句交给 Tailwind CSS CLI 处理；CLI 解析本地路径时相对项目根目录，而不是相对发起导入的文件。

Hugo 不会替换外部 URL 的导入，例如 `@import "https://example.org/styles.css"`，Tailwind CSS CLI 会在生成的 CSS 代码中保持其原样。CLI 无法解析 `@import "//example.org/styles.css"` 这类协议相对 URL，这类导入请改用 `url()` 函数式写法。

`importContext`
:   新增于 [v0.165.0](https://github.com/gohugoio/hugo/releases/tag/v0.165.0)
:   （`resource.ResourceGetter`）在解析 `@import` 语句时使用的[资源获取器](https://gohugo.io/quick-reference/glossary/#resource-getter)。Hugo 先在这个上下文中查找，再回退到文件系统。上下文中的资源按相对 `assets` 目录的路径匹配。对于以 `./` 或 `../` 开头的路径，Hugo 相对发起导入的文件解析：例如 `assets/css/main.css` 中含有 `@import "./sub/theme.css"` 时，名为 `css/sub/theme.css` 的资源即可匹配。对于裸路径，Hugo 还会按原样再试一次，因此 `@import "sub/theme.css"` 可匹配名为 `sub/theme.css` 或 `css/sub/theme.css` 的资源。当 [`disableInlineImports`](https://gohugo.io/functions/css/tailwindcss/#disableinlineimports) 为 `true` 时无效。

`minify`
:   （`bool`）是否优化并压缩输出。默认是 `false`。

`optimize`
:   （`bool`）是否优化输出但不压缩。默认是 `false`。

`skipInlineImportsNotFound`
:   （`bool`）当 Hugo 无法解析某个 `@import` 语句时，是否继续构建并保留原语句。此后由 Tailwind CSS CLI 处理该语句，若 CLI 也找不到文件，构建会失败。默认是 `false`。

## 示例

以下示例演示如何在项目中配置 Tailwind CSS，以及如何把 CSS 变量注入样式表。

### 项目配置

本示例生成只包含站点所用 Tailwind CSS 工具类的样式表。Hugo 会把用到的类记录在构建统计文件中，Tailwind CSS 读取该文件。

步骤 1
:   安装 Tailwind CSS 命令行接口和[排版插件](https://github.com/tailwindlabs/tailwindcss-typography)——本示例用它为渲染后的 Markdown 设置样式：

```
npm install --save-dev @tailwindcss/cli @tailwindcss/typography
```

步骤 2
:   把以下内容加入项目配置：

```
build:
  buildStats:
    enable: true
  cacheBusters:
  - source: 'assets/notwatching/hugo_stats\.json'
    target: css
  - source: '(postcss|tailwind)\.config\.(js|mjs|cjs)'
    target: (css|styles|scss|sass)
module:
  mounts:
  - source: assets
    target: assets
  - disableWatch: true
    source: hugo_stats.json
    target: assets/notwatching/hugo_stats.json
security:
  exec:
    allow:
    - ^(dart-)?sass$
    - ^go$
    - ^git$
    - ^node$
    - ^postcss$
    - ^tailwindcss$
```

```
[build]
  [build.buildStats]
    enable = true
  [[build.cacheBusters]]
    source = 'assets/notwatching/hugo_stats\.json'
    target = 'css'
  [[build.cacheBusters]]
    source = '(postcss|tailwind)\.config\.(js|mjs|cjs)'
    target = '(css|styles|scss|sass)'
[module]
  [[module.mounts]]
    source = 'assets'
    target = 'assets'
  [[module.mounts]]
    disableWatch = true
    source = 'hugo_stats.json'
    target = 'assets/notwatching/hugo_stats.json'
[security]
  [security.exec]
    allow = ['^(dart-)?sass$', '^go$', '^git$', '^node$', '^postcss$', '^tailwindcss$']
```

```
{
   "build": {
      "buildStats": {
         "enable": true
      },
      "cacheBusters": [
         {
            "source": "assets/notwatching/hugo_stats\\.json",
            "target": "css"
         },
         {
            "source": "(postcss|tailwind)\\.config\\.(js|mjs|cjs)",
            "target": "(css|styles|scss|sass)"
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
   },
   "security": {
      "exec": {
         "allow": [
            "^(dart-)?sass$",
            "^go$",
            "^git$",
            "^node$",
            "^postcss$",
            "^tailwindcss$"
         ]
      }
   }
}
```

步骤 3
:   创建一个 CSS 入口文件：

assets/css/main.css

```
@import "tailwindcss";
@plugin "@tailwindcss/typography";
@source "hugo_stats.json";
```

Tailwind CSS 会忽略 `.gitignore` 文件中列出的文件。如果你的 `.gitignore` 列出了 `hugo_stats.json`，请按上面的写法用 `@source` 指令让 Tailwind CSS 能读取该文件。

步骤 4
:   创建一个*局部*模板，用 Tailwind CSS CLI 处理 CSS：

layouts/_partials/css.html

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

步骤 5
:   在*基础*模板中调用该*局部*模板。用 [`templates.Defer`](https://gohugo.io/functions/templates/defer/) 函数把执行推迟到 Hugo 渲染完所有站点和输出格式之后：

layouts/baseof.html

```
<head>
  {{ with (templates.Defer (dict "key" "global")) }}
    {{ partial "css.html" . }}
  {{ end }}
</head>
```

### CSS 变量

本示例先用 `css.Build` 函数处理样式表以[注入 CSS 变量](https://gohugo.io/functions/css/tailwindcss/#inject-css-variables)，再把结果传给 `css.TailwindCSS` 函数：

layouts/_partials/css.html

```
{{ with resources.Get "css/main.css" }}
  {{ $cssOpts := dict
    "externals" (slice "tailwindcss")
    "vars" (dict "favorite-color" "#7f93c9")
  }}
  {{ $tailwindOpts := dict "disableInlineImports" true }}
  {{ with . | css.Build $cssOpts | css.TailwindCSS $tailwindOpts }}
    <link rel="stylesheet" href="{{ .RelPermalink }}">
  {{ end }}
{{ end }}
```

在 CSS 入口文件中导入这些变量：

assets/css/main.css

```
@import "tailwindcss";
@import "hugo:vars";

.highlight {
  color: var(--favorite-color);
}
```
