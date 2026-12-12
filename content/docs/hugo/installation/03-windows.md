---
title: "在 Windows 上安装 Hugo"
weight: 3
---

# 在 Windows 上安装 Hugo

在 Windows 上安装 Hugo。

使用以下说明在 Windows 10、Windows Server 2016 或更高版本上安装 Hugo。

## 版本（Editions）

Hugo 提供两种版本：标准版（standard）和部署版（deploy）。除非你需要直接从 Hugo 部署站点，否则使用标准版。

[v0.159.2 新增](https://github.com/gohugoio/hugo/releases/tag/v0.159.2)
部署版包含标准版的所有功能，并增加了将[站点部署](https://gohugo.io/host-and-deploy/deploy-with-hugo/)到 Google Cloud Storage 存储桶、AWS S3 存储桶或 Azure Storage 容器的能力。

[v0.170.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.170.0)

扩展版（extended）和扩展/部署版（extended/deploy）已不再提供，也不再需要。

这些版本过去提供 WebP 图片编码和内置的 LibSass 转译器。现在标准版和部署版都支持 WebP 图片编码，并且 Hugo 使用 [Dart Sass](https://gohugo.io/functions/css/sass/#dart-sass) 将 Sass 转译为 CSS。如果你以前使用扩展版，请改用标准版；如果以前使用扩展/部署版，请改用部署版。

## 前置条件

Hugo 并非每个项目都需要 Git、Go 或 Dart Sass，但许多项目会使用其中一个或多个。

如果你计划执行以下任何任务，请安装 [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)：

- 从源代码构建 Hugo
- 使用 [Hugo 模块](https://gohugo.io/hugo-modules/)
- 将主题安装为 Git 子模块
- 从本地 Git 仓库访问[提交信息](https://gohugo.io/methods/page/gitinfo/)
- 使用某个[托管指南](https://gohugo.io/host-and-deploy/deployment-methods/#push-to-a-git-repository)将站点部署到 [CI/CD](https://gohugo.io/quick-reference/glossary/#cicd) 平台

如果你计划执行以下任一任务，请安装 [Go](https://go.dev/doc/install)：

- 从源代码构建 Hugo
- 使用 Hugo 模块

安装 [Dart Sass](https://gohugo.io/functions/css/sass/#dart-sass) 以将 Sass 转译为 CSS。

## 预编译二进制文件

预编译二进制文件适用于许多操作系统和架构。访问[最新版本](https://github.com/gohugoio/hugo/releases/latest)页面，向下滚动到 Assets 部分。

按以下步骤安装预编译二进制文件：

1. 下载所需版本、操作系统和架构的压缩包。
2. 解压压缩包。
3. 将可执行文件移动到所需目录。
4. 将该目录添加到 `PATH` 环境变量。
5. 确认你对该文件具有*执行*权限。

如果需要帮助设置文件权限或修改 `PATH` 环境变量，请查阅操作系统文档。

如果看不到所需版本、操作系统和架构的预编译二进制文件，请使用其他方法安装 Hugo。

## 包管理器

你也可以使用以下某个包管理器安装 Hugo。

### Chocolatey

[Chocolatey](https://chocolatey.org/) 是 Windows 上免费的开源包管理器。运行以下命令安装 Hugo：

```
choco install hugo
```

### Scoop

[Scoop](https://scoop.sh/) 是 Windows 上免费的开源包管理器。运行以下命令安装 Hugo：

```
scoop install hugo
```

### WinGet

[WinGet](https://learn.microsoft.com/en-us/windows/package-manager/) 是微软官方的 Windows 免费开源包管理器。运行以下命令安装 Hugo：

```
winget install -e --id Hugo.Hugo
```

运行以下命令卸载 Hugo：

```
winget uninstall -e --id Hugo.Hugo
```

## 从源代码构建

在从源代码构建 Hugo 之前，先安装以下工具：

- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Go](https://go.dev/doc/install) 1.27.0 或更高版本

### 标准版

在 PowerShell 中运行以下命令，构建并安装标准版：

```
$env:CGO_ENABLED=0; go install github.com/gohugoio/hugo@latest
```

在命令提示符（Command Prompt）中运行以下命令，构建并安装标准版：

```
set CGO_ENABLED=0
go install github.com/gohugoio/hugo@latest
```

### 部署版

[v0.159.2 新增](https://github.com/gohugoio/hugo/releases/tag/v0.159.2)

在 PowerShell 中运行以下命令，构建并安装部署版：

```
$env:CGO_ENABLED=0; go install -tags withdeploy github.com/gohugoio/hugo@latest
```

在命令提示符（Command Prompt）中运行以下命令，构建并安装部署版：

```
set CGO_ENABLED=0
go install -tags withdeploy github.com/gohugoio/hugo@latest
```

## 对比

|  | 预编译二进制文件 | 包管理器 | 从源代码构建 |
| --- | --- | --- | --- |
| 易于安装？ | ✔️ | ✔️ | ✔️ |
| 易于升级？ | ✔️ | ✔️ | ✔️ |
| 易于降级？ | ✔️ | ✔️ [1](#fn:1) | ✔️ |
| 自动更新？ | ❌ | ❌ [2](#fn:2) | ❌ |
| 可获得最新版本？ | ✔️ | ✔️ | ✔️ |

---

1. 如果仍安装了旧版本，则很容易。[↩︎](#fnref:1)
2. 可行，但需要高级配置。[↩︎](#fnref:2)
