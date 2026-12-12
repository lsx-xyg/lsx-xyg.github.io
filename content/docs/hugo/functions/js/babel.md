---
title: "js.Babel"
weight: 1
---

# js.Babel

用 Babel 转译给定的 JavaScript 资源，返回处理后的资源。

语法
:   js.Babel [OPTIONS] RESOURCE

返回值
:   resource.Resource

别名
:   babel

## 用法

`js.Babel` 函数用 [Babel](https://babeljs.io/) 转译给定的 JavaScript 资源，并返回生成的资源。Babel 会把现代 JavaScript 语法转换为 Babel 配置文件中设定的目标环境所支持的语法。

默认情况下，Hugo 会依次在项目根目录和各模块根目录中查找 `babel.config.js`、`babel.config.mjs`、`babel.config.cjs`。如果配置文件使用了其他名称或位置，请设置 [`config`](https://gohugo.io/functions/js/babel/#config) 选项。

### 前置条件

要使用该函数，先安装 [Node.js](https://nodejs.org/en)，然后在项目根目录安装 Babel 的核心编译器及其命令行工具：

```
npm install --save-dev @babel/core @babel/cli
```

用到的 Babel 预设和插件也按同样方式安装。

接着把 `babel` 可执行文件加入项目配置的 [`security.exec.allow`](https://gohugo.io/configuration/security/#execallow) 列表：

```
security:
  exec:
    allow:
    - ^(dart-)?sass$
    - ^go$
    - ^git$
    - ^node$
    - ^postcss$
    - ^babel$
```

```
[security]
  [security.exec]
    allow = ['^(dart-)?sass$', '^go$', '^git$', '^node$', '^postcss$', '^babel$']
```

```
{
   "security": {
      "exec": {
         "allow": [
            "^(dart-)?sass$",
            "^go$",
            "^git$",
            "^node$",
            "^postcss$",
            "^babel$"
         ]
      }
   }
}
```

如果你用的是 pnpm 而不是 npm，请在项目根目录执行下列命令，把 [`nodeLinker`](https://pnpm.io/settings/node-modules#nodelinker) 设为 `hoisted` 并重新安装依赖包，否则该函数会失败。

```
pnpm config set --location project nodeLinker hoisted
pnpm install
```

### 文件系统访问

Hugo 运行该函数所用的 Node.js 工具时，会启用权限模型，把工具可读取的文件限制在 [`security.node.permissions.allowRead`](https://gohugo.io/configuration/security/#nodepermissionsallowread) 列出的路径内。默认只有项目目录。如果该工具需要读取其他位置的文件，例如 monorepo 中上级目录 `node_modules` 里的配置文件、插件或被导入的文件，请把这些路径加入列表。

## 选项

`js.Babel` 函数接受一个选项映射。

`compact`
:   （`bool`）是否去掉可选换行与空白。当 `minified` 为 `true` 时自动启用。默认 `false`。

`config`
:   （`string`）Babel 配置文件的路径。Hugo 会把相对路径解析为相对于项目根目录和各模块根目录。找不到文件时构建失败。仅在配置文件使用自定义名称或位于自定义子目录时才需要设置该项。

`minified`
:   （`bool`）是否压缩转译后的代码。会启用 `compact` 选项。默认 `false`。

`noBabelrc`
:   （`bool`）是否忽略 `.babelrc` 与 `.babelignore` 文件。默认 `false`。

`noComments`
:   （`bool`）是否移除注释。默认 `false`。

`sourceMap`
:   （`string`）要生成的 source map 类型，取 `external`、`inline`、`none` 之一。默认 `none`。若为 `external`，Hugo 会把 source map 发布在生成的 JavaScript 文件旁，并在文件名后加 `.map`。

`verbose`
:   （`bool`）是否启用详细日志。默认 `false`。

## 示例

下列示例用 Babel 的环境预设，为 Google Chrome 79 及以上版本转译 JavaScript。

第 1 步
:   安装 Babel 核心编译器、命令行工具，以及 [`@babel/preset-env`](https://babeljs.io/docs/babel-preset-env) 预设——它会根据目标环境转译现代 JavaScript：

```
npm install --save-dev @babel/core @babel/cli @babel/preset-env
```

第 2 步
:   在项目根目录创建 Babel 配置文件：

babel.config.mjs

```
export default {
  presets: [
    [
      '@babel/preset-env',
      {
        targets: {
          chrome: '79'
        }
      }
    ]
  ]
};
```

第 3 步
:   创建一个局部模板来处理 `assets/js/main.js` 文件：

layouts/\_partials/js.html

```
{{ with resources.Get "js/main.js" }}
  {{ $opts := dict
    "minified" (not hugo.IsDevelopment)
    "noComments" (not hugo.IsDevelopment)
    "sourceMap" (cond hugo.IsDevelopment "inline" "none")
  }}
  {{ with . | js.Babel $opts }}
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

第 4 步
:   在基模板中调用该局部模板：

layouts/baseof.html

```
<head>
  {{ partial "js.html" . }}
</head>
```

运行 `hugo server` 命令时，Babel 会添加内联 source map 并保留注释；运行 `hugo build` 命令时，Babel 会压缩代码并移除注释。
