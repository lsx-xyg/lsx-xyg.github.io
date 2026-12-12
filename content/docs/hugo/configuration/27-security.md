---
title: "安全"
weight: 27
---

# 配置安全

配置安全。

Hugo 的内置安全策略限制对 `os/exec`、远程通信及类似操作的访问，通过允许列表（allowlist）配置。默认情况下，访问是受限制的。如果构建尝试使用不在允许列表中的功能，它会失败并提供详细消息。

这是默认的安全配置：

hugo.

yaml

toml

json

```
security:
  allowContent:
  - '! ^text/html$'
  - '! ^text/org$'
  enableInlineShortcodes: false
  exec:
    allow:
    - ^(dart-)?sass$
    - ^go$
    - ^git$
    - ^node$
    - ^postcss$
    osEnv:
    - '(?i)^((HTTPS?|NO)_PROXY|PATH(EXT)?|APPDATA|TE?MP|TERM|GO\w+|(XDG_CONFIG_)?HOME|USERPROFILE|SSH_AUTH_SOCK|DISPLAY|LANG|SYSTEMDRIVE|PROGRAMDATA)$'
  funcs:
    getenv:
    - ^HUGO_
    - ^CI$
  http:
    mediaTypes: null
    methods:
    - (?i)GET|POST
    proxyFromEnvironment: false
    urls:
    - (?i)^https?://[a-z0-9]
    - '! (?i)^https?://\d+\.'
    - '! (?i)localhost'
    - '! (?i)^https?://[^/?#]*@'
  node:
    permissions:
      allowAddons:
      - tailwindcss
      allowChildProcess:
      - tailwindcss
      allowRead:
      - .
      allowWorker:
      - tailwindcss
      allowWrite: []
      disable: false
```

```
[security]
  allowContent = ['! ^text/html$', '! ^text/org$']
  enableInlineShortcodes = false
  [security.exec]
    allow = ['^(dart-)?sass$', '^go$', '^git$', '^node$', '^postcss$']
    osEnv = ['(?i)^((HTTPS?|NO)_PROXY|PATH(EXT)?|APPDATA|TE?MP|TERM|GO\w+|(XDG_CONFIG_)?HOME|USERPROFILE|SSH_AUTH_SOCK|DISPLAY|LANG|SYSTEMDRIVE|PROGRAMDATA)$']
  [security.funcs]
    getenv = ['^HUGO_', '^CI$']
  [security.http]
    methods = ['(?i)GET|POST']
    proxyFromEnvironment = false
    urls = ['(?i)^https?://[a-z0-9]', '! (?i)^https?://\d+\.', '! (?i)localhost', '! (?i)^https?://[^/?#]*@']
  [security.node]
    [security.node.permissions]
      allowAddons = ['tailwindcss']
      allowChildProcess = ['tailwindcss']
      allowRead = ['.']
      allowWorker = ['tailwindcss']
      allowWrite = []
      disable = false
```

```
{
   "security": {
      "allowContent": [
         "! ^text/html$",
         "! ^text/org$"
      ],
      "enableInlineShortcodes": false,
      "exec": {
         "allow": [
            "^(dart-)?sass$",
            "^go$",
            "^git$",
            "^node$",
            "^postcss$"
         ],
         "osEnv": [
            "(?i)^((HTTPS?|NO)_PROXY|PATH(EXT)?|APPDATA|TE?MP|TERM|GO\\w+|(XDG_CONFIG_)?HOME|USERPROFILE|SSH_AUTH_SOCK|DISPLAY|LANG|SYSTEMDRIVE|PROGRAMDATA)$"
         ]
      },
      "funcs": {
         "getenv": [
            "^HUGO_",
            "^CI$"
         ]
      },
      "http": {
         "mediaTypes": null,
         "methods": [
            "(?i)GET|POST"
         ],
         "proxyFromEnvironment": false,
         "urls": [
            "(?i)^https?://[a-z0-9]",
            "! (?i)^https?://\\d+\\.",
            "! (?i)localhost",
            "! (?i)^https?://[^/?#]*@"
         ]
      },
      "node": {
         "permissions": {
            "allowAddons": [
               "tailwindcss"
            ],
            "allowChildProcess": [
               "tailwindcss"
            ],
            "allowRead": [
               "."
            ],
            "allowWorker": [
               "tailwindcss"
            ],
            "allowWrite": [],
            "disable": false
         }
      }
   }
}
```

`allowContent`
:   [v0.162.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.162.0)
:   （`[]string`）一个[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)切片，匹配 `content` 目录中允许的[内容格式](https://gohugo.io/quick-reference/glossary/#content-format)的[媒体类型](https://gohugo.io/quick-reference/glossary/#media-type)。默认情况下，Hugo 拒绝以下内容格式：

    - Emacs Org Mode（媒体类型 `text/org`）：Hugo 会原样渲染导出块和 `@@html:...@@` 片段，这可能允许执行任意 JavaScript。参见[详情](https://orgmode.org/manual/Quoting-HTML-tags.html#Quoting-HTML-tags-1)。
    - HTML（媒体类型 `text/html`）：Hugo 会原样渲染 HTML 文件内容，这可能允许执行任意 JavaScript。

    关于内容格式到媒体类型的映射，参见[分类](https://gohugo.io/content-management/formats/#classification)表。

`enableInlineShortcodes`
:   （`bool`）是否启用[内联短代码](https://gohugo.io/content-management/shortcodes/#inline)。默认为 `false`。

`exec.allow`
:   （`[]string`）一个[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)切片，匹配允许 Hugo 运行的外部可执行文件的名称。

`exec.osEnv`
:   （`[]string`）一个[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)切片，匹配允许 Hugo 访问的操作系统环境变量的名称。

`funcs.getenv`
:   （`[]string`）一个[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)切片，匹配允许 Hugo 通过 [`os.Getenv`](https://gohugo.io/functions/os/getenv/) 函数访问的操作系统环境变量的名称。

`http.methods`
:   （`[]string`）一个[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)切片，匹配允许 [`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/) 函数使用的 HTTP 方法。

`http.mediaTypes`
:   （`[]string`）适用于 `resources.GetRemote` 函数，一个[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)切片，匹配 Hugo 信任的 HTTP 响应中的 `Content-Type`，绕过对媒体类型检测的文件内容分析。

`http.proxyFromEnvironment`
:   [v0.166.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.166.0)
:   （`bool`）`resources.GetRemote` 函数是否遵守 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY` 环境变量。默认为 `false`。使用代理时，Hugo 连接到代理而不是目标，因此 `http.urls` 下描述的解析地址验证不适用。

`http.urls`
:   （`[]string`）一个[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)切片，匹配允许 `resources.GetRemote` 函数访问的 URL。

    默认允许列表拒绝以 IP 地址或 `localhost` 为主机名的 URL。此外，使用默认允许列表时，Hugo 在连接时会验证解析出的地址，并拒绝连接到环回、私有、链路本地及其他非公共地址，例如解析到云元数据端点的主机名。如果你覆盖 `http.urls`，此验证会被禁用，因为覆盖可能是有意允许访问本地网络上的主机（如开发服务器）。

`node.permissions.disable`
:   [v0.161.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.161.0)
:   （`bool`）是否禁用 Node.js [权限模型](https://nodejs.org/api/permissions.html#permission-model)。当为 `false` 时，Hugo 用 `--permission` 标志运行 Node 工具，把它们的文件系统和资源访问限制在下面明确允许的范围内。默认为 `false`。

`node.permissions.allowAddons`
:   [v0.161.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.161.0)
:   （`[]string`）允许加载原生插件的 Node 工具名称切片。对于这些工具，Hugo 把 `--allow-addons` 标志传给 `node`。

`node.permissions.allowChildProcess`
:   [v0.161.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.161.0)
:   （`[]string`）允许生成子进程的 Node 工具名称切片。对于这些工具，Hugo 把 `--allow-child-process` 标志传给 `node`。

`node.permissions.allowRead`
:   [v0.161.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.161.0)
:   （`[]string`）允许 Node 工具（如 [`js.Babel`](https://gohugo.io/functions/js/babel/)、[`css.PostCSS`](https://gohugo.io/functions/css/postcss/) 和 [`css.TailwindCSS`](https://gohugo.io/functions/css/tailwindcss/) 使用的工具）读取的文件系统路径切片。Hugo 用 `--allow-fs-read` 标志把这些路径传给 `node`。路径相对于工作目录，其中 `"."` 表示工作目录本身。用 `"*"` 允许所有路径。默认为 `["."]`。

    Hugo 还允许从项目及其模块的 `assets` 目录读取。Node 工具也可以从其安装所在的 `node_modules` 目录读取。

    Node 权限模型强制执行这些限制，因此当 `node.permissions.disable` 为 `true` 时，这些限制不适用于 Node 工具。

    Hugo 对 [`js.Build`](https://gohugo.io/functions/js/build/)、[`js.Batch`](https://gohugo.io/functions/js/batch/)、[`css.Build`](https://gohugo.io/functions/css/build/) 和 [`css.Sass`](https://gohugo.io/functions/css/sass/) 从 `assets` 目录外部导入的文件（如 `node_modules` 中的文件）应用相同的限制。这些函数不在 Node 中运行，因此无论 `node.permissions.disable` 设置如何，Hugo 都会自己执行此检查。Hugo 在执行此检查前会解析[符号链接](https://gohugo.io/getting-started/directory-structure/#symbolic-links)，因此如果导入的文件是目标指向允许路径之外的符号链接，构建会失败。

    即使符号链接指向允许路径之外，Node 也会跟随它。启用权限模型时，如果允许的路径包含目标解析到允许路径之外的符号链接，Hugo 会使构建失败。要允许这样的链接，请把它的目标加入列表。Hugo 在 Node 工具第一次运行时扫描每个允许路径一次。如果你还授予对某个允许路径的写权限，Node 工具可能会在扫描后创建 Hugo 检测不到的链接。

`node.permissions.allowWorker`
:   [v0.161.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.161.0)
:   （`[]string`）允许生成工作线程的 Node 工具名称切片。对于这些工具，Hugo 把 `--allow-worker` 标志传给 `node`。

`node.permissions.allowWrite`
:   [v0.161.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.161.0)
:   （`[]string`）允许 Node 工具写入的文件系统路径切片。Hugo 用 `--allow-fs-write` 标志把这些路径传给 `node`。路径相对于工作目录，其中 `"."` 表示工作目录本身。用 `"*"` 允许所有路径。

## 否定规则

[v0.161.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.161.0)

允许列表中的任何模式都可以通过在前面加感叹号（`!`）和一个空格来取反，把它变成拒绝规则。拒绝规则优先于允许规则。完全由拒绝规则组成的允许列表会隐式允许它未拒绝的一切。空允许列表拒绝一切。

例如，要允许除指向 `evil.example.org` 的 URL 之外的所有 URL：

```
[security.http]
urls = ['.*', '! ^https?://evil\.example\.org']
```

把允许列表设为字符串 `none` 会完全禁用相关功能。

## 环境变量

你也可以用环境变量覆盖项目配置。例如，阻止 `resources.GetRemote` 访问任何 URL：

```
export HUGO_SECURITY_HTTP_URLS=none
```

了解更多关于[使用环境变量](https://gohugo.io/configuration/introduction/#environment-variables)配置站点的信息。
