---
title: "创建站点"
weight: 2
---

# 创建站点

### 前置要求

- [Hugo](https://gohugo.io/installation/)
- [Git](https://git-scm.com/downloads)（用 Git 子模块安装主题时需要）
- [Go](https://go.dev/dl/)（用 Hugo Modules 安装主题时需要）

### 快速开始

使用[入门仓库](https://github.com/alex-shpak/hugo-book-starter)，几秒钟即可得到一个可运行的站点。它也可以作为 [GitHub 模板](https://github.com/alex-shpak/hugo-book-starter/generate)来创建新仓库。

```shell
git clone https://github.com/alex-shpak/hugo-book-starter documentation
cd documentation
git submodule update --init --remote
hugo server --minify
```

默认情况下，主题会把 `docs/` 章节下的页面渲染为侧边栏菜单。详见[内容组织](#内容组织)。

### 安装方式

**Git 子模块（Git Submodule）** —— 最简单的方式，主题代码直接 vendored 到你的仓库中。

```shell
git init
git submodule add https://github.com/alex-shpak/hugo-book themes/hugo-book
```

在配置中设置主题：

`hugo.toml`

```toml
theme = 'hugo-book'
```

日后更新主题：

```shell
git submodule update --remote --merge
```

**Hugo 模块（Hugo Module）** —— 使用 [Hugo Modules](https://gohugo.io/hugo-modules/)（需要 [Go](https://go.dev/dl/)）。

把站点初始化为模块：

```shell
hugo mod init github.com/user/my-docs
```

在配置中添加主题导入：

`hugo.toml`

```toml
[module]
[[module.imports]]
  path = 'github.com/alex-shpak/hugo-book'
```

日后更新主题：

```shell
hugo mod get -u
```

**手动下载（Manual Download）** —— 从 [GitHub releases](https://github.com/alex-shpak/hugo-book/releases) 下载主题并解压到 `themes/hugo-book`。

在配置中设置主题：

`hugo.toml`

```toml
theme = 'hugo-book'
```

更新时重新下载并解压新版本即可。

### 最小配置

`hugo.toml`

```toml
baseURL = 'https://example.com/'
title = 'My Documentation'
theme = 'hugo-book'

# Mermaid 和 KaTeX 短代码所必需
[markup.goldmark.renderer]
  unsafe = true
```

完整参数列表见[配置](#配置)。

---
