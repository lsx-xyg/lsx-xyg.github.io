---
title: "css.Sass"
weight: 5
---

# css.Sass

返回把给定 Sass 资源转译为 CSS 后得到的资源。

语法
:   css.Sass [OPTIONS] RESOURCE

返回值
:   resource.Resource

别名
:   toCSS

## 用法

`css.Sass` 函数返回把给定 Sass 资源转译为 CSS 后得到的资源。Sass 有两种语法形式——[SCSS](https://sass-lang.com/documentation/syntax#scss) 和[缩进式](https://sass-lang.com/documentation/syntax#the-indented-syntax)，Hugo 两者都支持。使用本函数前，必须先[安装 Dart Sass](https://gohugo.io/functions/css/sass/#dart-sass)。

Hugo 会把结果缓存在内存中，并写入 [`assets`](https://gohugo.io/configuration/caches/#assets) 文件缓存（默认为 `resources/_gen` 目录）。在默认的 [`useResourceCacheWhen`](https://gohugo.io/configuration/build/#useresourcecachewhen) 设置下，Hugo 每次构建都会运行 Dart Sass，只有在找不到 Dart Sass 可执行文件时才从文件缓存读取结果。

如果把 `resources` 目录提交到仓库，就不必在 [CI/CD](https://gohugo.io/quick-reference/glossary/#cicd) 平台上安装 Dart Sass，因为 Hugo 会从文件缓存读取结果。前提是以下两个条件同时成立：

- 你没有改变 `assets` 文件缓存的位置。
- 你没有在项目配置中把 `useResourceCacheWhen` 设为 `never`。

### Dart Sass

Hugo 用 [Dart Sass](https://sass-lang.com/dart-sass/) 把 Sass 转译为 CSS。请在开发环境和生产环境都安装 Dart Sass。如果你以 [Snap 包](https://snapcraft.io/hugo)形式安装 Hugo，则无需另行安装，因为 Hugo 的 Snap 包已内置。

#### 开发环境

用下列任一包管理器安装 Dart Sass：

| 操作系统 | 包管理器 | 站点 | 安装命令 |
| --- | --- | --- | --- |
| Linux | Homebrew | [brew.sh](https://brew.sh/) | `brew install sass/sass/sass` |
| Linux | Snap | [snapcraft.io](https://snapcraft.io/dart-sass) | `sudo snap install dart-sass` |
| macOS | Homebrew | [brew.sh](https://brew.sh/) | `brew install sass/sass/sass` |
| Windows | Chocolatey | [chocolatey.org](https://community.chocolatey.org/packages/sass) | `choco install sass` |
| Windows | Scoop | [scoop.sh](https://scoop.sh/#/apps?q=sass) | `scoop install sass` |

也可以安装适用于 Linux、macOS 和 Windows 的[预编译二进制](https://github.com/sass/dart-sass/releases/latest)。把压缩包解压到项目之外的目录，再把含有 `sass` 可执行文件的目录加入 `PATH`。

运行 `hugo env` 可列出当前生效的转译器。

如果你从源码构建 Hugo 并运行 `mage test -v`，且把 Dart Sass 安装为 Snap 包，测试会失败。这是 Snap 包严格的封闭模型所致。

#### 生产环境

多数 CI/CD 平台不包含 Dart Sass，因此除非按上文把 `resources` 目录提交到仓库，否则必须在构建工作流中、Hugo 构建项目之前安装它。示例可参见[托管指南](https://gohugo.io/host-and-deploy/deployment-methods/#push-to-a-git-repository)。

### 文件系统访问

Hugo 把本函数可从 `assets` 目录之外导入的文件限制在 [`security.node.permissions.allowRead`](https://gohugo.io/configuration/security/#nodepermissionsallowread) 所列的路径内。默认是项目目录，包含其中的 `node_modules` 目录。要从其他位置导入文件（例如 monorepo 中上级目录的 `node_modules`），请把这些路径加入列表。

## 选项

`css.Sass` 函数接受一个选项映射。

`enableSourceMap`
:   （`bool`）是否生成 source map。默认是 `false`。

```
{{ $opts := dict "enableSourceMap" true }}
{{ $r := resources.Get "sass/main.scss" | css.Sass $opts }}
```

`importContext`
:   新增于 [v0.165.0](https://github.com/gohugoio/hugo/releases/tag/v0.165.0)
:   （`resource.ResourceGetter`）解析 `@use` 和 `@import` 语句时使用的[资源获取器](https://gohugo.io/quick-reference/glossary/#resource-getter)。Hugo 先在这个上下文中查找，再回退到文件系统。上下文中的资源按语句中书写的路径匹配，也按 Sass 惯用的文件名变体匹配，例如前置下划线或 `.scss` 扩展名：`@use "sub/theme"` 可匹配名为 `sub/_theme.scss` 的资源。Hugo 不会按相对发起导入文件的路径来匹配。

`includePaths`
:   （`slice`）相对项目根目录的路径切片，转译器在解析 `@use` 和 `@import` 语句时会使用它们。每个路径都必须位于项目目录内。要从项目之外（例如 monorepo 中上级目录的 `node_modules`）导入文件，请把该目录加入 [`security.node.permissions.allowRead`](https://gohugo.io/configuration/security/#nodepermissionsallowread)，再用相对路径导入。

```
{{ $opts := dict "includePaths" (slice "node_modules/my-package/scss") }}
{{ $r := resources.Get "sass/main.scss" | css.Sass $opts }}
```

`outputStyle`
:   （`string`）生成的 CSS 的输出风格，取值为 `expanded` 或 `compressed`。默认是 `expanded`。

```
{{ $opts := dict "outputStyle" "compressed" }}
{{ $r := resources.Get "sass/main.scss" | css.Sass $opts }}
```

`silenceDeprecations`
:   （`slice`）要静默的废弃警告 ID 切片。每个 ID 会出现在 Dart Sass 警告信息的方括号中，例如 `WARN Dart Sass: DEPRECATED [import]` 信息里的 ID 就是 `import`。

```
{{ $opts := dict "silenceDeprecations" (slice "import") }}
{{ $r := resources.Get "sass/main.scss" | css.Sass $opts }}
```

`silenceDependencyDeprecations`
:   新增于 [v0.146.0](https://github.com/gohugoio/hugo/releases/tag/v0.146.0)
:   （`bool`）是否静默来自依赖的废弃警告，这里的依赖指通过加载路径直接或间接导入的任何文件。本选项不会静默 `@warn` 或 `@debug` 规则。默认是 `false`。

```
{{ $opts := dict "silenceDependencyDeprecations" true }}
{{ $r := resources.Get "sass/main.scss" | css.Sass $opts }}
```

`sourceMapIncludeSources`
:   （`bool`）是否在生成的 source map 中内嵌源码。默认是 `false`。

```
{{ $opts := dict
  "enableSourceMap" true
  "sourceMapIncludeSources" true
}}
{{ $r := resources.Get "sass/main.scss" | css.Sass $opts }}
```

`targetPath`
:   （`string`）资源的目标路径，相对 `public` 目录。若未设置，默认使用该资源的原始路径，扩展名改为 `.css`。

```
{{ $opts := dict "targetPath" "css/bundle.css" }}
{{ $r := resources.Get "sass/main.scss" | css.Sass $opts }}
```

`transpiler`
:   （`string`）要使用的转译器。唯一支持的值是 `dartsass`。默认是 `dartsass`。

新增于 [v0.170.0](https://github.com/gohugoio/hugo/releases/tag/v0.170.0)

Hugo 已不再内置 LibSass 转译器，把此选项设为 `libsass` 会报错。Sass 团队已于 2020 年 10 月[废弃 LibSass](https://sass-lang.com/blog/libsass-is-deprecated/)，建议所有用户迁移到 Dart Sass。LibSass 已于 2025 年 10 月[停止维护](https://github.com/sass/libsass)，不再获得任何更新。要迁移，请把此选项设为 `dartsass` 或直接删除。

```
{{ $opts := dict "transpiler" "dartsass" }}
{{ $r := resources.Get "sass/main.scss" | css.Sass $opts }}
```

`vars`
:   （`map`）用于生成 Sass 变量的键值映射。当 `css.Sass` 函数在 `@use` 或 `@import` 语句中发现 `hugo:vars` 内部标识符时，会把这些变量注入样式表。

```
{{ $vars := dict
  "font-family" "\"Times New Roman\", Times, serif"
  "font-size" "24px"
  "primary-color" "blue"
}}
{{ $opts := dict "vars" $vars }}
{{ $r := resources.Get "sass/main.scss" | css.Sass $opts }}
```

在样式表中使用 `hugo:vars` 标识符，即可通过 `hugo:vars` 命名空间把这些值作为 Sass 变量访问：

```
@use 'hugo:vars' as v;

.element {
  color: v.$primary-color;
  font-family: v.$font-family;
  font-size: v.$font-size;
}
```

上面的写法产生的输出等价于：

```
.element {
  color: blue;
  font-family: "Times New Roman", Times, serif;
  font-size: 24px;
}
```

新增于 [v0.161.0](https://github.com/gohugoio/hugo/releases/tag/v0.161.0)

映射中可以包含嵌套映射。Hugo 把每个嵌套映射暴露为独立的 `hugo:vars/<name>` 命名空间，其中 `<name>` 是嵌套映射的键转为小写的结果。顶层的标量值与嵌套映射彼此独立：`@use "hugo:vars"` 只包含顶层的标量值，`@use "hugo:vars/<name>"` 只包含指定嵌套映射中的标量值。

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
{{ $r := resources.Get "sass/main.scss" | css.Sass $opts }}
```

在样式表中，为每个嵌套命名空间单独写一条 `@use` 语句，并指定别名以便访问其中的变量：

```
@use 'hugo:vars' as v;
@use 'hugo:vars/mobile' as mobile;

body {
  color: v.$primary-color;
  font-family: v.$font-family;
  font-size: v.$font-size;
}

@media (max-width: 650px) {
  body {
    color: mobile.$primary-color;
    font-size: mobile.$font-size;
  }
}
```

上面的写法产生的输出等价于：

```
body {
  color: blue;
  font-family: "Times New Roman", Times, serif;
  font-size: 24px;
}

@media (max-width: 650px) {
  body {
    color: red;
    font-size: 12px;
  }
}
```

在项目配置中用 `vars` 选项设置 Sass 变量：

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

然后把配置值传给 `css.Sass` 函数：

```
{{ $opts := dict "vars" site.Params.theme.style }}
{{ $r := resources.Get "sass/main.scss" | css.Sass $opts }}
```

Hugo 会用正则表达式识别 `24px`、`#FF0000` 这类常见的带类型 CSS 值。用 [`css.Quoted`](https://gohugo.io/functions/css/quoted/) 或 [`css.Unquoted`](https://gohugo.io/functions/css/unquoted/) 函数可绕过这种类型推断，指定值的类型。

## 示例

本示例把 Sass 文件转译为 CSS，然后为生成的样式表渲染 `link` 元素。先在项目配置中定义 Sass 变量：

```
params:
  styles:
    font-size: 18px
    primary-color: blue
```

```
[params]
  [params.styles]
    font-size = '18px'
    primary-color = 'blue'
```

```
{
   "params": {
      "styles": {
         "font-size": "18px",
         "primary-color": "blue"
      }
   }
}
```

在 Sass 文件中加载这些变量：

assets/sass/main.scss

```
@use 'hugo:vars' as v;

body {
  color: v.$primary-color;
  font-size: v.$font-size;
}
```

在*基础*模板的 `head` 元素中调用这个*局部*模板：

layouts/_partials/css.html

```
{{ with resources.Get "sass/main.scss" }}
  {{ $opts := dict
    "enableSourceMap" hugo.IsDevelopment
    "outputStyle" (cond hugo.IsDevelopment "expanded" "compressed")
    "targetPath" "css/main.css"
    "vars" site.Params.styles
  }}
  {{ with . | css.Sass $opts }}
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

该模板把以下选项传给 `css.Sass` 函数：

`enableSourceMap`
:   开发环境生成 source map，生产环境不生成。

`outputStyle`
:   开发环境生成展开的 CSS，生产环境生成压缩的 CSS。

`targetPath`
:   把生成的 CSS 发布到 `public/css` 目录而不是 `public/sass` 目录，并以 `main.css` 作为基础文件名。

`vars`
:   把项目配置中的 `params.styles` 值传给 Sass 文件加载的 `hugo:vars` 模块。

该模板用 [`hugo.IsDevelopment`](https://gohugo.io/functions/hugo/isdevelopment/) 函数区分开发与生产环境。运行 `hugo server` 命令时该函数返回 `true`，运行 `hugo build` 命令时返回 `false`，除非你设置了其他[环境](https://gohugo.io/quick-reference/glossary/#environment)。

开发环境下，模板以调试为优化目标：展开的 CSS 易于阅读，source map 会把每条 CSS 规则映射到它在 Sass 文件中的位置。这两者对站点访客都没有用，而且都会增大发布文件的体积。

生产环境下，模板以交付为优化目标：压缩后的 CSS 减小下载体积。[`resources.Fingerprint`](https://gohugo.io/functions/resources/fingerprint/) 函数会把内容哈希加入文件名，因此只有当内容变化时浏览器才会重新下载；它还会返回 [SRI](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) 哈希，供 `integrity` 属性校验文件。开发环境下模板跳过这一步，这样你修改 Sass 文件时文件名保持不变。
