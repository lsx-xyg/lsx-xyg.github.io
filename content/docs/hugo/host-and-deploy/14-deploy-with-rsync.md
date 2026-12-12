---
title: "用 Rsync 部署"
weight: 14
---

# 用 Rsync 部署

用 Rsync 把站点部署到 Web 服务器。

按本说明用 [Rsync](https://rsync.samba.org/) 把站点部署到 Web 服务器。

## 部署约束

部署 Hugo 站点不只是把文件复制到主机。例如，典型的 FTP 客户端不会删除服务器上的孤儿文件，而且按修改时间和大小来比较文件。

- **部署必须删除孤儿文件。** 当你重命名页面、修改其固定链接或删除内容时，Hugo 不会从本地 `public` 目录中移除对应的文件。当页面变成草稿、过期，或发布日期被改为未来日期时，Hugo 也会把该页面的文件留在原处。要移除这些文件，请在构建前清空 `public` 目录，或用 `--cleanDestinationDir` 标志、或启用 `cleanDestinationDir` 配置项来构建。除非你的部署过程也会从主机上移除它们，否则旧页面会继续在线。
- **部署应按校验和比较文件。** Hugo 每次构建都会更新 `public` 目录中所有文件的修改时间，所以按修改时间比较的工具每次都会传输整个站点。而只比较文件大小的工具可能漏掉已更改的文件，因为编辑文本并不总会改变文件大小。

Rsync 满足这两项要求。

## 前置条件

继续之前，请完成以下任务：

1. 创建一个 Hugo 项目，并用 `hugo server` 命令测试它。
2. 把项目配置中的 [`baseURL`](https://gohugo.io/configuration/all/#baseurl) 设为生产站点的 URL。
3. 配置 SSH 密钥认证以登录 Web 服务器，然后用 `ssh` 命令登录一次，把 Web 服务器加入 `known_hosts` 文件。详见你的托管服务商的文档。
4. 授予你的 SSH 用户对文档根目录（Web 服务器提供文件的那个目录）的写权限。
5. 在本地机器和 Web 服务器上都安装 [`rsync`](https://rsync.samba.org/download.html)。
6. 在 Linux 或 macOS 上使用 Bash 或 Zsh 这类 POSIX shell。在 Windows 上使用 [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/)（WSL）。

## 操作步骤

Step 1
:   在项目根目录创建一个 `deploy.sh` 文件，按需调整其中的配置值。

    `deploy.sh`：

```sh
#!/usr/bin/env sh

#------------------------------------------------------------------------------
# @file
# 构建 Hugo 项目并用 Rsync 部署到 Web 服务器。
#------------------------------------------------------------------------------

# 出错或使用未定义变量时退出
set -eu

# 配置
SSH_USER="jsmith"
SSH_HOST="example.org"
SSH_PORT="22"
SRC="public/"
DEST="/var/www/html/"

# 构建
hugo build \
  --cleanDestinationDir \
  --gc \
  --minify

# 部署
rsync \
  --checksum \
  --chmod=D755,F644 \
  --compress \
  --delete \
  --perms \
  --recursive \
  --rsh="ssh -p ${SSH_PORT}" \
  --verbose \
  "${SRC}" "${SSH_USER}@${SSH_HOST}:${DEST}"
```

    把 `SRC` 设为你的 `public` 目录路径，**包含末尾斜杠**。把 `DEST` 设为 Web 服务器上文档根目录的路径。不以斜杠开头的路径相对于你的主目录，这在共享主机中很常见。

    `SRC` 末尾的斜杠是必需的。如果没有它，Rsync 会把目录本身（而不是目录内容）复制到文档根目录。

Step 2
:   让脚本可执行。

```text
chmod +x deploy.sh
```

Step 3
:   运行脚本，构建并部署站点。

```text
./deploy.sh
```

    要在不修改 Web 服务器任何内容的情况下预览变更，请给 `rsync` 命令加上 `--dry-run` 标志。

## 命令行标志

`hugo build` 命令使用这些标志：

`--cleanDestinationDir`
:   从 `public` 目录中移除孤儿文件。参见[配置构建](https://gohugo.io/configuration/build/)。

`--gc`
:   从文件缓存中移除未使用的文件。参见[配置文件缓存](https://gohugo.io/configuration/caches/)。

`--minify`
:   压缩输出。参见[配置压缩](https://gohugo.io/configuration/minify/)。

`rsync` 命令使用这些标志：

`--checksum`
:   按校验和而不是按修改时间和大小比较文件。

`--chmod=D755,F644`
:   让目录和文件可被 Web 服务器读取。

`--compress`
:   在传输过程中压缩文件数据。

`--delete`
:   删除 Web 服务器上在本地 `public` 目录中不存在的文件。

`--perms`
:   把 `--chmod` 指定的权限应用到已有文件，而不仅是新文件。

`--recursive`
:   递归复制目录。

`--rsh`
:   指定 SSH 命令和端口。

`--verbose`
:   列出每个被传输或被删除的文件。

## 相关资源

关于用 Rsync 部署站点的更多信息，请参阅官方文档：

- [Rsync 文档](https://download.samba.org/pub/rsync/rsync.1)
