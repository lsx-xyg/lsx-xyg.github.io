---
title: "在 Linux 上安装 Hugo"
weight: 2
---

# 在 Linux 上安装 Hugo

在 Linux 上安装 Hugo。

使用以下说明在 Linux 上安装 Hugo。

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

### Snap

[Snap](https://snapcraft.io/) 是 Linux 上免费的开源包管理器。Snap 适用于[大多数发行版](https://snapcraft.io/docs/installing-snapd)，且 snap 包安装简单并能自动更新。

Hugo 的 snap 包是[严格受限的（strictly confined）](https://snapcraft.io/docs/snap-confinement)，因此它以隔离方式运行，对系统的访问最少。你的项目必须位于主目录中或可移动媒体上。Hugo 的 snap 包包含 Dart Sass，因此你无需单独安装 Dart Sass。

运行以下命令安装 Hugo：

```
sudo snap install hugo
```

使用以下命令关闭或开启自动更新：

```
# 禁用自动更新
sudo snap refresh --hold hugo

# 启用自动更新
sudo snap refresh --unhold hugo
```

使用以下命令允许或撤销对可移动媒体的访问：

```
# 允许访问
sudo snap connect hugo:removable-media

# 撤销访问
sudo snap disconnect hugo:removable-media
```

使用以下命令允许或撤销对 SSH 密钥的访问：

```
# 允许访问
sudo snap connect hugo:ssh-keys

# 撤销访问
sudo snap disconnect hugo:ssh-keys
```

### Homebrew

[Homebrew](https://brew.sh/) 是 macOS 和 Linux 上免费的开源包管理器。运行以下命令安装 Hugo：

```
brew install hugo
```

## 仓库包

大多数 Linux 发行版都维护着一个常用应用程序的仓库。这些仓库中的 Hugo 版本因发行版和版本而异，可能不是最新版本。如果你的包仓库没有提供你需要的版本，请使用其他安装方法。

### Alpine Linux

运行以下命令在 [Alpine Linux](https://alpinelinux.org/) 上安装 Hugo：

```
doas apk add --no-cache --repository=https://dl-cdn.alpinelinux.org/alpine/edge/community hugo
```

### Arch Linux

[Arch Linux](https://archlinux.org/) 发行版的衍生版本包括 [EndeavourOS](https://endeavouros.com/)、[Garuda Linux](https://garudalinux.org/)、[Manjaro](https://manjaro.org/) 等。运行以下命令安装 Hugo：

```
sudo pacman -S hugo
```

### Debian

[Debian](https://www.debian.org/) 发行版的衍生版本包括 [elementary OS](https://elementary.io/)、[KDE neon](https://neon.kde.org/)、[Linux Lite](https://www.linuxliteos.com/)、[Linux Mint](https://linuxmint.com/)、[MX Linux](https://mxlinux.org/)、[Pop!\_OS](https://pop.system76.com/)、[Ubuntu](https://ubuntu.com/)、[Zorin OS](https://zorin.com/os/) 等。运行以下命令安装 Hugo：

```
sudo apt install hugo
```

你也可以从[最新版本](https://github.com/gohugoio/hugo/releases/latest)页面下载 Debian 包。

### Exherbo

运行以下命令，使用 Paludis 包管理器在 [Exherbo](https://www.exherbolinux.org/) 上安装 Hugo：

```
cave resolve -x repository/heirecka
cave resolve -x hugo
```

### Fedora

[Fedora](https://getfedora.org/) 发行版的衍生版本包括 [CentOS](https://www.centos.org/)、[Red Hat Enterprise Linux](https://www.redhat.com/) 等。运行以下命令安装 Hugo：

```
sudo dnf install hugo
```

### Gentoo

[Gentoo](https://www.gentoo.org/) 发行版的衍生版本包括 [Calculate Linux](https://www.calculate-linux.org/)、[Funtoo](https://www.funtoo.org/) 等。运行以下命令，使用 Portage 包管理器安装 Hugo：

```
sudo emerge www-apps/hugo
```

### NixOS

[NixOS](https://nixos.org/) 发行版在其包仓库中包含 Hugo。运行以下命令安装 Hugo：

```
nix-env -iA nixos.hugo
```

### openSUSE

[openSUSE](https://www.opensuse.org/) 发行版的衍生版本包括 [GeckoLinux](https://geckolinux.github.io/)、[Linux Kamarada](https://linuxkamarada.com/) 等。运行以下命令安装 Hugo：

```
sudo zypper install hugo
```

### Solus

[Solus](https://getsol.us/) 发行版在其包仓库中包含 Hugo。运行以下命令安装 Hugo：

```
sudo eopkg install hugo
```

### Void Linux

运行以下命令在 [Void Linux](https://voidlinux.org/) 上安装 Hugo：

```
sudo xbps-install -S hugo
```

## 从源代码构建

在从源代码构建 Hugo 之前，先安装以下工具：

- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Go](https://go.dev/doc/install) 1.27.0 或更高版本

### 标准版

运行以下命令构建并安装标准版：

```
CGO_ENABLED=0 go install github.com/gohugoio/hugo@latest
```

### 部署版

[v0.159.2 新增](https://github.com/gohugoio/hugo/releases/tag/v0.159.2)

运行以下命令构建并安装部署版：

```
CGO_ENABLED=0 go install -tags withdeploy github.com/gohugoio/hugo@latest
```

## 对比

|  | 预编译二进制文件 | 包管理器 | 仓库包 | 从源代码构建 |
| --- | --- | --- | --- | --- |
| 易于安装？ | ✔️ | ✔️ | ✔️ | ✔️ |
| 易于升级？ | ✔️ | ✔️ | 视情况而定 | ✔️ |
| 易于降级？ | ✔️ | ✔️ [1](#fn:1) | 视情况而定 | ✔️ |
| 自动更新？ | ❌ | 视情况 [2](#fn:2) | ❌ | ❌ |
| 可获得最新版本？ | ✔️ | ✔️ | 视情况而定 | ✔️ |

---

1. 如果仍安装了旧版本，则很容易。[↩︎](#fnref:1)
2. Snap 包会自动更新。Homebrew 需要高级配置。[↩︎](#fnref:2)
